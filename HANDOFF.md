# Session Orientation: KIE pipeline — L3/L4 test levels implemented

## Active build to check first

```bash
gh run view 52821526991 --repo kie-overunity/kie-all
```

This build verifies the slice repin:
- `kie-sandbox-helm-chart` moved from slice-a (was 5m48s bottleneck) → slice-c
- `bpmn-editor-standalone` pin removed (was leaking transitively into slice-a anyway)

Expected: slice-a drops from 29m31s to ~24m. New bottleneck slice-c ~27m. Total ~47m.

After this build completes, trigger a fresh build to validate L3/L4 test levels:
```bash
gh workflow run CI --repo kie-overunity/kie-all -f build_mode=compile
```

---

## What was implemented this session: L3/L4 test levels (kie-all#20)

Both levels use `mode: test` — a new overunity feature landed this session.

### Design rationale

**Key insight:** Test topology is flat. All JARs are pre-built in ~/.m2 (from
augment+assemble). Module tests are independent — no compile-DAG constraints.
Pure load-balancing by estimated test time.

Each test runner gets ALL code (full checkout) but runs only a SUBSET of
tests. The slice controls which tests EXECUTE, not which code is available.
This avoids cross-runner dependency entirely.

This is the right design for KIE's interconnected monorepo: isolation ("run
only tests for what I changed") is not meaningful at this scale. Every change
could affect 200+ downstream modules. Full-pipeline test validation is correct.

```
L2 (parallel after L1, 20m):
  pnpm slices a/b/c/d  (~27m — builds all 145 pnpm packages)
  augment+assemble     (~17m — Quarkus augmentation + assembly)

L3 (after L2 at ~27m, parallel with L4):
  java-test-slice-a  → mvn test -pl <~module subset> -DskipITs -fae
  java-test-slice-b
  java-test-slice-c
  java-test-slice-d

L4 (after L2 at ~27m, parallel with L3):
  ts-test-slice-a  → pnpm run test --filter <package subset>
  ts-test-slice-b
  ts-test-slice-c
  ts-test-slice-d
```

### What `mode: test` does (across all changed files)

**generate-slices.py:** `assign_test_modules` — flat bin-pack by estimated test
time. Only modules with `src/test/` included. No base, no connected components.
Skips aggregator XML generation (build-level.sh uses provider_test_slice_flags).

**compute-matrices.py:** Injects `test_only: true` into all matrix entries for
`mode: test` levels. Relaxes the fully-pruned ValueError for such levels (OK
when all stacks are runner-slots depending on a specific prior runner).

**build-level.sh:** When `TEST_ONLY=true` and slice mode: uses
`provider_test_slice_flags` if available, else falls back to `provider_slice_flags`.

**maven/provider.sh:** `provider_test_slice_flags` returns `-pl $modules` (no
`-am`). `-am` would re-run ancestor module tests — wrong for test slicing where
all JARs are pre-installed.

**pnpm/provider.sh:** `provider_test_cmd` returns `pnpm run test`. Slice
filters (`--filter ./pkg`) are appended by build-level.sh. pnpm 8+ accepts
`--filter` after the subcommand.

### L3 flags (kie-all/docs/pipeline.yaml)

```yaml
level-flags: -DskipITs=true -Dsurefire.redirectTestOutputToFile=true
  -Dcheckstyle.skip=true -Dformatter.skip=true -Darchunit.skip=true
  -Denforcer.skip=true -Dinvoker.skip=true -Darchetype.test.skip=true
```

`-fae` is built into `provider_test_cmd` (`mvn test -fae -T 1C --batch-mode -ntp`).

---

## Pending follow-up: depends-on-runners optimization for L3

The current design has L3 (Java tests) depending on all of L2 (`depends-on: [L2]`).
This means Java tests start at ~27m (after pnpm slices complete).

The optimal design: L3 depends only on `augment+assemble` via `depends-on-runners`,
starting Java tests at ~17m. This saves ~10m of wall-clock time.

**Blocker:** When all stacks in a level have `depends-on-runners`, the level matrix
is empty (fully pruned). reactor.yml gates downstream levels on `level3.result`.
If level3 is skipped (empty matrix), it completes in <1s, so level4 could start
before the runner-slots finish. Needs investigation into whether finalize waits
for all runner-slots (it does, via `needs: [..., runner-slot-01...]`) vs whether
L4's gate on L3.result is problematic if L3 is skipped/instant.

The relaxed ValueError is already in place (this session's compute-matrices.py
change). The remaining work is verifying the gating is correct.

---

## Current pipeline state

| Item | Status |
|------|--------|
| Total wall-clock (expected) | ~47m (after slice repin) + tests |
| L1 (compile) | 20m — genuine floor |
| L2 pnpm bottleneck | ~27m (after repin, unverified) |
| L2 augment+assemble | ~17m |
| L3 Java tests | Implemented, needs first build validation |
| L4 TS tests | Implemented, needs first build validation |

## Repos

| Repo | Location |
|------|----------|
| `mdproctor/overunity` | `/Users/mdproctor/claude/overunity` |
| `kie-overunity/kie-all` | `/Users/mdproctor/claude/kie/kie-all` |

## Commits this session

- **overunity** `f1c82831`: feat(test-levels): add mode: test for parallel test slicing
- **kie-all** `234ca65`: feat(kie-all#20): add L3 (Java) and L4 (TypeScript) test levels
