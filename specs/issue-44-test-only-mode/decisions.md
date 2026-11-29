## D1: Parameter architecture — rename and clean decomposition

**Choice:** Rename `test_mode` → `build_mode`. Clean 2x2 enum: `dry|compile|test|full`. Drop `skip` (synonym of `compile`) and `run` (vague — replaced by `full`). Rename throughout: workflow inputs, build-level.sh, compute-matrices.py, init-dashboard.py, dashboard frontend.
**Alternatives:**
- Keep `test_mode` with backward-compat synonyms — accumulates tech debt for zero benefit at pre-release
- Decomposed boolean flags (`compile: bool`, `test: bool`) — more explicit but overkill for a workflow input
**Rationale:** Pre-release, zero consumers. The 2x2 (compile × test) is the right model, and the parameter name should reflect it. Each enum value maps to exactly one cell. No synonyms, no ambiguity.
**Trade-offs:** Requires renaming all references across the codebase. Mechanical, one-time cost.
**Sources:** .github/workflows/reactor.yml:10-13,54-62 (current input), scripts/build-level.sh:107-112 (skip/compile handling), review R1-02, R1-12
**Exploration:** deep-analysis
**Status:** captured

## D2: Artifact source — hybrid cache + artifacts with honest constraints

**Choice:** Commit-pinned snapshot cache as primary path. Cross-level artifact download from `source_run_id` as fallback. Artifact fallback has a ~24-hour window (current retention-days: 1). Document this constraint — don't increase retention globally.
**Alternatives:**
- Cache-only — fast but fragile under LRU eviction
- Artifact-only — durable but slower. Increasing retention increases storage cost for all builds.
- Increase retention for test-snapshot artifacts only — adds complexity for marginal benefit
**Rationale:** Cache and artifacts cover each other's weaknesses within a ~24hr window. The typical compile→test flow happens within minutes to hours. Beyond 24hr, cache is the only path — if evicted, fail fast.
**Trade-offs:** Test-only triggered >24hr after compile loses artifact fallback. Cache-only reliability depends on repo CI activity volume.
**Sources:** .github/workflows/reactor.yml:559-564 (cache), reactor.yml:576 (retention-days: 1), review R1-04
**Exploration:** deep-analysis
**Status:** captured

## D3: Cache key — commit-pinned

**Choice:** Change snapshot cache key from `project-key-os-latest` to `project-key-os-{commit_sha}`. Benefits all build modes — safer resume, retry, and test-only.
**Alternatives:**
- Sliding `latest` key — vulnerable to overwrites between builds
- Run-ID pinned — too specific, can't share between compile and test builds on same commit
**Rationale:** Deterministic, concurrent-safe, validatable. Test builds on the same commit automatically match the compile build's cache.
**Trade-offs:** More cache entries, faster LRU eviction on high-activity repos.
**Sources:** .github/workflows/reactor.yml:559-564 (current cache key)
**Exploration:** deep-analysis
**Status:** captured

## D4: source_run_id — optional input

**Choice:** `source_run_id` is an optional workflow input for `build_mode=test`. If provided: artifact fallback + dashboard provenance (overlay linking). If omitted: cache-only, dashboard renders test build independently.
**Alternatives:**
- Required input — unnecessary friction for same-commit test builds where cache matches automatically
- Auto-detect last green compile run — adds API dependency for marginal benefit
**Rationale:** With commit-pinned cache (D3), same-commit test builds match automatically. source_run_id is only needed for: (a) artifact fallback, (b) dashboard overlay linking. Both are nice-to-haves, not requirements.
**Trade-offs:** Without source_run_id, no artifact fallback if cache miss. Dashboard overlay degrades to independent build display.
**Sources:** GitHub Actions download-artifact@v4 supports `run-id` param, review R1-03
**Exploration:** deep-analysis
**Depends on:** D3 (commit-pinned cache makes same-commit automatic)
**Status:** revised (was: required → now: optional)

## D5: Provider scope — all providers, provider_cache_paths covers it

**Choice:** build_mode=test works across all providers. Each provider's `provider_cache_paths()` already returns the paths that contain compiled outputs. The snapshot cache saves/restores those paths.
**Alternatives:**
- Maven-only first — unnecessary since the plumbing is provider-agnostic
- Add provider_test_cache_paths() — over-engineered; existing cache paths already contain compiled outputs
**Rationale:** `provider_cache_paths()` returns whatever each provider needs cached (Maven: ~/.m2/repository, npm: node_modules, etc.). Snapshot cache saves these. Test mode restores them. No new interface function needed.
**Trade-offs:** Non-Maven providers are untested in test mode until real consumers exist. If a provider's cache paths don't include compiled test classes, it will fail — but that's a provider bug, not an architecture issue.
**Sources:** scripts/providers/INTERFACE.md (provider_cache_paths), review R1-08
**Exploration:** quick
**Status:** captured

## D6: Pre-build steps — validate, don't install

