# Session Orientation: KIE Pipeline — Full Build Verification

## First action

```bash
gh run view 52857217690 --repo kie-overunity/kie-all
```

This build validates all fixes from the previous session. See **Verifying the build** below for what to look for.

---

## What we've been trying to do

### The goal
KIE's CI pipeline took 83 minutes. We're building toward ~50m compile + ~60m full (compile + tests). The core strategy: parallel pnpm build + Java compilation, then parallel test slices that start before the pnpm build finishes.

### Target pipeline structure

```
build_mode=compile (fast feedback, default):
  L1: mvn install -T 1C, 656 modules (~26m)
    └─ L2: pnpm build slices a/b/c/d (~27m, bottleneck)
         + augment+assemble runner-slot (~18m)
  Total: ~27m after L1 = ~53m wall-clock

build_mode=full (complete validation, PRs/nightly):
  L1 → L2 (same as compile)
              │                 │
              │                 └─ runner-slots: L3 java test slices
              │                    (starts at ~18m via depends-on-runners,
              │                     not waiting for pnpm at ~27m)
              │
              └─ L4: pnpm test slices
                 (starts at ~27m after pnpm build, parallel with L3)
  Total: ~27m + tests
```

---

## Problems encountered and what caused them

### 1. Slice repin made things worse (solved)

**Tried:** Moved `kie-sandbox-helm-chart` from slice-a (5m48s bottleneck) to slice-c.

**Result:** Slice-a went from 29m31s to 33m43s. New bottleneck slice-d at 33m59s.

**Root cause (discovered):** `kie-sandbox-helm-chart` was pinned to slice-c but the pin was silently ignored — the package had >2 dependents so it landed in the **base** set. Base modules run on ALL slices. We weren't moving it out of slice-a; we were adding a redundant copy to slice-c.

The real bottleneck: `dmn-editor-standalone`, `bpmn-editor-standalone`, `online-editor`, and `kie-sandbox-extended-services-image` were assigned to specific slices but rebuilt transitively on EVERY slice (~12m redundant work per runner). These packages weren't detected as high-fanout because `module_graph.py` missed their dependents.

**Fix:** `module_graph.py` now detects workspace deps declared as bare version numbers (`"0.0.0"`) in addition to `workspace:*`. Result: 72 base modules now correctly detected (was 0). The base runs explicitly on all slices but is no longer mistaken for slice-specific work, so slice-specific modules are properly balanced.

---

### 2. L2 pnpm slices running in 1-2 minutes (solved)

**Symptom:** With `build_mode=full`, the pnpm build slices completed in 1-2 minutes instead of 27-34 minutes. L4 TS tests failed immediately.

**Root cause 1 (structural):** `reactor.yml` called `generate-slices.py --level L2`, then `--level L3`, then `--level L4` in a loop. Each call **overwrote** `slice-assignments.json` with only that level's results. The last level (L4) was the only one that survived. L2 jobs looked up `level == 'L2'` in the JSON, found nothing, logged "empty slice, skipping", and exited 0 in 1-2 minutes.

**Root cause 2 (environment):** `OVERUNITY_BUILD_MODE=full` was exported to build scripts. KIE's `build-kie-tools.sh` checked this variable and skipped the actual build in `full` mode (designed for the old combined compile+test architecture where full meant "run tests only").

**Fix 1:** Call `generate-slices.py` once without `--level` — single pass, single JSON with all levels.

**Fix 2:** `build-level.sh` now exports `OVERUNITY_BUILD_MODE=compile` for all build levels (non-test-only), and `test` only for `mode: test` levels. `full` is a pipeline structural concept only — build scripts never see it.

---

### 3. L4 pnpm tests detecting wrong packages (solved)

**Symptom:** L4 test slices had 1 package each: `drl-vscode-extension`, `extended-services-java`, `jbpm-dev-console-commons`, `examples/process-business-calendar`. These are Maven-hybrid packages, not TypeScript test suites.

**Root cause:** `assign_test_modules()` checked for `src/test/` directories — a Maven convention. TypeScript pnpm packages don't use `src/test/`; they declare a `test` script in `package.json`. The 4 detected packages happened to have embedded Maven builds with Java test directories.

**Fix:** `has_test_sources()` now checks `package.json` for a `test` script first; falls back to `src/test/` for Maven modules. Added `--if-present` to `pnpm run test` so slices don't fail on packages without a test script.

---

### 4. L3 depends-on-runners (implemented, unverified at scale)

**Goal:** Java test slices start at ~18m (after augment+assemble completes) rather than ~27m (after all pnpm slices). This saves ~10m of wall-clock on the full pipeline.

**Implementation:** `depends-on-runners` now works at the **level** level on sliced levels — it propagates to each generated slice entry, making all 4 slices runner-slots that depend on augment+assemble. The fully-pruned constraint is relaxed for `mode: test` levels.

**Status:** Worked in the previous build (runner-slots 02-05, 2-5m each). Needs verification in the next full build that all fixes are in.

---

## What we've learned (key insights)

**Compile topology vs test topology are fundamentally different.** Compilation must respect the module dependency DAG. Tests are independent — each module's tests run against pre-built JARs from `~/.m2`. This means test slices can be assigned by pure load-balancing with no connectivity constraint, while compile slices must keep connected components together.

