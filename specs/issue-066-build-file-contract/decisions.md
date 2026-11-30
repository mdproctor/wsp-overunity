# Decisions — build_file contract (#66)

## D1: Scope — full redesign

**Choice:** Full redesign — rename Maven-specific naming, redesign the
contract, and validate casehub-all's consumption path.
**Alternatives:**
- Naming only — renames but keeps existing mechanics, leaves contract
  inconsistencies
- Contract only — cleaner internals but consumer config stays
  Maven-specific
**Rationale:** Naming and contract are entangled. The consumer contract
(overunity.yaml + pipeline.yaml schemas) is the stable surface. Getting
it right now means consumers never need to reconfigure on overunity
updates.
**Trade-offs:** Larger change surface; casehub-all must update its
pipeline.yaml and overunity.yaml in the same pass.
**Sources:** build-level.sh, reactor.yml, compute-matrices.py,
providers/INTERFACE.md
**Exploration:** quick
**Status:** captured

## D2: Warm-cache delegation

**Choice:** Provider drives warm — `provider_warm_cache_repo(repo,
build_file)` returns the full command per repo. Orchestration loops
repos and calls it.
**Alternatives:**
- Orchestration drives, provider formats — keeps per-repo loop in
  reactor.yml with provider formatting each command
- Out of scope — leave warm-cache as-is
**Rationale:** Current warm-cache code passes Maven-specific flags
(`-f`, `--batch-mode -ntp`) directly in reactor.yml. The provider is
the right owner of tool-specific flags.
**Trade-offs:** provider_warm_cache_cmd signature changes (breaking
for existing providers). Pre-release, so acceptable.
**Sources:** reactor.yml:264-275, providers/maven/provider.sh:93-99
**Exploration:** quick
**Status:** captured

## D3: Override layers — rename both

**Choice:** Rename both override locations from `pom` to `build-file`:
overunity.yaml overrides section and pipeline.yaml per-level overrides.
**Alternatives:**
- Consolidate to overunity.yaml — simpler but loses per-level flexibility
- Consolidate to pipeline.yaml — config stays in topology file
**Rationale:** Two layers serve different purposes: overunity.yaml for
global per-repo defaults (repo always has non-standard path), pipeline.yaml
for per-level overrides (test slicing entry points). Both need
provider-agnostic naming.
**Trade-offs:** Two places to look for overrides. Acceptable because
they serve different scopes.
**Sources:** docs/configuration.md, tests/fixtures/sample-pipeline.yaml,
casehub-all pipeline.yaml:88-89
**Exploration:** quick
**Status:** captured

## D4: Migration strategy — hard break

**Choice:** Hard break. No backward compatibility shim. casehub-all
updates its config in the same change.
**Alternatives:**
- Deprecation period — accept both old and new keys, emit warning
**Rationale:** Pre-release with one consumer. No external users to
migrate. A compat shim adds code to maintain for no benefit.
**Trade-offs:** casehub-all must update immediately. Acceptable since
it's the same author.
**Sources:** CLAUDE.md (Stage: pre-release)
**Exploration:** quick
**Status:** captured

## D5: Build file contract — path resolution in orchestration

**Choice:** Approach A — `provider_build_file()` returns the default
filename. Orchestration resolves the full path (applies overrides).
Provider receives the resolved path in `provider_build_cmd(repo,
build_file)` and knows how to pass it to its build tool.
**Alternatives:**
- Build file entirely provider-internal — loses orchestration's ability
  to use build file for cache keys
- Build file as config property — duplicates what provider already knows
**Rationale:** Clean responsibility split: orchestration resolves WHICH
file, provider knows HOW to use it. Cache key hashing
(`hashFiles('**/{build_file}')`) requires the orchestration to know the
filename.
**Trade-offs:** Provider must handle the build_file argument correctly.
If a provider ignores the second arg, overrides silently don't work.
**Sources:** build-level.sh:140-164, reactor.yml:249, reactor.yml:524
**Exploration:** quick
**Depends on:** D1 (full redesign scope)
**Status:** captured

## D6: Rename maven_extra → build-args

**Choice:** Rename `maven_extra` to `build-args` in pipeline.yaml.
**Alternatives:**
- Keep `maven_extra` — explicitly Maven but leaks into consumer contract
**Rationale:** Consumer contract must be provider-agnostic. The values
are inherently provider-specific but the key name should not be.
**Trade-offs:** None — pre-release, one consumer, hard break.
**Depends on:** D1 (full redesign scope), D4 (hard break)
**Sources:** tests/fixtures/sample-pipeline.yaml:48-49,
casehub-all pipeline.yaml
**Exploration:** quick
**Status:** captured

## D7: Consumer contract stability

**Choice:** The consumer contract (overunity.yaml schema + pipeline.yaml
schema) is the stable surface. Overunity internals (scripts, provider
functions, build-level.sh args) can change freely on reinstall.
Consumers must not need to edit config files when overunity updates.
**Alternatives:** None — this is a constraint, not a choice.
**Rationale:** overunity is consumed as a reusable workflow. The consumer
checks out overunity to `.overunity/` and calls it. Upgrading overunity
should be: point to new ref, done.
**Trade-offs:** Future changes to overunity must preserve the consumer
contract or bump a major version.
**Sources:** User requirement (session context)
**Exploration:** quick
**Status:** captured
