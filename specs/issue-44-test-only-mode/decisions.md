## D1: Parameter architecture

**Choice:** Clean 2x2 decomposition — `test_mode` encodes compile×test as `dry|compile|run|test-only`. Test slicing is an orthogonal concern that works naturally in all modes because `test_only` per-matrix-entry has consistent semantics at both scopes.
**Alternatives:**
- Decomposed boolean flags (`compile: bool`, `test: bool`) — more explicit but breaks the existing `test_mode` interface for no gain
- Keep `test_mode` as-is with only 3 values — leaves the 2x2 incomplete, forces workarounds
**Rationale:** The existing `test_only` flag on matrix entries already means "run tests, don't compile." A global `test_mode=test-only` is the same semantics at run scope. No overloading, no tension.
**Trade-offs:** `test_mode` name is slightly misleading (controls compilation too) but renaming would break all existing consumers
**Sources:** scripts/build-level.sh:131-134 (existing test_only handling), scripts/compute-matrices.py:277 (per-entry flag), scripts/providers/INTERFACE.md (provider_test_cmd)
**Exploration:** quick
**Status:** captured

## D2: Artifact source strategy — hybrid cache + artifacts

**Choice:** Hybrid approach — commit-pinned snapshot cache as fast path, cross-level artifact download from `source_run_id` as fallback.
**Alternatives:**
- Cache-only with commit-pinned key — fast but fragile (LRU eviction under 10GB limit)
- Artifact-only via `source_run_id` — durable but slower (per-level zip downloads)
**Rationale:** Cache and artifacts cover each other's weaknesses. Cache is fast but evictable; artifacts are immutable but slower. Hybrid tries cache first, falls back to artifacts, fails fast if both miss.
**Trade-offs:** Two mechanisms to coordinate. `source_run_id` becomes a required input for test-only mode (acceptable — explicit is a feature for manual triggers).
**Sources:** .github/workflows/reactor.yml:559-564 (cache restore), reactor.yml:556-558 (artifact download)
**Exploration:** deep-analysis
**Depends on:** D1 (test-only as a test_mode value)
**Status:** captured

## D3: Cache key improvement — commit-pinned

**Choice:** Change snapshot cache key from `project-key-os-latest` to `project-key-os-{commit_sha}`. Benefits all build modes (safer resume/retry), not just test-only.
**Alternatives:**
- Keep sliding `latest` key — simpler but vulnerable to overwrites between builds
- Run-ID pinned key — too specific, can't share between compile and test-only runs on the same commit
**Rationale:** Commit-pinned is deterministic, concurrent-safe, and validatable. Test-only restores by commit SHA and can detect cache miss cleanly. Also improves auto-retry resume reliability.
**Trade-offs:** More cache entries means faster LRU eviction on high-activity repos. Mitigated by artifact fallback (D2).
**Sources:** .github/workflows/reactor.yml:559-564 (current cache key)
**Exploration:** deep-analysis
**Depends on:** D2 (hybrid strategy uses commit-pinned cache as fast path)
**Status:** captured

## D4: source_run_id — required input for test-only

**Choice:** `source_run_id` is a required workflow input when `test_mode=test-only`. Serves triple duty: artifact fallback, dashboard provenance, and validation.
**Alternatives:**
- Optional (auto-detect last green compile run via API) — fragile, rate limits, race conditions
- Not needed (cache-only) — no provenance link, no artifact fallback
**Rationale:** Manual trigger means someone is explicitly saying "test against THIS build." Making the source explicit is consistent with the manual-only trigger decision.
**Trade-offs:** Extra input parameter. Users must know the run ID of the compile build.
**Sources:** GitHub Actions download-artifact@v4 supports `run-id` parameter
**Exploration:** quick
**Depends on:** D2 (artifact fallback needs run ID)
**Status:** captured

## D5: Provider scope — all providers from day one

**Choice:** Test-only mode works across all providers (maven, npm, gradle, rust, dotnet, custom).
**Alternatives:**
- Maven-only first — ship for casehub-all, generalize later
- Provider-agnostic plumbing, Maven-tested — works in theory for others but untested
**Rationale:** The workflow/matrix plumbing is already provider-agnostic. Every provider implements `provider_test_cmd`. No extra work to support all providers.
**Trade-offs:** Can't validate non-Maven providers without real consumer repos using them.
**Sources:** scripts/providers/INTERFACE.md (provider_test_cmd is a required function for all)
**Exploration:** quick
**Status:** captured

## D6: Pre-build steps — skip compile only

**Choice:** Test-only skips compilation but keeps `provider_install_base` and `provider_validate_artifacts`.
**Alternatives:**
- Skip install_base too — faster but fragile if snapshot cache is incomplete
- Provider decides via new `provider_test_only_setup()` — over-engineered for the current need
**Rationale:** install_base resolves the dependency chain (parent POMs, platform modules). validate_artifacts verifies the source run's outputs are intact. Both are cheap and prevent hard-to-debug test failures from missing dependencies.
**Trade-offs:** Slightly slower than skipping everything, but the safety is worth it.
**Sources:** scripts/build-level.sh:45-50 (pre-build flow), scripts/providers/INTERFACE.md:14-18
**Exploration:** quick
**Status:** captured

## D7: Dashboard UX — full overlay

**Choice:** Full overlay as specced — blue compile baseline with progressive green/red test overlay. Test-only build carries forward ALL phase data from the compile build, sets status to `testing`, overlays test results as they complete.
**Alternatives:**
- Independent build with link — simpler rendering, just a "compiled from" reference
- Independent with compile stats carried — own entry but with module/LOC context
**Rationale:** The overlay gives immediate visual feedback: what was compiled, what's being tested, how tests are progressing. This is the key UX differentiator for test-only mode.
**Trade-offs:** Requires new phase status (`testing`), new CSS, dual data source rendering in phaseBox(), and history linking. Significant dashboard JS/CSS work.
**Sources:** scripts/backends/dashboard/cloudflare/index.html:618-650 (phaseBox), :815-846 (renderHistory), :64-72 (status CSS)
**Exploration:** quick
**Status:** captured

## D8: Dashboard data source — read from backend

**Choice:** init-dashboard.py queries the dashboard Worker for the `source_run_id`'s progress data, copies phase metadata (durations, module counts, LOC), sets status to `testing`.
**Alternatives:**
- Pass as workflow input — limited by GitHub's 65k input size
- Download from build artifacts — works without dashboard but adds coupling
**Rationale:** Dashboard Worker already stores all build progress data. Single source of truth, already accessible via HTTP, no size limits.
**Trade-offs:** Requires dashboard backend to be configured. For `none` backend, this data isn't available — test-only would render without compile overlay context.
**Sources:** scripts/backends/dashboard/cloudflare/worker/ (existing Worker), scripts/init-dashboard.py:217-232 (current init structure)
**Exploration:** quick
**Depends on:** D7 (overlay needs compile phase data)
**Status:** captured

## D9: Trigger mode — manual only

**Choice:** Manual trigger only — `test_mode=test-only` as a workflow input. No auto-trigger from compile builds.
**Alternatives:**
- Auto-trigger included — reactor.yml dispatches test-only on compile success. Complex, recursive run detection needed.
- Manual + reusable trigger action — composite action consumers wire into on-success handler
**Rationale:** Manual trigger is the simplest path. Auto-trigger is a separate concern that can be added later without changing the test-only implementation.
**Trade-offs:** Users must manually trigger test-only builds (or wire their own CI automation).
**Sources:** .github/workflows/reactor.yml:10-13 (workflow_dispatch inputs)
**Exploration:** quick
**Status:** captured
