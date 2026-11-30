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
**Internal cascade (enumerated):**
- `compute-matrices.py`: `level.get('pom')` → `level.get('build-file')`,
  matrix key `pom_overrides` → `build_file_overrides`
- `reactor.yml`: `matrix.maven_extra` → `matrix.extra_args`,
  `matrix.pom_overrides` → `matrix.build_file_overrides`
- `build-level.sh`: `--pom-overrides` → `--build-file-overrides`,
  `POM_OVERRIDES` → `BUILD_FILE_OVERRIDES`,
  `MVN_COMMON`/`MAVEN_ARGS` → `BUILD_FLAGS`/`BUILD_ARGS`
- Provider interface: `provider_warm_cache_cmd` signature change (D2)
**Sources:** build-level.sh, reactor.yml, compute-matrices.py,
providers/INTERFACE.md
**Exploration:** quick
**Status:** revised (R1-05, R1-06 — added internal cascade enumeration)

## D2: Warm-cache — two-phase provider interface

**Choice:** Two-phase warm-cache interface:
```
provider_warm_cache_init()           → one-time global setup
provider_warm_cache_repo(repo, bf)   → per-repo warm command
```
Orchestration calls `init` once, then loops repos calling `repo`.
**Alternatives:**
- Single `provider_warm_cache_repo(repo, bf)` — loses global one-time
  steps (surefire version detection). Provider must redundantly execute
  or maintain internal state.
- Orchestration drives, provider formats — keeps Maven flags in
  reactor.yml
- Out of scope — leaves warm-cache broken for non-Maven providers
**Rationale:** Current warm-cache is broken in three ways:
1. Maven-specific flags (`-f`, `--batch-mode -ntp`) hard-coded in
   reactor.yml — fails silently for npm/gradle/rust
2. Multi-line `provider_warm_cache_cmd` output truncated to first line
   by GitHub Actions `echo "key=value"` format — Maven's surefire
   resolution commands are silently dropped
3. Global one-time steps (surefire version detection) don't fit a
   per-repo-only model
Two-phase separates global setup from per-repo work. Both are single-line
commands, avoiding the multi-line truncation problem.
**Trade-offs:** Provider interface gains a new function. All existing
providers must implement both (can be no-ops). Pre-release, acceptable.
**Sources:** reactor.yml:240-275, providers/maven/provider.sh:93-99
**Exploration:** quick → revised after decision review (R1-02)
**Status:** revised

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
**Internal cascade:** `compute-matrices.py` reads `level.get('pom')` →
`level.get('build-file')`, writes `pom_overrides` → `build_file_overrides`
to matrix. `reactor.yml` reads `matrix.pom_overrides` →
`matrix.build_file_overrides`. `build-level.sh` parses `--pom-overrides` →
`--build-file-overrides`.
**Sources:** docs/configuration.md, tests/fixtures/sample-pipeline.yaml,
casehub-all pipeline.yaml:88-89, compute-matrices.py:155-193
**Exploration:** quick
**Status:** revised (R1-06 — added internal cascade)

## D4: Migration strategy — hard break

**Choice:** Hard break. No backward compatibility shim. casehub-all
updates its config in the same change. Provider interface is also
breaking — custom provider authors (if any) must update.
**Alternatives:**
- Deprecation period — accept both old and new keys, emit warning
**Rationale:** Pre-release with one consumer. No external users to
migrate. A compat shim adds code to maintain for no benefit. Provider
interface is documented but no known custom providers exist outside
the repo.
**Trade-offs:** casehub-all must update immediately. Acceptable since
it's the same author.
**Sources:** CLAUDE.md (Stage: pre-release), providers/INTERFACE.md
**Exploration:** quick
**Status:** revised (R1-09 — noted provider interface as also breaking)

## D5: Build file contract — enforce provider compliance

**Choice:** Formalize the contract: `provider_build_cmd(repo, build_file)`
and `provider_test_cmd(repo, build_file)` MUST use the `build_file`
argument. Providers that ignore it break the override mechanism.
Add a validation step to the test suite: for each provider, verify
the returned command string references the build_file path.
**Alternatives:**
- Document as optional — provider overrides only work for providers
  that honour the argument. Defeats the purpose of provider-agnostic
  overrides.
