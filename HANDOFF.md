# Session Orientation: KIE pipeline — implement test level (kie-all#20)

## Active build to check first

```bash
gh run view 52716653162 --repo kie-overunity/kie-all
```

This build verifies the slice repin:
- `kie-sandbox-helm-chart` moved from slice-a (was 5m48s bottleneck) → slice-c
- `bpmn-editor-standalone` pin removed (was leaking transitively into slice-a anyway)

Expected: slice-a drops from 29m31s to ~24m. New bottleneck slice-c ~27m. Total ~47m.

---

## Next task: kie-all#20 — Test level

**Issue:** https://github.com/kie-overunity/kie-all/issues/20

Add a test level (L3) to the KIE pipeline that runs Maven tests in parallel slices.

### Design

```
L1: mvn install -T 1C (compile only, ~20m) → m2-L1-incubator-kie

L2 (parallel after L1):
  pnpm slices a/b/c/d  (~27m, bottleneck)
  augment+assemble     (~17m) → m2-L2-incubator-kie-augment-assemble
                                 ↑ test slices depend ONLY on this

L3 (after augment+assemble completes at ~17m, via depends-on-runners):
  test-slice-a  → mvn test -pl <subset> -DskipCompile=... [downloads m2-L2 artifact]
  test-slice-b  → mvn test -pl <subset>
  ...
```

The runner DAG (overunity#164) is already implemented. `depends-on-runners: [incubator-kie-augment-assemble]` makes test slices start at ~17m rather than waiting for pnpm to finish at ~27m.

### Key design decisions

**Known failures:** Use `-fae` (fail at end) so all tests run. Pipeline reports failures but does not gate on them. Many KIE tests will fail initially — that's expected.

**Resume:** If test-slice-b fails, resume re-runs only test-slice-b. The augment+assemble artifact (`m2-L2-incubator-kie-augment-assemble`) is already uploaded — test slices download it at start. No recompilation needed on resume.

**Compilation cannot be sliced:** The compile step (L1) is a single runner. Tests CAN be sliced because tests are independent per module. The boundary is correct: L1 compiles, L2 augments, L3 tests in parallel slices.

**Maven test slicing:** Each test slice runs `mvn test -pl <subset> -DskipITs -DskipCompile` (or equivalent). The `-pl` subsets are discovered by `generate-slices.py` running against the Maven module list. With all JARs in `~/.m2` from the L2 augment artifact, Maven skips recompilation.

### Implementation steps

1. Add `generate-slices.py` support for Maven test slicing (the pnpm slicer works; Maven may need a separate approach since module timing is unknown)
2. Add L3 to `docs/pipeline.yaml` with:
   ```yaml
   - id: L3
     slices: 4
     depends-on-runners: [incubator-kie-augment-assemble]
     repos: [incubator-kie]
     level-flags: -DskipITs -fae ... [test flags]
   ```
3. Test: trigger a build and check that test slices start at ~17m (before pnpm finishes)
4. Handle failures: ensure `-fae` causes all slices to complete even with test failures

---

## Current pipeline state

| Item | Status |
|------|--------|
| Total wall-clock | ~57m (pre-repin build), expect ~47m after repin |
| L1 (compile) | 20m — genuine floor |
| L2 pnpm bottleneck | 29m (pre-repin), expect 27m after |
| L2 augment+assemble | 17m22s |
| Test level (L3) | Not yet — this session's goal |

## Repos

| Repo | Location |
|------|----------|
| `mdproctor/overunity` | `/Users/mdproctor/claude/overunity` |
| `kie-overunity/kie-all` | `/Users/mdproctor/claude/kie/kie-all` |

## Key facts for next session

- Runner DAG: `depends-on-runners:` at stack level, implemented in overunity, ready to use
- augment+assemble artifact: `m2-L2-incubator-kie-augment-assemble` — uploaded by augment+assemble runner, downloaded by test slices
- Tests skipped in L1/L2: all levels use `-DskipTests -DskipITs` — L3 is the first level that runs tests
- Known failures expected: KIE is in migration; not all tests pass. Use `-fae`, report failures, don't gate.
