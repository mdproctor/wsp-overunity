# Session Orientation: KIE Pipeline Status (2026-12-31)

## First action

Check if there's a recent failed full build to diagnose:

```bash
gh run list --repo kie-overunity/kie-all --workflow CI --limit 5
```

---

## Current pipeline state

The KIE compile pipeline is **working and verified** as of 2026-12-31. All major infrastructure bugs are fixed. The remaining work is performance optimisation and test-level stability.

### What's verified working (compile-only)

- **L1**: 25-27m — 656 Maven modules, single runner, `-T 1C`, quality gate flags active via `skip-quality-gates: true` in overunity.yaml
- **L2 pnpm slices (6)**: 22-33m — 6 slices with bottleneck at 33m (slice-d or slice-f depending on balance)
- **L2 augment+assemble**: 17-25m — Quarkus augmentation, starts with L1 as runner-slot
- **Compile total**: ~60m wall-clock (27m + 33m)

### What's verified fixed (overunity main as of 2026-12-31)

| Fix | Commit | What it does |
|-----|--------|-------------|
| test_only runner-slot bug | `df71054e` | Runner-slots now pass `build_mode=test` for `mode: test` levels. Previously all runner-slots received `build_mode=full`, causing L3 Java slices to try to compile. |
| slice-plan overwrite | on main | `generate-slices.py` runs once; all levels in one JSON |
| build_mode leaking to scripts | on main | Build scripts see `compile`/`test`, never `full` |
| module_graph.py base detection | on main | 72 base modules correctly detected (was 0) |
| pnpm test detection | on main | Checks `package.json` for `test` script; `--if-present` added |

### What needs verification in next full build (`build_mode=full`)

**L3 Java test slices** — test_only fix landed 2026-12-31. Runner-slots 02-05 should now pass. Previous full builds showed them failing with "Compilation failure" because they were receiving `build_mode=full`. The fix routes them `build_mode=test`.

**L4 pnpm test slices** — ran in last full build but hit KIE's `perf-baseline.yaml` check (baseline never set for a new L4 level). KIE-side fix needed: update `perf-baseline.yaml` with realistic L4 timing.

---

## Performance: why we're at 60m, not 50m

**The bottleneck is base modules dominating slice time.** 72 pnpm packages run on EVERY slice (packages with >2 dependents in the workspace graph). These packages take ~20-25m of each slice's 33m budget. Adding more slices (we tried 4→6) redistributes the remaining work but doesn't reduce the base overhead — the bottleneck survives the change.

**What won't work:**
- More pnpm slices without timing data — same bottleneck, different label
- Maven L1 sharding — incubator-kie's 656 modules are one connected component; can't split

**What will work:**
1. **Timing-data slice balancing** — `generate-slices.py --timing-json` already supports it. After a few full builds, dashboard stores per-job timing. Wire it to generate-slices.py for data-driven assignment. This is the primary lever for getting to 50m.
2. **Reduce base set threshold** — currently >2 dependents → base. Raising to >5 dependents would cut the base set and reduce per-slice floor.

---

## Outstanding TODOs

### KIE-side (kie-overunity/kie-all)

| Item | Priority | Notes |
|------|----------|-------|
| **Verify L3 passes** next full build | High | test_only fix on overunity main; needs one full run to confirm |
| **Update perf-baseline.yaml** for L4 | High | L4 is new; baseline was never set; KIE pipeline is erroring on a timing check |
| **Add `build_mode=full` scheduled trigger** | Med | No way for L3/L4 to run automatically. Needs a nightly dispatch in kie-all CI |
| **L4 test coverage** | Med | Check `total_modules_with_tests` in next full build slice-plan artifact. If <5 packages, L4 is near-no-op and should be deferred |

### Overunity (mdproctor/overunity)

| Item | Priority | Notes |
|------|----------|-------|
| **Wire timing-data to slice balancing** | High | Primary lever for 50m target. `generate-slices.py --timing-json` ready; needs dashboard data feed |
| **Dashboard pipeline visualisation** | Med | #171. Shows levels, DAG, matrix-expanded entries as SVG |
| **multi-OS/JVM matrix for kie-all** | Low | #142 landed. Add `matrix-when: [nightly]` to pipeline.yaml L3/L4 when wanted |

---

## Pipeline topology

```yaml
# docs/pipeline.yaml (current)
L1: incubator-kie, single Maven stack, level-flags include all quality gate skips
L2: incubator-kie-tools, 6 pnpm slices (a-f)
    + extra-stack: incubator-kie-augment-assemble (runner-slot, starts with L1)
L3: mode: test, incubator-kie, 4 Maven test slices
    depends-on-runners: [incubator-kie-augment-assemble]
    → starts at ~17m, not waiting for L2 pnpm
L4: mode: test, incubator-kie-tools, 4 pnpm test slices
    depends-on: [L2]  → starts after pnpm build finishes
```

Slice pins in L2:
- `packages/dmn-editor-standalone → a` (5m38s leaf, correctly isolated)
- `packages/kie-sandbox-helm-chart → c` (was bottleneck in slice-a)

---

## Key lessons learned this session

**Base modules dominate slice time.** 72 packages run on every slice. The heuristic (10m/package) over-estimates most packages but is roughly correct for the heavy ones. Without real timing data, adding slices just moves the bottleneck, it doesn't remove it.

**Maven can't be sharded for KIE.** The module dependency graph is one connected component. `-T 1C` already parallelises within the runner. No cross-runner Maven sharding is feasible.

**test_only flag must propagate to DAG slot level.** This was the biggest correctness bug. Matrix entries had `test_only: "true"` but build_runner_dag's slot entries didn't, so reactor.yml passed the wrong build_mode to all runner-slots. Fixed by hoisting test_only to slot level.

**run-when + DAG runners: None-guard was missing.** When a level is excluded by `run-when`, matrices[key] = None. The pruning loop iterated without checking for None, crashing with TypeError. Added guard in both locations in build_runner_dag.

**6 slices didn't help without timing data.** We went from 4 to 6 slices. Bottleneck was 32m → 33m (effectively unchanged). The heuristic balancer doesn't have enough signal to distribute heavy packages well. This is the clearest evidence that timing-data-driven balancing is the next required step.

---

## Repos

| Repo | Location |
|------|----------|
| `mdproctor/overunity` | `/Users/mdproctor/claude/overunity` |
| `kie-overunity/kie-all` | `/Users/mdproctor/claude/kie/kie-all` |
| Workspace | `/Users/mdproctor/claude/public/overunity` |
