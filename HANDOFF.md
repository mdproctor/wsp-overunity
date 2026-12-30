# Session Orientation: KIE pipeline — verify full build (52857217690)

## First thing to do

```bash
gh run view 52857217690 --repo kie-overunity/kie-all
```

This build validates ALL fixes from the previous session. Expected:
- L1 compile: ~26m
- L2 pnpm slices: **~27m (not 1-2m)** — the slice-plan bug is fixed
- augment+assemble (runner-slot): ~18m
- L3 Java tests (runner-slots, starts at ~18m): ~2-5m each
- L4 TS tests (after L2): depends on how many pnpm packages have `test` scripts
- Total compile wall-clock: ~27m; full pipeline: ~50-60m

If the build failed or unexpected, check: are L2 pnpm slices taking 20-30 minutes (good) or 1-2 minutes (bad — slice-plan still wrong)?

---

## What was fixed this session (all in overunity)

### 1. slice-plan overwrite bug (root cause of L2/L3 missing)

`reactor.yml` called `generate-slices.py --level L2`, then `--level L3`, then `--level L4` in a loop. Each call overwrote `slice-assignments.json`. Only L4 survived. L2 and L3 pnpm/maven slices had no plan — jobs skipped all work in 1-2 minutes.

**Fix:** Call `generate-slices.py` once without `--level` to process all levels in one pass, writing a single JSON with all entries.

### 2. pnpm test detection (wrong for TypeScript packages)

`assign_test_modules` checked for `src/test/` directories — a Maven convention. pnpm packages use `package.json` scripts, not `src/test/`. Only 4 Maven-hybrid packages (embedded Maven builds) were detected, not the actual TypeScript test suites.

**Fix:** `has_test_sources()` function: checks `package.json` for a `test` script first; falls back to `src/test/` for Maven modules.

### 3. pnpm `provider_test_cmd` — `--if-present`

`pnpm run test` exits non-zero if a package has no `test` script, failing the entire slice.

**Fix:** `pnpm run --if-present test` skips packages without a test script silently.

### 4. `OVERUNITY_BUILD_MODE` normalization

`build_mode=full` leaked into build scripts as `OVERUNITY_BUILD_MODE=full`. KIE's `build-kie-tools.sh` saw `full` and skipped the actual pnpm build.

**Fix:** `build-level.sh` exports `OVERUNITY_BUILD_MODE=compile` for all build levels (non-test-only), `test` for `mode: test` levels. `full` is a pipeline-level concept only.

### 5. `module_graph.py` bare-version workspace deps

pnpm packages declaring workspace deps as bare version numbers (`"0.0.0"`) weren't detected. Dependency graph was sparse → 0 base modules → heavy packages like `dmn-editor-standalone` assigned to specific slices but rebuilt transitively on every runner (~10m redundant work per slice).

**Fix:** `module_graph.py` detects deps where the declared version matches the target package's actual version (same-version monorepo pattern). Now detects 72 base modules (was 0).

### 6. mode: test levels + build_mode gating

New pipeline feature for separate compile/test pipelines:
- `mode: test` on a level: entries get `test_only: true`, calls `provider_test_cmd`, skips artifact collection
- `build_mode=compile`: `mode: test` levels are absent from the DAG (don't run at all)
- `build_mode=full`: compile levels + test levels both run
- Level-level `depends-on-runners`: propagated to all slice entries → entire level becomes runner-slots
- Fully-pruned constraint relaxed for `mode: test` levels (intentional — test failures don't gate downstream)

### 7. `provider_test_slice_flags` (Maven)

`mvn test -pl modules -am` would re-run ancestor module tests. For test-only slices with pre-built JARs in ~/.m2, `-am` is wrong.

**Fix:** `provider_test_slice_flags` returns `-pl modules` without `-am`. Used by `build-level.sh` when `TEST_ONLY=true` in slice mode.

---

## Current pipeline design (KIE)

```
build_mode=compile (default, fast feedback):
  L1 → L2 (pnpm slices ∥ augment+assemble)
  Test levels absent from DAG.

build_mode=full (complete validation):
  L1 → L2 (pnpm slices ∥ augment+assemble)
              │                 │
              │                 └─ runner-slots: L3 java tests (starts ~18m)
              │
              └─ L4: pnpm test slices (starts ~27m, parallel with L3)
```

Expected slice balance after module_graph.py fix (72 detected base modules):
- Base runs on all 4 pnpm slices: ~? minutes (most of the heavy packages)
- Slice-specific: should be much smaller and balanced
- Target: all 4 slices completing in ~18-22m (from ~34m bottleneck before)

---

## Docs updated this session

All changes are universal to overunity — any consumer benefits:

| Doc | What was updated |
|-----|-----------------|
| `scripts/providers/INTERFACE.md` | `provider_test_slice_flags`, `OVERUNITY_BUILD_MODE` env var |
| `docs/reference/pipeline-format.md` | `mode: test`, level-level `depends-on-runners`, fully-pruned relaxation |

---

## Repos

| Repo | Location |
|------|----------|
| `mdproctor/overunity` | `/Users/mdproctor/claude/overunity` |
| `kie-overunity/kie-all` | `/Users/mdproctor/claude/kie/kie-all` |

## Commits this session (overunity main)

```
a36ca3b fix(slice-plan): generate all levels in one pass + pnpm test fixes + docs
53da509 fix(build-mode): build scripts see compile/test, never full
0dcc65d fix(pnpm/module-graph): detect workspace deps declared as bare version numbers
37547571 feat(test-levels): build_mode gating + level-level depends-on-runners for slices
f1c82831 feat(test-levels): add mode: test for parallel test slicing
```
</content>
</invoke>