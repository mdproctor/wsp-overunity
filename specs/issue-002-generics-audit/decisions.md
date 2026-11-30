## D1: Scope — full provider abstraction, not just leakage fixes

**Choice:** Abstract generate-slices.py into provider SPI functions, plus fix all remaining .m2/repository fallbacks and casehub cosmetics
**Alternatives:**
- Leakage fixes only — lower risk and effort, but leaves slicing as a Maven-only feature
- Leakage + document limitation — middle ground, but doesn't solve the abstraction gap
**Rationale:** Overunity's value proposition is provider-agnostic orchestration. Leaving the most complex script (slicing) Maven-locked undermines that. Prior work (#66, #5) already proved the SPI pattern works.
**Trade-offs:** More work than a cosmetic pass. Slicing for non-Maven providers is untested until a real consumer exists.
**Sources:** Issue #2, generate-slices.py, INTERFACE.md, prior #66 and #5 work
**Exploration:** quick
**Status:** captured

## D2: SPI boundary for slicing — three new provider functions

**Choice:** Add `provider_discover_modules()`, `provider_module_deps()`, `provider_generate_slice_file()` to the provider SPI
**Alternatives:**
- Monolithic provider_generate_slices() — simpler SPI surface but duplicates bin-packing across providers
- Shell+Python split — shell provider functions called from Python adds cross-language complexity
**Rationale:** Keeps orchestration logic (graph building, bin-packing, timing) in generate-slices.py where it belongs. Providers only handle format-specific parsing and generation. Consistent with existing SPI patterns (build, heal, publish all separate format knowledge from orchestration).
**Trade-offs:** Three functions to implement per provider vs one. But each is small and independently testable.
**Sources:** generate-slices.py (current implementation), INTERFACE.md
**Exploration:** quick
**Status:** captured

## D3: verify-artifacts.sh — provider_verify_artifacts() function

**Choice:** Add `provider_verify_artifacts(repo, cache_path, group_id)` to the SPI
**Alternatives:**
- Keep the existing if-maven-or-gradle guard — works but puts Maven logic in orchestration
**Rationale:** verify-artifacts.sh currently embeds Maven-specific pom.xml parsing and JAR magic-number checks. Extracting to a provider function is consistent with the generate-slices abstraction and the overall SPI model.
**Trade-offs:** More SPI surface. Non-Maven providers return no-op (their build tools handle verification).
**Sources:** verify-artifacts.sh lines 46-79
**Exploration:** quick
**Status:** captured

## D4: Cache-path fallbacks — error if OVERUNITY_CACHE_PATH unset

**Choice:** Remove all `~/.m2/repository` fallbacks. Error if `OVERUNITY_CACHE_PATH` is not set.
**Alternatives:**
- Keep provider-aware defaults — read-config.py already maps provider→cache-path, so keep a fallback chain
**Rationale:** `OVERUNITY_CACHE_PATH` is always set by read-config.py in the workflow. If it's missing, something is misconfigured — fail fast with a clear message rather than silently defaulting to Maven.
**Trade-offs:** Scripts can't be run standalone without setting the env var. But they already depend on other OVERUNITY_* vars, so this is consistent.
**Sources:** validate-cache.sh:18, publish-packages.sh:23, verify-artifacts.sh:34
**Exploration:** quick
**Status:** captured

## D5: Implementation ordering — bottom-up

**Choice:** SPI functions → Maven implementation → orchestration refactor → fallback fixes → cosmetics
**Alternatives:**
- Top-down (fix scripts, extract functions as needed) — riskier, harder to review
- Parallel streams — faster but more complex to review
**Rationale:** Matches the dependency order (SPI must exist before orchestration can use it). Each step is independently testable. Same pattern as #66 and #5.
**Trade-offs:** Sequential means no parallelism. But the dependency chain is real — SPI must come first.
**Sources:** #66 build_file contract (prior art), #5 provider_heal (prior art)
**Exploration:** quick
**Status:** captured
