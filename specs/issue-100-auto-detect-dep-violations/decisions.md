## D1: Provider scope

**Choice:** Maven-first implementation, respecting provider SPI boundary
**Alternatives:**
- Provider-agnostic from the start — would require implementations for providers that don't currently exercise cross-repo module topologies
- Maven-specific with orchestration-layer POM parsing — violates the SPI boundary established in issue-002
**Rationale:** Cross-repo module dependencies are a topology-level concern (monorepo-with-submodules), not Maven-specific. npm workspaces, Gradle multi-project builds, Cargo workspaces, and .NET solutions all share this pattern. The provider SPI already has `provider_discover_modules` and `provider_module_graph` as optional functions with no-op stubs in all non-Maven providers (issue-002). The correct framing is "implement for Maven first" — the detection logic must not embed new POM-specific parsing in the orchestration layer. POM parsing for artifact discovery is centralized via `check-cycles.py` (see D2), which is a pre-existing SPI boundary concern to be addressed in a follow-up.
**Trade-offs:** Only Maven consumers benefit initially. Future providers must implement their own artifact scanning if they exercise cross-repo module topologies.
**Sources:** scripts/providers/INTERFACE.md, scripts/check-cycles.py, docs/blog/2026-11-30-mdp06-four-scripts-one-spi.md, wksp/specs/issue-002-generics-audit/decisions.md
**Exploration:** quick
**Status:** revised (R1-02, R1-03: corrected factually incorrect "Maven-specific" framing; acknowledged SPI boundary)

## D2: Artifact-to-repo mapping strategy

**Choice:** Reuse check-cycles.py's build_artifact_map() with --output-map flag
**Alternatives:**
- Naming convention prefix matching — zero-config but fragile (repo `work` vs `workers` ambiguity), guessing instead of knowing
- Explicit mapping file — accurate but requires consumers to maintain it manually
- New POM scan in config job (original choice) — duplicates check-cycles.py's existing scan_artifacts() and build_artifact_map(), adds submodule init cost to config job critical path
- Full checkout scan at each level — expensive and redundant
- Cache-state inspection — unreliable due to stale artifacts from prior runs
**Rationale:** check-cycles.py already has scan_artifacts() (line 96-121) and build_artifact_map() (line 157-175) with collision detection. It already runs in the prepare job after submodule init (reactor.yml:578). Adding an --output-map flag to emit the map as JSON avoids a third implementation of artifact-to-repo mapping. The map is saved to Actions cache with a key derived from the submodule SHA manifest, making it available for both fresh and resume runs without requiring config job submodule init.
**Trade-offs:** Ties artifact map generation to the prepare job's lifecycle. Resume runs use cached map — may be stale if POMs changed between runs, but this is consistent with existing resume semantics (prepare is fully skipped on resume).
**Sources:** scripts/check-cycles.py:96-175 (scan_artifacts, build_artifact_map), .github/workflows/reactor.yml:578 (check-cycles invocation), .github/workflows/reactor.yml:529 (prepare job skip on resume)
**Exploration:** deep-analysis
**Status:** revised (R1-05: eliminated code duplication by reusing check-cycles.py; R1-06: removed config job submodule init cost)

## D3: Map distribution mechanism

**Choice:** Actions cache with submodule SHA manifest key, produced by prepare job
**Alternatives:**
- Config job step output (`needs.config.outputs.artifact-map`) — requires config job to have submodule access and do its own POM scanning; adds submodule init to critical path
- Build artifact upload/download — per-run scope doesn't survive resume (new run); would require cross-run artifact access
- Per-level regeneration — redundant work, requires submodule init at every level
**Rationale:** Actions cache persists across runs of the same workflow and branch. The prepare job generates the map via check-cycles.py and saves it to cache with key `artifact-map-${SHA_MANIFEST_HASH}`. Level jobs restore from cache. On resume runs (prepare skipped), the cache from the original run is still available. Cache key includes SHA manifest hash to auto-invalidate when submodule commits change.
**Trade-offs:** Actions cache is branch-scoped with 10GB limit and 7-day eviction. The artifact map is small (few KB), so limits are not a concern. Cache restore adds ~2-3s to each level job. If cache is evicted between original and resume run (unlikely within 7 days), detection is disabled (safe default).
**Sources:** .github/workflows/reactor.yml:578 (prepare job check-cycles invocation), .github/workflows/reactor.yml:529 (prepare job skip condition)
**Exploration:** quick
**Status:** revised (R1-05, R1-06 cascade: map generation moved from config to prepare, changing distribution from step output to Actions cache)

## D4: Resume robustness

