# Test Strategy

**Spec:** 2026-12-29-base-modules-bom-docs-design.md
**Date:** 2026-12-29

---

## Applicable Dimensions

| Dimension | Applies | Rationale |
|-----------|---------|-----------|
| Unit | Yes | `getRootModulePaths` and `isBomModule` are pure functions with well-defined contracts — both have observable behavior driven by non-trivial XML parsing logic |
| Behavioral | Yes | `detectBomModules` and `provider_check_base_cached` are behavioral — the caller cares only about the returned map / exit code, not how they achieve it |
| Happy path | Yes | Each component has a clear canonical case: a BOM-heavy project returns candidates; a correctly cached path passes the check |
| Robustness | Yes | All three code components accept external input (POM content from GitHub API, filesystem paths, shell arguments) — malformed XML and missing directories must not crash |
| Correctness | Yes | `isBomModule` and `provider_check_base_cached` both implement heuristics with known failure modes (aggregator POMs, mixed JAR+POM directories) — correctness under non-canonical inputs is the core risk |
| Thread safety | No | No shared mutable state across concurrent callers in the wizard; the Python `provider_check_base_cached` check is stateless |
| Macro / use-case | Yes | The fix only matters end-to-end: wizard populates `base-modules`, warm-cache runs, provider check validates — the per-unit tests cannot verify this chain |
| API shape | Yes | `getRootModulePaths` and `isBomModule` are exported from `auto-suggest.ts`; `detectBomModules` is a new public method on `OrgScanner` — both surfaces need contract tests |
| E2E | Partial | Full E2E (actual GitHub API, actual Maven build) is impractical in CI; cover with mock-driven integration tests at the boundary (org-scanner with mock `GitHubClient`) |
| Property-based | No | Input space is small and structurally constrained — exhaustive enumeration of the 4 boolean cross-products in `isBomModule` is cleaner than a generator |
| State transition | No | No lifecycle or state machine — the components are stateless query functions |
| Boundary / edge | Yes | Module cap (50), empty repos list, missing XML elements, empty artifact directory, deeply nested paths |
| Error path | Yes | `provider_check_base_cached` emits distinct GitHub annotations for each failure mode — these must be exact |
| Contract / interface | Yes | `detectBomModules` calls `isBomModule` and `getRootModulePaths` — the integration contract across these three must be tested end-to-end with a mock client |
| Combinatorial | Yes | `isBomModule` has a 2×2 cross-product (`packaging` × `dependencyManagement`); `provider_check_base_cached` has a 2×3 cross-product (directory existence × content type) |
| Idempotency | No | The check functions are pure reads — idempotency is not meaningful |

---

## Coverage Matrix

### `getRootModulePaths(pomContent: string): string[]`

This is the first gate in BOM detection: if it misses modules or returns junk, all downstream detection silently skips candidates.

| Input Dimension | Boundary Values | Key Combinations |
|----------------|-----------------|------------------|
| `<modules>` element presence | Present, absent | — |
| Number of `<module>` entries | 0, 1, many (>50) | Absent × 0 (structural synonyms — both return `[]`) |
| `<module>` content | Valid path, whitespace-padded, empty string | Whitespace + filter: `"  bom/core  "` → `"bom/core"` |
| XML well-formedness | Valid XML, malformed XML, empty string | Malformed × any entry count → `[]` |
| Nesting depth | Direct children of `<modules>`, nested `<module>` inside sub-elements | Spec only requires direct children — nested entries are out of scope and must not appear in output |

**Test cases:**
1. Root POM with two `<module>` entries returns both paths as an array — Unit, happy path
2. Root POM with no `<modules>` element returns an empty array — Unit, boundary
3. Root POM with an empty `<modules>` element returns an empty array — Unit, boundary
4. `<module>` entry with surrounding whitespace is trimmed to the bare path — Unit, correctness
5. Empty `<module></module>` entry is filtered out and not returned — Unit, robustness
6. Malformed XML string returns an empty array without throwing — Unit, robustness
7. Empty string returns an empty array without throwing — Unit, boundary, robustness