**Choice:** In test mode, replace `provider_install_base` with a validate-only check. Verify base modules exist in cache; fail fast with a clear error if missing. Never silently recompile in test mode. Keep `provider_validate_artifacts`.
**Alternatives:**
- Run install_base normally — silently recompiles if cache incomplete, violating test-only contract
- Skip install_base entirely — no safety net for missing dependencies
- Add provider_validate_base() interface function — cleaner but adds interface complexity
**Rationale:** Test mode's contract is "no compilation." Silent recompilation via install_base breaks that contract. Validation without installation catches missing deps without side effects.
**Trade-offs:** If base modules are missing, test mode fails where install_base would have self-healed. This is correct — the user should re-run a compile build, not silently compile in test mode.
**Sources:** scripts/build-level.sh:45-50, review R1-09
**Exploration:** deep-analysis
**Depends on:** D1 (test as a build_mode value)
**Status:** revised (was: keep install_base → now: validate-only)

## D7: Dashboard UX — full overlay

**Choice:** Full overlay — blue compile baseline with progressive green/red test overlay. New phase status `testing`. Carry forward ALL phase data from compile build, overlay test results as they complete.
**Alternatives:**
- Independent build with link — simpler but loses the visual compile+test correlation
- Independent with compile stats carried — middle ground but doesn't achieve the "one view, full picture" goal
**Rationale:** The overlay gives immediate visual feedback: what was compiled, what's being tested, how tests are progressing. Worth the CSS/JS complexity.
**Trade-offs:** New phase status, dual data source rendering, significant dashboard work. Graceful degradation: without dashboard backend or source_run_id, falls back to independent build display.
**Sources:** index.html:618-650 (phaseBox), :815-846 (renderHistory), :64-72 (status CSS)
**Exploration:** quick
**Status:** captured

## D8: Dashboard data source — backend with graceful fallback

**Choice:** init-dashboard.py queries dashboard Worker for source build's progress data. Fallback: if no backend or source_run_id missing, render as independent build (no overlay).
**Alternatives:**
- Store compile summary as JSON artifact alongside compiled outputs — backend-independent but adds artifact coupling
- Pass as workflow input — limited by GitHub's 65k input size
**Rationale:** Dashboard Worker already stores all build progress data. Graceful degradation for the `none` backend.
**Trade-offs:** Full overlay requires both dashboard backend AND source_run_id. Missing either degrades to independent display.
**Sources:** scripts/init-dashboard.py:217-232, review R1-10
**Exploration:** quick
**Depends on:** D7 (overlay needs compile phase data), D4 (source_run_id for provenance)
**Status:** revised (was: hard dependency → now: graceful fallback)

## D9: Trigger mode — manual only, document workflow_run pattern

**Choice:** Manual trigger only — `build_mode=test` as a workflow input. Document `workflow_run` as a recommended consumer-side automation pattern for compile→test pipelines.
**Alternatives:**
- Auto-trigger in reactor.yml — complex, recursive run detection needed
- Composite action for consumers — unnecessary since workflow_run handles it natively
**Rationale:** `workflow_run` is the right mechanism for compile→test automation but it's consumer-side, not reactor.yml. Document the pattern including how `source_run_id` auto-populates from `github.event.workflow_run.id`.
**Trade-offs:** Users must set up their own workflow_run trigger or trigger manually.
**Sources:** GitHub Actions workflow_run trigger, review R1-07
**Exploration:** quick
**Status:** revised (was: no auto-trigger mention → now: document workflow_run pattern)

## D10: Concurrency group — build_mode-aware

**Choice:** Include `build_mode` in concurrency group key: `overunity-${{github.repository}}-${{inputs.build_mode}}`. Compile and test builds run concurrently without cancelling each other.
**Alternatives:**
- Keep current group (not mode-aware) — test and compile builds cancel each other
- No concurrency control for test mode — risks resource contention
**Rationale:** Test and compile builds are complementary, not competing. A test build testing against a compile's output must not be cancelled when a new compile starts.
**Trade-offs:** Two concurrent builds consume more runner minutes. Acceptable — they're doing different work.
**Sources:** .github/workflows/reactor.yml:107-109 (current concurrency group), review R1-06
**Exploration:** quick
**Status:** captured (new decision from review)

## D11: Build lifecycle — test-mode-aware behaviors

**Choice:** Three lifecycle changes for test mode: (a) skip artifact upload (nothing new compiled), (b) self-healing skips compilation repair classes (corrupt_jar, cdn_resolution, corrupt_jandex) — only test-relevant repairs apply, (c) auto-retry distinguishes flaky-test (retry as test) from missing-artifact (fail with message to re-compile).
**Alternatives:**
- No changes — wasted uploads, misleading self-healing, blind retries
**Rationale:** Test mode has different failure modes and lifecycle needs. The existing mechanisms are build-centric and need test-mode awareness.
**Trade-offs:** More conditional logic in build-level.sh and run-with-progress.sh. Worth the correctness.
**Sources:** scripts/build-level.sh:143-152, scripts/run-with-progress.sh, scripts/auto-retry.sh, review R1-11
**Exploration:** quick
**Status:** captured (new decision from review)