**Choice:** Cached artifact map with SHA-manifest key; resume runs restore from cache
**Alternatives:**
- Config job always re-runs with fresh map (original design) — requires submodule init in config job, adding cost to critical path on every run including resume
- Generate at each level — requires submodule init at every level, redundant
- No resume support for detection — resume runs skip detection entirely
**Rationale:** The artifact map changes only when submodule commits change (new code = new POMs). SHA manifest keying ensures the cache auto-invalidates when this happens. Resume runs use the cached map from the original prepare job, which is correct because resume retries a failed level with the same code as the original run.
**Trade-offs:** If POMs change between the original run and a resume (e.g., developer pushes a fix and resumes), the cached map may be stale. This is consistent with existing resume semantics — the prepare job is fully skipped on resume, so ALL prepare-job outputs are from the original run. A full re-run (not resume) is appropriate when code changes.
**Sources:** .github/workflows/reactor.yml:529 (prepare job skip condition: `inputs.resume_from == ''`)
**Exploration:** quick
**Depends on:** D2 (reuse check-cycles.py in prepare job)
**Status:** revised (R1-10: acknowledged real trade-offs instead of claiming "none")

## D5: Scope — tier 1 only (proactive detection)

**Choice:** Scope to proactive auto-detection only. No self-healing fallback, no dashboard stale-exclusion reporting.
**Alternatives:**
- All three tiers (proactive + stale detection + self-healing) — larger scope, stale detection partially exists already, self-healing is a fallback for a system that should be correct proactively
- Proactive + self-healing — adds safety net but increases scope
**Rationale:** Proactive detection eliminates the root cause. Existing stale module stripping in build-level.sh:167-183 already serves as a de facto tier 2 — it removes exclusions for modules that no longer exist in the repo. This is not new work for issue-100 but a pre-existing safety net. Self-healing (tier 3) is a fallback for cases the proactive scan misses. No tests currently exist for detect-cross-level-deps.py — comprehensive TDD coverage of POM mutation scenarios is a REQUIREMENT of the implementation, not an existing mitigation. With that coverage in place, the risk of undetected bugs is low enough that tier 3 is not justified for this scope.
**Trade-offs:** No reactive fallback if detection has a bug. This risk is managed by: (1) TDD coverage as a mandatory implementation requirement, (2) detection failure defaults to "no exclusions" (build proceeds, may fail with a clear dependency error) rather than silent data corruption.
**Sources:** scripts/build-level.sh:167-183 (existing stale stripping — de facto tier 2), scripts/run-with-progress.sh (healing registry — tier 3 not needed)
**Exploration:** quick
**Status:** revised (R1-12: corrected false TDD mitigation claim — coverage is a requirement, not existing; R1-13: explicitly acknowledged existing tier 2)

## D6: Detection timing — build-time with pre-computed map

**Choice:** Detection runs at build time in each level job, consuming the pre-computed artifact map
**Alternatives:**
- Detection at config time — compute exclusions per level in the config job, embed in matrices output. Single point of detection, simpler per-level jobs. But cannot consider cache state (whether the dependency artifact is already available in the local Maven cache).
- Detection at prepare time — too early; cache state from warm-cache and prior levels is not yet available.
**Rationale:** Build-time detection can check if the dependency artifact exists in the local cache (detect-cross-level-deps.py:148-155). If the artifact is available (from a prior level's build, warm cache restore, or GitHub Packages), the module can compile and should NOT be excluded. This cache-aware optimization is only possible at build time, when the runner's local cache state reflects all restored artifacts. Config-time detection would over-exclude modules whose dependencies are already cached.
**Trade-offs:** Detection runs once per level job (not once total). This is acceptable because the detection script is fast (~100ms) and the cache-aware check provides correctness that config-time detection cannot match. Resume runs use the same detection logic with the same cached map — exclusions are recomputed based on the resume runner's cache state, which may differ from the original run.
**Sources:** scripts/detect-cross-level-deps.py:148-155 (cache-aware check), scripts/build-level.sh:188-200 (invocation point)
**Exploration:** not previously debated — surfaced by reviewer
**Status:** captured

## D7: Heuristic fallback — remove infer_repo_from_artifact()

**Choice:** Remove the heuristic prefix-matching fallback; require pre-computed map for detection
**Alternatives:**
- Keep heuristic as fallback when map is unavailable — provides approximate detection when the pre-computed map is missing (config job failure, single-repo mode, map cache miss)
- Keep heuristic as primary, map as enhancement — backwards-compatible but two code paths need testing and can diverge
**Rationale:** The heuristic infer_repo_from_artifact() is fragile by design — prefix stripping produces incorrect results for repos whose names don't follow the prefix convention (e.g., `casehub-ras-adapter` → `ras` rather than `ras-adapter`). With a reliable pre-computed map (D2), the heuristic is dead code that masks map-generation failures and adds an untested code path. If the pre-computed map is unavailable, detection should be disabled (safe default — build proceeds without exclusions, may fail with a clear dependency error) rather than approximate (silent wrong exclusions).
**Trade-offs:** No detection when map is unavailable. This is acceptable because: (1) single-repo mode has no cross-level deps, (2) map cache misses mean POMs changed and a full re-run is appropriate, (3) a clear build failure is better than silent wrong exclusions.
**Sources:** scripts/detect-cross-level-deps.py:69-82 (infer_repo_from_artifact — to be removed)
**Exploration:** not previously debated — surfaced by reviewer
**Status:** captured
