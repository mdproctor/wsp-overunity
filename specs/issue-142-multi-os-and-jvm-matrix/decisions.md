# Decisions: issue-142-multi-os-and-jvm-matrix

## D1: Compile-once + test-matrix (not full-stack matrix)

**Choice:** Compiled artifacts are produced once (on the project's default OS/JVM). Only `mode: test` levels can declare `os-matrix` and `java-matrix`. Compile levels ignore these fields.
**Alternatives:**
- Full matrix on any level — artifact uploads tagged with OS/JVM combo suffix. Enables catching compile failures on specific JVMs, but requires renaming every artifact upload/download in reactor.yml. Massive complexity for marginal value.
- Global matrix (all levels on all combos) — 9× all compute, wastes runners on JVM variations that pnpm/TypeScript levels don't need.
**Rationale:** Test failures (file-path handling, threading, platform APIs, JVM behavior) are the actual value of multi-OS/JVM coverage. Java compilation is binary-platform-independent (Maven sets `--release`). Apache KIE's existing CI uses this exact pattern.
**Trade-offs:** Compile failures on non-default JVMs go undetected. In practice these are extremely rare for well-maintained Java projects with explicit `--release` settings.
**Sources:** reactor.yml artifact upload/download patterns; build-level.sh artifact collection; Apache KIE CI conventions
**Exploration:** quick
**Status:** captured

---

## D2: matrix-when per level in pipeline.yaml

**Choice:** Each `mode: test` level can declare `matrix-when: [mode1, mode2]`. When the current `build_mode` is in the list, the matrix is expanded (os-matrix × java-matrix × slices). Otherwise the level runs single-combo (default OS/JVM).
**Alternatives:**
- Separate workflow input `expand_matrix: true/false` — caller decides at trigger time, matrix declared in pipeline.yaml. Clean separation but two places to manage.
- New hard-coded `build_mode=nightly` — coarse, no per-level control, conflates scheduling with build scope.
**Rationale:** Per-level control stays co-located with the matrix declaration. Different levels can have different activation modes. Composable with any build_mode value.
**Trade-offs:** Each project must explicitly declare `matrix-when`; no global "matrix on" toggle. Acceptable since every project has different needs.
**Sources:** compute-matrices.py --build-mode argument; `collect_test_slices` build_mode gating
**Exploration:** quick
**Status:** captured

---

## D3: run-when per level for build_mode inclusion

**Choice:** Each level can declare `run-when: [mode1, mode2]` to control which build_modes include it. Defaults: `mode: test` levels → `[full, test]`; compile levels → all modes except `dry`. Unknown build_mode values (e.g. `nightly`) are compared against `run-when` lists directly — a level with `run-when: [full, nightly]` runs on `build_mode=nightly`.
**Alternatives:**
- Treat all unknown modes as `full` globally — simpler but non-configurable, can't restrict a level to only `nightly`.
**Rationale:** User said every project is different; configurable per-level is the right granularity. Consistent with `matrix-when` pattern.
**Trade-offs:** Slightly more config to write for non-default scheduling. Defaults cover the common cases with no config needed.
**Sources:** compute-matrices.py level gating (`build_mode not in ('full', 'test')`)
**Exploration:** quick
**Status:** captured

---

## D4: Matrix expansion disables depends_on_runners (runner-slots → regular level jobs)

**Choice:** When a test level's matrix IS expanded (build_mode in matrix-when), `depends_on_runners` is NOT propagated to the matrix entries. The expanded entries become a regular level matrix job (waits for the previous level to complete). When matrix is NOT expanded (single combo), `depends_on_runners` propagates normally → runner-slot jobs → 10m time saving from early start.
**Alternatives:**
- Raise MAX_RUNNER_DAG_SLOTS to accommodate full expansion (e.g. 36 slots for 4 slices × 9 combos). Requires pre-declaring 36 runner-slot jobs in reactor.yml — impractical at scale.
- Prohibit matrix on levels with depends-on-runners — too restrictive, blocks the KIE use case.
**Rationale:** Nightly builds are not time-sensitive; dropping the 10m early-start optimization is acceptable. Full builds (single combo, matrix off) retain the optimization. Keeps DAG slots within the 8-slot limit. Zero reactor.yml structural changes.
**Trade-offs:** On matrix-expanded builds, L3 Java tests start after L2 pnpm completes (~27m) instead of ~18m. Acceptable for nightly.
**Depends on:** D2 (matrix-when), D3 (run-when)
**Sources:** build_runner_dag() slot limit (MAX_RUNNER_DAG_SLOTS=8); reactor.yml runner-slot-01..08 pre-declarations
**Exploration:** quick
**Status:** captured
