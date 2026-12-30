# Session Orientation: KIE pipeline — two experiments running + runner DAG to implement

## Two builds in flight

### Build 52646892500 — L1 removal experiment (just triggered)
```bash
gh run view 52646892500 --repo kie-overunity/kie-all
```
**Hypothesis:** Maven reactor is self-sufficient — `kie-maven-plugin` and `kogito-maven-plugin`
install to `~/.m2` in topological order before any consumer module runs. L1's 23m of
pre-compilation is unnecessary.

**If it passes:** Pipeline drops to ~35m total (warm-cache 2m + L2 pnpm 33m). L1 is gone.
**If it fails:** The error message names the exact missing plugin. Use that to scope a minimal
L1 (just those plugin modules + `-am`), which should be much faster than the current 23m.

Also contains: slice-pins (`dmn-editor-standalone→a`, `bpmn-editor-standalone→d`) which
should rebalance pnpm slices from 33m bottleneck toward ~29-31m.

---

## What to do now: implement the runner DAG (#164)

**Issue:** mdproctor/overunity#164
**Repo:** `/Users/mdproctor/claude/overunity`
**Branch:** create `feat/runner-dag`

### The design

Extend the pipeline DSL so individual stacks can declare `depends-on-runners:` pointing
to specific prior runner names rather than whole levels. A "level" remains valid shorthand
for a group of runners with identical dependencies.

**Current model:** Level N must fully complete before Level N+1 starts.

**Runner DAG model:** Each runner (stack) declares its own upstream dependencies.

```yaml
levels:
- id: L2
  stacks:
  - name: maven-augment-assemble
    repos: [incubator-kie]
    build-cmd:
      incubator-kie: bash scripts/build-kie-augment-assemble.sh
    # no depends-on-runners — starts immediately after warm-cache

  - name: pnpm-slice-a
    repos: [incubator-kie-tools]
    depends-on-runners: [L1]       # waits for L1 runner
    provider: pnpm

- id: L3
  stacks:
  - name: maven-tests
    depends-on-runners: [maven-augment-assemble]  # starts at 20m, not 33m
    repos: [incubator-kie]
```

### Implementation scope in overunity

The key files:

1. **`scripts/compute-matrices.py`** — currently emits `depends_on` as level-to-level.
   Needs to emit per-runner `needs:` entries when `depends-on-runners:` is set on a stack.
   Each runner becomes a named GitHub Actions job entry with its own `needs:` list.

2. **`reactor.yml`** — currently uses matrix jobs (all entries in a level share `needs:`).
   Fine-grained runner deps require individual named jobs (not matrix). This is the larger change.
   GitHub Actions `needs:` is static YAML — all possible jobs must be pre-declared.

   The reactor generates level jobs dynamically from matrices. With runner DAG, it would need
   to generate individual job stubs for each runner, each with their own `needs:`.

### Key constraint
GitHub Actions `needs:` is STATIC — it can't be computed at runtime. The reactor.yml must
pre-declare all possible runner jobs with their dependencies baked in at YAML generation time.
This means compute-matrices.py needs to output a full job DAG, not just matrix configs.

**Alternative:** Use a lightweight fan-out approach — a single coordinator job that dynamically
triggers individual runner jobs via `workflow_dispatch`. But this loses GitHub's native job
parallelism model.

### Likely approach
Pre-declare all runner jobs as individual named jobs in reactor.yml, with per-job `needs:`.
The job count is bounded by the pipeline.yaml config (known at commit time). This is more
verbose than matrix jobs but enables the per-runner dependency model.

---

## Completed this session

| Change | Repo | Impact |
|--------|------|--------|
| Merged L3+L4 into L2 parallel runner | overunity + kie-all | 83m → 65m |
| Added `extra-stacks:` to compute-matrices | overunity | Infrastructure for mixed-provider levels |
| Slice-pins feature in generate-slices.py | overunity | Pin heavy pnpm packages to specific slices |
| Pinned dmn-editor-standalone→a, bpmn-editor-standalone→d | kie-all | Expected: 33m → ~29-31m |
| Removed L1 entirely (experiment) | kie-all | Expected: 65m → ~35m (or learn what's needed) |
| Created runner DAG issue | overunity #164 | Tracks the next big win |
| Created L1 elimination tracking issue | kie-all #19 | Linked to #164 |

## Repos

| Repo | Location |
|------|----------|
| `mdproctor/overunity` | `/Users/mdproctor/claude/overunity` |
| `kie-overunity/kie-all` | `/Users/mdproctor/claude/kie/kie-all` |