---

### `isBomModule(pomContent: string): boolean`

The critical correctness gate. A false negative means a BOM is not detected and the race is not fixed. A false positive adds an unnecessary module to `base-modules` (benign but noisy). The spec calls out all four cases explicitly — each one must have a test.

| Input Dimension | Boundary Values | Key Combinations |
|----------------|-----------------|------------------|
| `<packaging>` value | `pom`, `jar`, absent | `pom` × with `<dependencyManagement>` → true |
| `<dependencyManagement>` presence | Present, absent | `pom` × without `<dependencyManagement>` → false (aggregator) |
| Cross-product | 4 cases: (pom+dm), (pom only), (jar+dm), (jar only) | All four must be asserted with literal expectations |
| XML well-formedness | Valid XML, malformed, empty string | Each malformed case → false |

**Test cases:**
1. POM with `<packaging>pom</packaging>` and `<dependencyManagement>` returns `true` — Unit, happy path (the BOM module case)
2. POM with `<packaging>pom</packaging>` and no `<dependencyManagement>` returns `false` — Unit, correctness (aggregator POMs must not appear in `base-modules`)
3. POM with `<packaging>jar</packaging>` and `<dependencyManagement>` returns `false` — Unit, correctness (import-scope trick; spec explicitly calls this out)
4. POM with `<packaging>jar</packaging>` and no `<dependencyManagement>` returns `false` — Unit, correctness
5. POM with no `<packaging>` element and `<dependencyManagement>` present returns `false` — Unit, boundary (default packaging in Maven is jar; absence should not be treated as pom)
6. Malformed XML returns `false` without throwing — Unit, robustness
7. Empty string returns `false` without throwing — Unit, boundary, robustness

---

### `detectBomModules(repos: ScannedRepo[]): Promise<Map<string, string[]>>`

The integration contract across `getRootModulePaths`, `isBomModule`, and the GitHub API client. Most risk here is in what gets filtered in or out before fetching starts.

| Input Dimension | Boundary Values | Key Combinations |
|----------------|-----------------|------------------|
| `repos` list | Empty, all selected maven, mixed providers | Mixed × selected = only maven repos scanned |
| `selected` flag | true, false | Non-selected maven repos must not trigger API calls |
| `provider` value | `maven`, `npm`, `gradle`, other | Only `maven` triggers scanning |
| Root POM availability | Exists, 404 / null | Missing root POM → repo skipped, no crash |
| Root `<modules>` count | 0, 1, 50, 51 | 51 → only first 50 module POMs fetched |
| Module POM availability | Exists, 404 / null | Missing module POM → module skipped |
| BOM candidates found | 0, 1, multiple | 0 → repo not in result map; multiple → all returned |
| Multiple repos | Each with own BOM candidates | Map keyed by repo name, values correct per-repo |

**Test cases:**
1. Single selected Maven repo with two BOM modules returns a map entry with both paths — Behavioral, happy path (tutorial test; use mock `GitHubClient`)
2. Empty repos list returns an empty map without calling the GitHub client — Behavioral, boundary
3. Non-selected Maven repos are excluded and trigger no GitHub API calls — Behavioral, correctness
4. npm repo in the list is excluded and triggers no GitHub API calls — Behavioral, correctness
5. Repo whose root `pom.xml` fetch returns null is skipped without error — Robustness
6. Module POM that returns null is skipped without contaminating other modules' results — Robustness
7. Root POM with 51 `<module>` entries causes only 50 module-level fetches — Boundary, correctness (cap enforcement; assert call count on mock)
8. Root POM with 0 `<module>` entries produces no map entry for that repo — Boundary
9. Module whose POM has `<packaging>pom</packaging>` only (no `<dependencyManagement>`) is not returned — Correctness (aggregator exclusion via `isBomModule`)
10. Two repos each with one BOM module produce a two-entry map with the correct per-repo paths — Behavioral, combinatorial