**Slices get ALL code, run a subset of tests.** Each test runner checks out the full repo and downloads all build artifacts. The slice only controls *which tests execute*, not what code is available. This eliminates cross-runner artifact dependencies entirely for test levels.

**`build_mode` is structural, not behavioral.** It controls which levels run (compile-only vs compile+test), not what individual build scripts do. Build scripts inside compile levels should always build — `full` mode is invisible to them.

**pnpm workspace dep declarations are mixed.** The standard `workspace:*` protocol is not universal. Same-version monorepos (all packages at `0.0.0`) declare deps as bare version numbers. Without detecting this, the dependency graph is too sparse to auto-promote heavy packages to base.

**The slice-plan overwrite bug was silent.** It had been there since multi-level slicing was added. Any consumer with more than one sliced level was silently losing all but the last level's slice assignments. All their L1/L2/etc pnpm slices were no-ops. The fix is a one-liner in reactor.yml.

---

## Verifying the build (52857217690)

Look for these specific things:

| Check | Good | Bad |
|-------|------|-----|
| L2 pnpm slices timing | 20-35m | 1-2m (slice-plan still wrong) |
| L2 slice balance | slices within 5m of each other | one slice 2× others (base detection still broken) |
| L3 Java tests (runner-slots) | start at ~18m, 2-5m each | fail immediately (artifact missing) |
| L4 pnpm tests | packages with `test` scripts found, `--if-present` skips others | fail immediately with "missing script" |
| Total compile wall-clock | ~50-55m | >60m |

**If L2 is still 1-2 minutes:** The slice-plan fix didn't take — check that the Prepare step is using the new overunity that calls `generate-slices.py` without `--level`.

**If L2 is 20-35m but badly imbalanced:** The module_graph.py fix isn't being picked up. Check that all 72 base modules appear in the slice-plan (download slice-plan artifact, check `base_count`).

---

## Outstanding TODOs and improvements

### High priority (affects correctness or performance)

**L4 pnpm test coverage:** After the detection fix, how many incubator-kie-tools packages actually have `test` scripts? If it's 0 or very few, L4 is effectively a no-op and should be deferred. Check the slice-plan from the new build — if `total_modules_with_tests` is small, the L4 level isn't worth the runner overhead yet.

**Compile-only baseline:** The old 57m was pre-restructuring. After all fixes, the compile-only baseline should be ~L1(26m) + max(pnpm slices, augment+assemble) = ~26m + ~27m = ~53m. This is better than the 57m baseline but we haven't measured it cleanly yet. The last compile-only build (52821526991) had 33m59s bottleneck pnpm slices with the old sparse module graph. With 72 base modules now detected, the balance should improve significantly.

**8-slot DAG limit:** Using 5 of 8 runner-slots (augment+assemble + 4 L3 slices). If more consumers or levels need DAG runners, raise `MAX_RUNNER_DAG_SLOTS` and add corresponding slot jobs in reactor.yml.

### Medium priority (quality of life)

**kie-all `build_mode=full` trigger:** The default CI workflow uses `build_mode=compile`. For L3/L4 to run on PRs or nightly, the kie-all CI workflow needs a separate trigger or a schedule that uses `build_mode=full`. Currently there's no way for test levels to run automatically.

**pnpm test level maturity:** L4 pnpm tests assume packages have test scripts. KIE-tools may need test scripts added to its packages before L4 is meaningful. This is a KIE-tools concern, not an overunity one.

**depends-on-runners optimization confirmed but further improvable:** L3 Java tests starting at ~18m (not ~27m) is a ~10m saving. If L4 ever has packages that need Maven artifacts AND TypeScript build artifacts, the dependency chain gets more complex. Keep the L3/L4 dependency structure documented.

### Improvements to overunity (future sessions)

**Timing data for slice balancing:** The heuristic estimates (10 min for any pnpm package with package.json) are crude. After a few full builds, the dashboard stores per-job timing. `generate-slices.py` already has a `--timing-json` path and `timing_data` support in `auto_distribute_test_slices`. Wire this up: download timing from Turso/dashboard and pass it to generate-slices.py for data-driven slice assignment.

**Test level auto-discovery:** Currently `mode: test` levels have to be manually added to pipeline.yaml. A future improvement: `generate-slices.py --mode test` could auto-generate a companion test level for any sliced compile level, outputting a pipeline.yaml fragment.

**L3 start time could improve further:** Java tests currently start at ~18m (after augment+assemble). If L1 were split into two phases (compile + test-compile), tests could start earlier. Not worth it yet — the 18m start is already ahead of pnpm.

---

## Repos

| Repo | Location |
|------|----------|
| `mdproctor/overunity` | `/Users/mdproctor/claude/overunity` |
| `kie-overunity/kie-all` | `/Users/mdproctor/claude/kie/kie-all` |
| Workspace | `/Users/mdproctor/claude/public/overunity` |

## Recent overunity commits (this session)

```
a36ca3b fix(slice-plan): generate all levels in one pass + pnpm test fixes + docs
53da509 fix(build-mode): build scripts see compile/test, never full
0dcc65d fix(pnpm/module-graph): detect workspace deps declared as bare version numbers
37547571 feat(test-levels): build_mode gating + level-level depends-on-runners for slices
f1c82831 feat(test-levels): add mode: test for parallel test slicing
e33f726 feat(pnpm/healthcheck): validate slice-pins config at commit time (pre-session)
```
</content>
</invoke>