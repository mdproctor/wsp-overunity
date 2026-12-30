# Handoff — overunity

## Session 2026-12-30

### Issue #164 — Runner DAG: depends-on-runners:
**Status:** Implementation complete on `feat/runner-dag`. Squash reviewed (3 commits). Ready to land.

**Branch:** `feat/runner-dag` on `/Users/mdproctor/claude/overunity`

**What landed:**
- `compute-matrices.py`: `build_runner_dag()` — parses `depends-on-runners:` from pipeline stacks, topological sort, emits `runner_dag` JSON output (slot index, name, level, timeout, matrix, upstream_slots_str), prunes extracted runners from level matrices. Cap: MAX_RUNNER_DAG_SLOTS=8.
- `reactor.yml`: 8 pre-declared `runner-slot-01` through `runner-slot-08` jobs with static `needs:` and `if: contains(upstream_slots_str, ',K,')` gating. Finalize job updated. Expression count: 609 (threshold 640).
- Docs: `depends-on-runners:` table entry + Runner DAG section with constraint warning (extracted runners lose their level gate).
- Tests: runner_dag list type check, expression threshold 480→640.

**KIE impact:** maven-augment-assemble (~20m) can unblock maven-tests 13m earlier than waiting for full pnpm slice completion (~33m).

**Follow-up issues filed:**
- #165 — entire-level drain stalls downstream chain (all stacks pruned → levelN skips → chain stalls)
- #166 — no behavioral tests for build_runner_dag()
- #167 — resume_from semantics undefined for runner slots

**Next session:** `work end` to land the branch. Issues #165/#166/#167 queued.