---

### `setup-wizard.ts` — BOM hint integration

Pure view/state behavior. The risk is that pre-population overwrites user edits or the hint fires incorrectly.

| Input Dimension | Boundary Values | Key Combinations |
|----------------|-----------------|------------------|
| `bomDetectedCount` | 0, 1, positive | 0 → no hint; >0 → hint visible |
| Existing `base-modules` value | Empty `[]`, already populated | Pre-population replaces empty default; interaction with pre-existing user entries is not specified — treat as replacement per spec |
| `detectBomModules` result | Empty map, non-empty map | Empty → `bomDetectedCount` stays 0; non-empty → count updated |
| `this.client` availability | Present, null | Null client → detection skipped, no crash |

**Test cases:**
1. After `applyScannedRepos` with two BOM candidates, `topology.buildConfig['base-modules']` contains both paths — Behavioral
2. After `applyScannedRepos` with two BOM candidates, `bomDetectedCount` equals 2 — Behavioral
3. After `applyScannedRepos` with no BOM candidates, `bomDetectedCount` is 0 and no hint element is rendered — Behavioral, boundary
4. When `this.client` is null, `applyScannedRepos` completes without throwing and `base-modules` remains at its default — Robustness

---

### `provider_check_base_cached` (shell + embedded Python)

The function gate that protects level jobs from running against an empty or partial cache. False positives (passes when BOMs aren't cached) are the highest-risk failure mode: the BOM race reoccurs silently.

| Input Dimension | Boundary Values | Key Combinations |
|----------------|-----------------|------------------|
| `artifact_path` existence | Exists, does not exist | Missing → exit 1 with `::error::Base module artifacts missing:` annotation |
| Directory content type | Pom-only files, jar+pom files, jar-only files, empty | Pom-only → exit 0; any other → exit 1 |
| Nesting depth of pom-only dir | At root of `artifact_path`, in subdirectory, deeply nested | `os.walk` traverses — a pom-only dir at any depth counts |
| Multiple subdirectories | Mixed: one pom-only, one jar+pom | First pom-only found exits 0 regardless of siblings |
| `artifact_group` argument | Empty string, non-empty string | Empty → `artifact_path = cache_path`; non-empty → `cache_path/<artifact_group>` |
| Output annotations | `::notice::`, `::error::` messages | Exact prefixes matter for GitHub Actions log grouping |

**Test cases:**
1. Cache directory containing a subdirectory with `.pom` and no `.jar` files exits 0 — Behavioral, happy path
2. Cache directory containing only subdirectories with `.pom` and `.jar` files exits 1 — Correctness (JAR module POMs must not pass as BOM evidence)
3. Missing `artifact_path` directory exits 1 and writes `::error::Base module artifacts missing:` to stdout — Error path
4. Empty `artifact_path` directory (exists but contains no files) exits 1 and writes `::error::No BOM/parent POM artifacts found in cache:` to stdout — Boundary, error path
5. Cache directory with a pom-only artifact in a subdirectory writes `::notice::BOM/parent POM artifacts verified in cache:` to stdout — Error path annotation shape
6. Cache path with one pom-only subdirectory and one jar+pom subdirectory exits 0 (pom-only found first) — Combinatorial
7. Empty `artifact_group` causes `artifact_path` to equal `cache_path` exactly — Boundary, correctness
8. Non-empty `artifact_group` causes `artifact_path` to equal `cache_path/<artifact_group>` — Behavioral
9. Deeply nested directory structure with pom-only files at leaf level exits 0 — Boundary (os.walk traversal depth)
10. Directory with only `.jar` files and no `.pom` files exits 1 — Correctness

---

## E2E / Macro Scenarios

### Scenario: Maven project with BOMs runs the wizard and gets base-modules pre-filled

**Journey:**
1. User selects two Maven repos in the wizard
2. `applyScannedRepos` calls `detectBomModules` with both repos
3. `detectBomModules` fetches each root `pom.xml`, finds 3 direct `<module>` entries per repo
4. Per-module POM fetches find 1 BOM per repo (total 2)
5. Wizard updates `topology.buildConfig['base-modules']` with both paths and sets `bomDetectedCount = 2`
6. Build Config sub-step renders the yellow hint noting 2 detected modules
7. User reviews and continues; generated YAML includes `base-modules:` with 2 entries
8. CI runs; warm-cache installs the BOM modules; `provider_check_base_cached` finds pom-only artifacts; passes

**Happy path assertion:** Generated `overunity.yaml` contains `base-modules:` with both detected paths. No `::error::` annotation from `provider_check_base_cached` during the CI run.

**Failure variants:**
- GitHub API unavailable during wizard — `detectBomModules` returns empty map, wizard completes with empty `base-modules`; user sees no hint and must add paths manually
- BOM module is a nested sub-module (not a direct child of root POM) — not detected; user must add manually; this is a documented limitation
- Module count exceeds 50 — cap applied, only first 50 scanned; BOM in position 51+ not detected; this is a documented limitation
- `base-modules` populated but warm-cache fails to install one — `provider_check_base_cached` exits 1; level job fails fast with actionable error rather than silently hitting the BOM race

---

### Scenario: Non-Maven project runs the wizard

**Journey:**
1. User selects two npm repos
2. `applyScannedRepos` calls `detectBomModules`
3. `detectBomModules` filters all repos as non-maven; makes no GitHub API calls
4. Result map is empty; `bomDetectedCount` remains 0
5. Build Config sub-step renders without the yellow BOM hint

**Happy path assertion:** No GitHub API calls made for npm repos. `base-modules` remains at its default `[]`. No hint rendered.

**Failure variants:**
- One maven repo mixed in with npm repos — only the maven repo is scanned; npm repos untouched

---

### Scenario: provider_check_base_cached called with correct pom-only cache

**Journey:**
1. warm-cache job installs `com.example:platform-bom:1.0` and `com.example:build-parent:1.0` to `~/.m2`
2. Each installs a `.pom` only (no JAR, as BOMs don't produce JARs)
3. Level job calls `provider_check_base_cached ~/.m2 com/example`
4. Python walks `~/.m2/com/example/`, finds `platform-bom/1.0/` with `.pom` and no `.jar`
5. Exits 0 and emits `::notice::BOM/parent POM artifacts verified in cache: platform-bom/1.0`

**Happy path assertion:** Exit code 0. `::notice::` annotation present. Build proceeds.

**Failure variants:**
- warm-cache ran but only installed regular JAR modules — walk finds no pom-only directories; exits 1 with `::error::No BOM/parent POM artifacts found in cache:`; build halted
- Artifact group path wrong (typo in `artifact_group`) — `artifact_path` doesn't exist; exits 1 with `::error::Base module artifacts missing:`
- warm-cache skipped entirely — same as "wrong path" case, `artifact_path` does not exist

---

## API Shape Tests

| Interface | Method / Endpoint | Contract to verify |
|-----------|------------------|-------------------|
| `auto-suggest.ts` | `getRootModulePaths(pomContent)` | Exported; accepts `string`; returns `string[]`; never throws |
| `auto-suggest.ts` | `isBomModule(pomContent)` | Exported; accepts `string`; returns `boolean`; never throws |
| `org-scanner.ts` | `OrgScanner.detectBomModules(repos)` | Returns `Promise<Map<string, string[]>>`; keys are repo names (`repo.name`, not `repo.fullName`); values are module-relative paths as found in `<module>` elements |
| `provider.sh` | `provider_check_base_cached(cache_path, artifact_group)` | Exit 0 on verified pom-only artifact; exit 1 on any failure; `::error::` annotation on each failure mode; `::notice::` on success |

---

## Test Organization

**File structure:**
- `wizard/src/topology/auto-suggest.test.ts` → maps to `auto-suggest.ts` — covers `getRootModulePaths` and `isBomModule` unit tests; add to existing `describe('auto-suggest')` block as a new nested `describe('BOM detection helpers')`
- `wizard/src/github/org-scanner.test.ts` → maps to `org-scanner.ts` — covers `detectBomModules` with mock `GitHubClient`; this is a new test file (none exists for org-scanner yet)
- `tests/test-ci-scripts.py` → maps to `provider.sh` — add a new test block `# ── provider_check_base_cached tests ─` with a `run_provider_check` helper that creates temp directories and invokes the function via `bash -c`

**Naming convention:**
TypeScript: Vitest `it('sentence describing behavior', ...)` inside `describe` blocks. Names are plain-English sentences, no prefix. Example: `'returns empty array when POM has no modules element'`

Python: `@test('provider_check_base_cached: sentence describing behavior')` following the existing pattern in `test-ci-scripts.py`. Example: `@test('provider_check_base_cached: pom-only artifact directory exits 0')`

**Test data theme:**
"acme-platform" — a fictional Maven monorepo with realistic-looking module names: `acme-bom` (BOM), `acme-build-parent` (parent POM aggregator), `acme-core` (JAR module), `acme-api` (JAR module). This keeps the domain concrete, distinguishes the BOM/parent/JAR categories visually, and uses artifact group `com.acme` for cache path tests. Avoids naming real project paths (casehub, kie) in test fixtures.

---

## Risk-Weighted Priorities

| Area | Risk | Investment | Rationale |
|------|------|------------|-----------|
| `isBomModule` — aggregator false positive | High | High | If aggregator POMs (`pom` packaging, no `<dependencyManagement>`) are treated as BOMs, `base-modules` grows unnecessarily — harmless in isolation but erodes user trust in the wizard. If the check is inverted, all pom-packaged modules appear as candidates. The 2×2 cross-product must have all four cases asserted. |
| `provider_check_base_cached` — JAR+POM false positive | High | High | If a directory containing both `.pom` and `.jar` passes, the check is no better than the old one — dependency:go-offline installs JAR module POMs alongside JARs, which would satisfy the old check and must still fail the new one. This is the entire point of the tightening. |
| `detectBomModules` — cap enforcement | Medium | Medium | Without a cap test, a repo with 200 root modules triggers 200 GitHub API calls during wizard setup — not a crash, but a usability failure. Assert call count on the mock client when module count exceeds 50. |
| `getRootModulePaths` — malformed XML | Medium | Low | DOMParser error handling returns null in the wrapper; the functions return `[]` on null. Without a test, a future refactor that propagates the exception instead crashes the wizard during org scanning — a silent behavior change. |
| `provider_check_base_cached` — missing directory annotation format | Medium | Medium | The `::error::` and `::notice::` prefix format is what GitHub Actions uses to surface log annotations. A typo (e.g. `:: error::`, `::notice ::`) produces unformatted output with no surfacing. Test exact prefix, not just exit code. |
| Wizard hint display | Low | Low | The hint is a purely presentational side effect of `bomDetectedCount`; if it fires incorrectly, the user sees extra text but the fix still works. Test as a sanity check, not a primary investment. |
| Documentation cross-references | Low | None | Link targets (`reference/configuration.md#base-modules`, etc.) could be verified by a CI doc-link checker, but the pages themselves earn no test — they are human-readable prose, not executable behavior. |

---

## Constraints Applied

- Documentation sections earn no test assertions against their text — only the behavior they describe (BOM detection working, cache check working) is tested
- All expected values in the matrix above are derived by hand, not by calling the production functions
- The `BOM_MODULE_CAP` constant must be tested via observable behavior (call count on mock), not by asserting the constant's value equals 50
- Mock `GitHubClient` in `detectBomModules` tests must implement the complete `getFileContent` signature, returning `string | null` — not a partial stub
- `provider_check_base_cached` tests must invoke the real bash function (via `bash -c "source provider.sh && provider_check_base_cached ..."`) against real temp directories, not mock the Python subprocess
