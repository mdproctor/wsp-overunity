## D1: Provider scope

**Choice:** Maven-specific implementation
**Alternatives:**
- Provider-agnostic from the start — would require abstract interfaces for a problem only Maven has (intra-repo modules with cross-repo dependencies is a Maven reactor pattern)
**Rationale:** The concept of "modules within a repo that individually depend on other repos" is Maven-specific. npm/Cargo/dotnet monorepos have different dependency resolution models. check-cycles.py is also Maven-specific.
**Trade-offs:** If a future provider needs similar detection, it will need its own implementation
**Sources:** scripts/providers/INTERFACE.md, scripts/check-cycles.py
**Exploration:** quick
**Status:** captured

## D2: Artifact-to-repo mapping strategy

**Choice:** Pre-computed map in config job via POM scanning (Variant B)
**Alternatives:**
- Naming convention prefix matching — zero-config but fragile (repo `work` vs `workers` ambiguity), guessing instead of knowing
- Explicit mapping file — accurate but requires consumers to maintain it manually
- Full checkout scan at each level — expensive and redundant
- Cache-state inspection — unreliable due to stale artifacts from prior runs
**Rationale:** Config job adds shallow submodule init (`--depth=1`), scans each repo's root pom.xml for `<modules>` and `<artifactId>` entries, builds `{artifactId: {repo, level}}` map. Accurate, zero-config, self-maintaining.
**Trade-offs:** Adds ~10-15s to config job for submodule init. Requires submodule-based repo layout (single-repo mode has no cross-level deps anyway).
**Sources:** .github/workflows/reactor.yml:396-430 (config job), scripts/check-cycles.py:96-121 (scan_artifacts), scripts/compute-matrices.py
**Exploration:** deep-analysis
**Status:** captured

## D3: Map distribution mechanism

**Choice:** Config job step output (`needs.config.outputs.artifact-map`)
**Alternatives:**
- Build artifact upload/download — heavier, unnecessary when output fits in step output
- Per-level regeneration — redundant work, requires submodule init at every level
**Rationale:** Follows existing pattern used by `matrices` and `timeouts`. Generated once, consumed by all levels. JSON string in step output.
**Trade-offs:** GitHub Actions step outputs have a size limit (~1MB). For very large repos this could be a concern, but artifact maps are small (one entry per module across all repos).
**Sources:** .github/workflows/reactor.yml:402-406 (existing output pattern)
**Exploration:** quick
**Status:** captured

## D4: Resume robustness

**Choice:** Config job always re-runs (even on resume), regenerating the map from current POMs
**Alternatives:**
- Cache the map between runs — risks stale data when POMs change between runs
- Generate at each level — requires submodule init at every level, redundant
**Rationale:** Config job already has `if: always()` condition. The map is derived from source POMs, not build output or cache state. Fresh every run regardless of resume state.
**Trade-offs:** None — this is inherent in the design, not a separate mechanism
**Sources:** .github/workflows/reactor.yml:400 (`if: always()`)
**Exploration:** quick
**Depends on:** D2 (pre-computed map in config job)
**Status:** captured

## D5: Scope — tier 1 only (proactive detection)

**Choice:** Scope to proactive auto-detection only. No self-healing fallback, no dashboard stale-exclusion reporting.
**Alternatives:**
- All three tiers (proactive + stale detection + self-healing) — larger scope, stale detection partially exists already, self-healing is a fallback for a system that should be correct proactively
- Proactive + self-healing — adds safety net but increases scope
**Rationale:** Proactive detection eliminates the root cause. Stale module stripping already exists in build-level.sh:167-183. Self-healing (tier 3) is a fallback for cases the proactive scan misses — TDD coverage reduces that risk.
**Trade-offs:** No reactive fallback if detection has a bug. Mitigated by TDD coverage of POM mutation scenarios.
**Sources:** scripts/build-level.sh:167-183 (existing stale stripping), scripts/run-with-progress.sh (healing registry)
**Exploration:** quick
**Status:** captured