- Make build_file entirely provider-internal — loses cache key hashing
**Rationale:** Currently 4 of 6 providers silently ignore the
build_file arg (npm, gradle, rust, dotnet-partially). Build-file
overrides from pipeline.yaml or overunity.yaml do nothing for these
providers. If the contract exists, it must be enforced — otherwise
consumers get silent failures.
**Implementation:** Fix npm (`npm run build --prefix` needs the
package.json dir), gradle (`gradle -b $build_file`), rust
(`cargo --manifest-path $build_file`). The build_file argument is
already the full path (`$repo/$BUILD_FILE` or override), so providers
just need to use it.
**Edge case — dotnet wildcard:** dotnet's `provider_build_file()`
returns `*.csproj` (a glob). This works for cache keys
(`hashFiles('**/*.csproj')`) but not as a literal path. dotnet provider
should return the actual filename pattern and handle resolution
internally, or switch to a convention like scanning for the .csproj
file at build time.
**Trade-offs:** All providers must be updated to use the build_file
arg. More implementation work but correct contract enforcement.
**Sources:** build-level.sh:140-164, providers/npm/provider.sh:4-6,
providers/gradle/provider.sh:4-5, providers/rust/provider.sh:3-4,
providers/dotnet/provider.sh
**Exploration:** quick → revised after decision review (R1-03, R1-10)
**Depends on:** D1 (full redesign scope)
**Status:** revised

## D6: Rename maven_extra → extra-args

**Choice:** Rename `maven_extra` to `extra-args` in pipeline.yaml.
**Alternatives:**
- `build-args` — collides with the existing workflow dispatch input
  `build_args` (global escape hatch). Different scopes, same name =
  confusion.
- Keep `maven_extra` — explicitly Maven but leaks into consumer contract
**Rationale:** `extra-args` avoids the naming collision with the dispatch
input `build_args` and aligns with the existing internal name
`--build-extra` in build-level.sh. The dispatch input remains
`build_args` (global, all repos, all levels). Pipeline `extra-args`
is per-repo, per-level.
**Internal cascade:** Matrix key `maven_extra` → `extra_args` in
compute-matrices.py and reactor.yml `matrix.maven_extra` →
`matrix.extra_args`.
**Trade-offs:** None — pre-release, one consumer, hard break.
**Depends on:** D1 (full redesign scope), D4 (hard break)
**Sources:** tests/fixtures/sample-pipeline.yaml:48-49,
casehub-all pipeline.yaml, docs/configuration.md:248 (dispatch inputs),
compute-matrices.py:167,184
**Exploration:** quick → revised after decision review (R1-04)
**Status:** revised

## D7: Consumer contract stability

**Choice:** The consumer contract (overunity.yaml schema + pipeline.yaml
schema) is the stable surface. Overunity internals (scripts, provider
functions, build-level.sh args) can change freely on reinstall.
Consumers must not need to edit config files when overunity updates.
**Consumer contract surface (defined):**
- `overunity.yaml` — all keys documented in docs/configuration.md
- `pipeline.yaml` — level structure, `build-file:`, `extra-args:`,
  `stacks`, `test_slices`, `names`, `timeout`
- Workflow dispatch inputs — `build_mode`, `build_args`, `resume_from`,
  `submodule_update`, `submodule_list`, `if_running`, `source_run_id`
- Reusable workflow path — `.github/workflows/reactor.yml`
**Not consumer contract (can change freely):**
- Internal script args (`--build-file-overrides`, etc.)
- Provider function signatures
- Matrix key names
- Internal env vars (`BUILD_FLAGS`, etc.)
- Artifact naming patterns (internal to reactor.yml)
**Alternatives:** None — this is a constraint, not a choice.
**Rationale:** overunity is consumed as a reusable workflow. The consumer
checks out overunity to `.overunity/` and calls it. Upgrading overunity
should be: point to new ref, done.
**Trade-offs:** Future changes to overunity must preserve the consumer
contract. Versioning strategy (tags, branches) is out of scope for this
issue but needed before release.
**Sources:** User requirement (session context), docs/configuration.md
**Exploration:** quick → revised after decision review (R1-07)
**Status:** revised
