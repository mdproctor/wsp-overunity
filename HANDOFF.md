# Overunity Handoff

**Branch:** `issue-44-test-only-mode`
**Active issue:** #44 — Test-only mode: run tests against last compiled artifacts without recompiling
**Status:** Design complete, implementation not started

## What happened this session

1. **Backlog prioritised** — 20 issues queued in priority order: bug→core CI→dashboard→ecosystem/dx→wizard. Issue #53 (port divergent fixes) closed — all fixes already in overunity.

2. **#44 designed end-to-end:**
   - 11 decisions captured (parameter architecture, hybrid cache, dashboard overlay, provider scope, etc.)
   - Decision review (light) caught and addressed `skip`/`compile` synonym confusion
   - Spec written (1050 lines) at `docs/specs/issue-44-test-only-mode/2026-11-29-test-only-mode-design.md`
   - Spec review (standard, 1 round) caught 12 issues — all addressed (prepare job guard, test slicing dedup, validate-only install_base, auto-retry source_run_id propagation, warm-cache guard, concurrency group fix, etc.)
   - Implementation plan written (1499 lines) at workspace `plans/2026-11-29-test-only-mode.md`
   - 13 tasks across 5 batches injected into queue

## What's next

**Start Batch 1: Rename foundation + cache keys**
- Task 1: Rename `test_mode` → `build_mode` across entire codebase (mechanical search-and-replace)
- Task 2: Commit-pinned cache keys (`project-key-os-{sha}`)
- Task 3: Update test suite for new parameter names

Then Batches 2-5: workflow plumbing, build lifecycle + providers, matrix + self-healing, dashboard.

## Key context for the next session

- **The rename is pervasive.** `test_mode` appears in reactor.yml, build-level.sh, compute-matrices.py, init-dashboard.py, auto-retry.sh, run-with-progress.sh, read-config.py, index.html, and test-ci-scripts.py. The plan has exact line numbers.
- **`skip` is being dropped.** It was a synonym for `compile`. The default changes from `skip` to `compile`.
- **`run` is being replaced by `full`.** Same behavior, clearer name.
- **Two new provider functions** need implementing: `provider_check_base_installed` and `provider_check_test_ready`. All 6 providers need them.
- **The spec was revised after review.** The version at the spec path incorporates all 12 review findings. Don't re-read the decisions.md — the spec is authoritative.
- **Queue state:** The `.queue` in the project repo was updated on the #45 branch and again on the #53 branch. The queue on the current #44 branch has the full 20-item list with #44 active.

## Queue (next 5 items after #44)

| # | Title | Scale |
|---|-------|-------|
| 34 | Non-Maven provider maturity | — |
| 35 | PR-triggered builds | — |
| 24 | Self-healing effectiveness panel | — |
| 25 | Build health score | — |
| 28 | DORA-lite metrics | — |
