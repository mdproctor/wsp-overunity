# base-modules BOM Documentation and Tooling — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Spec:** `/Users/mdproctor/claude/overunity/docs/specs/issue-157-base-modules-bom-docs/2026-12-29-base-modules-bom-docs-design.md`
**Focal issue:** #157 — base-modules should run sequentially in warm-cache to seed BOM/parent POMs before parallel builds

**Goal:** Document the Maven BOM initialization race, add structural BOM module detection to the setup wizard, and tighten `provider_check_base_cached` to verify BOM/parent POM artifacts rather than any POM.

**Architecture:** Three independent changes — documentation edits (3 files), new TypeScript `pom-utils.ts` module + wizard integration (new file, two method additions), and a shell provider function update with Python embedded check. No shared state across the three areas; can be batched without risk.

**Tech Stack:** Markdown (docs), TypeScript/vitest (wizard), Bash/Python (shell provider)

## Global Constraints

- `getElementsByTagName` for all XML traversal in TypeScript — `querySelectorAll`/`querySelector` silently fail on namespaced Maven POMs
- `DOMParser.parseFromString('text/xml')` does NOT throw on parse errors — check `doc.getElementsByTagName('parsererror').length > 0` instead
- BOM detection cap: 50 modules per repo (GitHub API rate limit guard)
- Repo-prefixed paths in `base-modules`: `${repo.name}/${modPath}` — multi-repo paths are relative to the orchestration repo checkout root where each consumer repo is a submodule
- Per-repo error boundaries in `detectBomModules` — rate limit on one repo must not abort detection for others
- Merge (not overwrite) existing `base-modules` entries when pre-populating
- Empty `artifact_group` guard in `provider_check_base_cached` — empty string would walk all of `~/.m2`
- `python3` passed `artifact_path` as argv argument, not shell-interpolated string

---

## File Map

| File | Action | What it does |
|------|--------|-------------|
| `wizard/src/topology/pom-utils.ts` | Create | `parsePom`, `getRootModulePaths`, `isBomOrParentModule` |
| `wizard/src/topology/pom-utils.test.ts` | Create | 10 unit tests for pom-utils functions |
| `wizard/src/github/org-scanner.ts` | Modify | Add `detectBomModules` method |
| `wizard/src/github/org-scanner.test.ts` | Modify | Add `detectBomModules` test suite |
| `wizard/src/wizard/setup-wizard.ts` | Modify | Add `bomCandidates` state, update `scanRepos`, update `applyScannedRepos`, add UI hint |
| `scripts/providers/maven/provider.sh` | Modify | Replace `provider_check_base_cached` body |
| `tests/test-ci-scripts.py` | Modify | Add `provider_check_base_cached` test block |
| `docs/reference/configuration.md` | Modify | Expand `base-modules` comment + add prose section |
| `docs/getting-started.md` | Modify | Add Maven BOM callout |
| `docs/reference/pipeline-format.md` | Modify | Add cross-reference at SNAPSHOT BOM note |

---

## Batch 1: Foundation — POM utilities + documentation

### Task 1: POM parsing utilities (`pom-utils.ts`)

**Files:**
- Create: `wizard/src/topology/pom-utils.ts`
- Create: `wizard/src/topology/pom-utils.test.ts`

**Interfaces:**
- Produces: `parsePom(content: string): Document | null`, `getRootModulePaths(pomContent: string): string[]`, `isBomOrParentModule(pomContent: string): boolean` — all exported from `pom-utils.ts`
- Consumes: Browser `DOMParser` (available in wizard's browser context)
- Discovery: Not applicable — pure utility exports, no runtime registration

**Test cases** (from test-strategy.md coverage matrix):
1. Root POM with two `<module>` entries returns both paths — Unit, happy path
2. Root POM with no `<modules>` element returns `[]` — Unit, boundary
3. Root POM with empty `<modules>` element returns `[]` — Unit, boundary
4. `<module>` entry with surrounding whitespace is trimmed — Unit, correctness
5. Empty `<module></module>` entry is filtered out — Unit, robustness
6. Malformed XML returns `[]` without throwing — Unit, robustness (parsererror check)
7. `<packaging>pom</packaging>` + `<dependencyManagement>` → true (BOM module)
8. `<packaging>pom</packaging>` + `<modules>` section + no `<dependencyManagement>` → false (aggregator)
9. `<packaging>pom</packaging>` + no `<modules>` + no `<dependencyManagement>` → true (parent POM leaf)
10. `<packaging>jar</packaging>` + `<dependencyManagement>` → false
11. No `<packaging>` element + `<dependencyManagement>` → false (default packaging is jar, not pom)
12. Malformed XML → false without throwing

- [ ] **Step 1: Write failing tests**

Create `wizard/src/topology/pom-utils.test.ts`:

```typescript
import { describe, it, expect } from 'vitest';
import { getRootModulePaths, isBomOrParentModule } from './pom-utils.js';

const NS = 'xmlns="http://maven.apache.org/POM/4.0.0"';

describe('getRootModulePaths', () => {
  it('returns both module paths from a POM with two modules', () => {
    const pom = `<project ${NS}><modules><module>bom/core-bom</module><module>platform-parent</module></modules></project>`;
    expect(getRootModulePaths(pom)).toEqual(['bom/core-bom', 'platform-parent']);
  });

  it('returns empty array when no modules element present', () => {
    const pom = `<project ${NS}><artifactId>engine</artifactId></project>`;
    expect(getRootModulePaths(pom)).toEqual([]);
  });

  it('returns empty array for empty modules element', () => {
    const pom = `<project ${NS}><modules></modules></project>`;
    expect(getRootModulePaths(pom)).toEqual([]);
  });

  it('trims whitespace from module paths', () => {
    const pom = `<project ${NS}><modules><module>  bom/core  </module></modules></project>`;
    expect(getRootModulePaths(pom)).toEqual(['bom/core']);
  });

  it('filters out empty module entries', () => {
    const pom = `<project ${NS}><modules><module></module><module>platform</module></modules></project>`;
    expect(getRootModulePaths(pom)).toEqual(['platform']);
  });

  it('returns empty array for malformed XML without throwing', () => {
    expect(getRootModulePaths('<project><modules><module>unclosed')).toEqual([]);
  });
});

describe('isBomOrParentModule', () => {
  it('returns true for pom packaging with dependencyManagement (BOM module)', () => {
    const pom = `<project ${NS}><packaging>pom</packaging><dependencyManagement><dependencies/></dependencyManagement></project>`;
    expect(isBomOrParentModule(pom)).toBe(true);
  });

  it('returns false for pom packaging with modules but no dependencyManagement (aggregator)', () => {
    const pom = `<project ${NS}><packaging>pom</packaging><modules><module>child</module></modules></project>`;
    expect(isBomOrParentModule(pom)).toBe(false);
  });

  it('returns true for pom packaging with no modules and no dependencyManagement (parent POM leaf)', () => {
    const pom = `<project ${NS}><packaging>pom</packaging><groupId>org.example</groupId></project>`;
    expect(isBomOrParentModule(pom)).toBe(true);
  });

  it('returns false for jar packaging with dependencyManagement', () => {
    const pom = `<project ${NS}><packaging>jar</packaging><dependencyManagement><dependencies/></dependencyManagement></project>`;
    expect(isBomOrParentModule(pom)).toBe(false);
  });

  it('returns false when packaging element is absent (defaults to jar)', () => {
    const pom = `<project ${NS}><dependencyManagement><dependencies/></dependencyManagement></project>`;
    expect(isBomOrParentModule(pom)).toBe(false);
  });

  it('returns false for malformed XML without throwing', () => {
    expect(isBomOrParentModule('<project><packaging>pom')).toBe(false);
  });
});
```

- [ ] **Step 2: Run tests to verify they fail**

```bash
cd /Users/mdproctor/claude/overunity/wizard && npm test -- --reporter=verbose pom-utils
```
Expected: 12 FAILED (module not found)

- [ ] **Step 3: Create `wizard/src/topology/pom-utils.ts`**

```typescript
function parsePom(content: string): Document | null {
  const doc = new DOMParser().parseFromString(content, 'text/xml');
  if (doc.getElementsByTagName('parsererror').length > 0) return null;
  return doc;
}

export function getRootModulePaths(pomContent: string): string[] {
  const doc = parsePom(pomContent);
  if (!doc) return [];
  return Array.from(doc.getElementsByTagName('module'))
    .map(m => m.textContent?.trim() ?? '')
    .filter(Boolean);
}

export function isBomOrParentModule(pomContent: string): boolean {
  const doc = parsePom(pomContent);
  if (!doc) return false;
  const packaging = doc.getElementsByTagName('packaging')[0]?.textContent?.trim();
  if (packaging !== 'pom') return false;
  const hasDependencyManagement = doc.getElementsByTagName('dependencyManagement').length > 0;
  const hasModules = doc.getElementsByTagName('modules').length > 0;
  return hasDependencyManagement || !hasModules;
}
```

- [ ] **Step 4: Run tests to verify they pass**

```bash
cd /Users/mdproctor/claude/overunity/wizard && npm test -- --reporter=verbose pom-utils
```
Expected: 12 PASSED

- [ ] **Step 5: Commit**

```bash
git -C /Users/mdproctor/claude/overunity add wizard/src/topology/pom-utils.ts wizard/src/topology/pom-utils.test.ts
git -C /Users/mdproctor/claude/overunity commit -m "feat(wizard): add POM parsing utilities for BOM/parent module detection Refs #157"
```

---

### Task 2: Documentation updates (3 files)

**Files:**
- Modify: `docs/reference/configuration.md` — expand `base-modules` comment + add prose section
- Modify: `docs/getting-started.md` — add Maven BOM callout
- Modify: `docs/reference/pipeline-format.md` — add cross-reference at SNAPSHOT BOM note

**Interfaces:**
- Consumes: nothing
- Produces: nothing (documentation only)
- Discovery: Not applicable

No test cycle — prose edits. Verify by reading the rendered output.

- [ ] **Step 1: Update `docs/reference/configuration.md`**

Locate the `base-modules:` block (around line 103). Replace the existing 2-line comment block with:

```yaml
  # Base modules — built sequentially in the warm-cache job BEFORE any parallel level
  # builds start. All base module artifacts land in ~/.m2 before the first -T 1C run.
  #
  # Maven BOM rule: Any module with <packaging>pom</packaging> that other modules import
  # via <dependencyManagement><scope>import</scope> or reference as <parent> MUST be
  # listed here.
  #
  # Why: Maven reads all reactor POMs concurrently during parallel init. If BOM A is
  # imported by BOM B, B can fail to resolve A's POM because A isn't in ~/.m2 yet.
  # base-modules eliminates this race entirely — no -fae, no self-heal retries needed.
  #
  # Symptom when missing: "Could not find artifact", "Could not resolve" on startup,
  # or downstream levels missing artifacts from modules that should have been built.
  base-modules:
    - bom/core-bom      # pom-packaging BOMs with <dependencyManagement>
    - platform-parent   # <parent> POMs used across modules
```

Then find the "## Complete Example" section heading. Insert a new `## Maven BOM and the initialization race` section immediately before it:

```markdown
## Maven BOM and the initialization race

Maven parallel builds (`-T 1C`) read all reactor POMs concurrently at startup. If module B
imports BOM A via `<dependencyManagement><scope>import</scope>`, and A is also in the reactor,
B can fail to resolve A's POM because A isn't installed to `~/.m2` yet. This causes "Could not
find artifact" or "Could not resolve" errors at the very start of the build — before any code
compiles.

**`base-modules` fixes this.** Modules listed in `base-modules` are built sequentially in the
warm-cache job, before any parallel level starts. By the time `-T 1C` builds begin, all BOM and
parent POM artifacts are already in `~/.m2`.

**When to use it:** Add a module to `base-modules` if it matches either of these:
- It has `<packaging>pom</packaging>` and a `<dependencyManagement>` section (a BOM)
- It has `<packaging>pom</packaging>` and is referenced as `<parent>` by other modules

**Example** for a project with several BOMs and a shared parent:

```yaml
base-modules:
  - bom/core-bom          # <dependencyManagement> with internal BOM imports
  - bom/platform-bom      # imported by all service modules
  - build-parent          # <parent> for all Maven modules, no <dependencyManagement>
```

If the race is not fixed, symptoms include `-fae` being needed, self-heal retries on startup
failures, and downstream level jobs failing with "artifact does not exist" on modules that
should have been built by an earlier level.
```

- [ ] **Step 2: Update `docs/getting-started.md`**

Find the "Common starting configs" subsection. The multi-repo config example already shows `base-modules: [parent]`. Insert this callout immediately after that YAML block (the one with `base-modules: [parent]`):

```markdown
> **Maven BOM note:** If your project uses BOM POMs (`<dependencyManagement><scope>import</scope>`)
> or shared parent POMs, add them to `base-modules`. Without this, parallel builds can hit a
> POM initialization race causing mysterious "Could not resolve" failures at startup.
> See the [configuration reference](reference/configuration.md#maven-bom-and-the-initialization-race).
```

- [ ] **Step 3: Update `docs/reference/pipeline-format.md`**

Find line 183 (the paragraph beginning "When to use: Projects with SNAPSHOT BOM imports between modules"). Add at the end of that paragraph:

```
If your BOM POMs are listed in `base-modules`, this race doesn't occur — no workarounds (`-fae`, aggregator XML) are needed.
```

- [ ] **Step 4: Commit**

```bash
git -C /Users/mdproctor/claude/overunity add docs/reference/configuration.md docs/getting-started.md docs/reference/pipeline-format.md
git -C /Users/mdproctor/claude/overunity commit -m "docs: document Maven BOM initialization race and base-modules requirement Refs #157"
```

---

## Batch 2: Wizard BOM detection

### Task 3: `OrgScanner.detectBomModules`

**Files:**
- Modify: `wizard/src/github/org-scanner.ts` — add `detectBomModules` method + import
- Modify: `wizard/src/github/org-scanner.test.ts` — add `detectBomModules` describe block

**Interfaces:**
- Consumes: `getRootModulePaths`, `isBomOrParentModule` from `../topology/pom-utils.js`; `GitHubClient.getFileContent` (already on client)
- Produces: `OrgScanner.detectBomModules(repos: ScannedRepo[]): Promise<string[]>` — returns flat list of `${repo.name}/${modPath}` strings for all detected BOM/parent modules across all selected Maven repos
- Discovery: Not applicable — called directly by `SetupWizard`

**Test cases:**
1. Maven repo with two BOM modules in root POM returns both with repo-name prefix — Behavioral, happy path
2. Non-maven repo in list produces zero API calls — Behavioral, filter
3. Non-selected repo produces zero API calls — Behavioral, filter
4. Root POM with 51 modules: exactly 50 module pom.xml fetches made (cap enforcement) — Behavioral, boundary
5. GitHub error on one repo: remaining repos still scanned (per-repo error boundary) — Robustness

- [ ] **Step 1: Write failing tests for cases 1-3**

Add a new `describe('detectBomModules', ...)` block in `wizard/src/github/org-scanner.test.ts`:

```typescript
import { getRootModulePaths, isBomOrParentModule } from '../topology/pom-utils.js';

// helper: build a minimal BOM pom.xml string
function bomPom(artifactId: string): string {
  return `<project xmlns="http://maven.apache.org/POM/4.0.0"><packaging>pom</packaging><artifactId>${artifactId}</artifactId><dependencyManagement><dependencies/></dependencyManagement></project>`;
}
function rootPom(modules: string[]): string {
  const mods = modules.map(m => `<module>${m}</module>`).join('');
  return `<project xmlns="http://maven.apache.org/POM/4.0.0"><packaging>pom</packaging><modules>${mods}</modules></project>`;
}
function scannedRepo(name: string, provider = 'maven', selected = true): ScannedRepo {
  return { name, fullName: `myorg/${name}`, provider, selected, language: 'Java' };
}

describe('detectBomModules', () => {
  it('returns repo-prefixed paths for detected BOM modules', async () => {
    const getFileContent = vi.fn().mockImplementation((_o, _r, path: string) => {
      if (path === 'pom.xml') return Promise.resolve(rootPom(['bom/core-bom', 'engine']));
      if (path === 'bom/core-bom/pom.xml') return Promise.resolve(bomPom('core-bom'));
      if (path === 'engine/pom.xml') return Promise.resolve('<project xmlns="http://maven.apache.org/POM/4.0.0"><packaging>jar</packaging></project>');
      return Promise.resolve(null);
    });
    const scanner = new OrgScanner(mockClient({ getFileContent }));
    const result = await scanner.detectBomModules([scannedRepo('myrepo')]);
    expect(result).toEqual(['myrepo/bom/core-bom']);
  });

  it('produces zero API calls for non-maven repos', async () => {
    const getFileContent = vi.fn().mockResolvedValue(null);
    const scanner = new OrgScanner(mockClient({ getFileContent }));
    await scanner.detectBomModules([scannedRepo('myrepo', 'npm')]);
    expect(getFileContent).not.toHaveBeenCalled();
  });

  it('produces zero API calls for non-selected repos', async () => {
    const getFileContent = vi.fn().mockResolvedValue(null);
    const scanner = new OrgScanner(mockClient({ getFileContent }));
    await scanner.detectBomModules([scannedRepo('myrepo', 'maven', false)]);
    expect(getFileContent).not.toHaveBeenCalled();
  });
```

- [ ] **Step 2: Run tests to verify they fail**

```bash
cd /Users/mdproctor/claude/overunity/wizard && npm test -- --reporter=verbose org-scanner
```
Expected: 3 new tests FAILED (method does not exist)

- [ ] **Step 3: Implement `detectBomModules` in `org-scanner.ts`**

Add import at top of `wizard/src/github/org-scanner.ts`:
```typescript
import { getRootModulePaths, isBomOrParentModule } from '../topology/pom-utils.js';
```

Add method to `OrgScanner` class (after `scanDependencies`):
```typescript
async detectBomModules(repos: ScannedRepo[]): Promise<string[]> {
  const BOM_MODULE_CAP = 50;
  const allCandidates: string[] = [];
  for (const repo of repos.filter(r => r.selected && r.provider === 'maven')) {
    try {
      const [owner] = repo.fullName.split('/');
      const rootPom = await this.client.getFileContent(owner, repo.name, 'pom.xml');
      if (!rootPom) continue;
      const modulePaths = getRootModulePaths(rootPom).slice(0, BOM_MODULE_CAP);
      for (const modPath of modulePaths) {
        try {
          const modPom = await this.client.getFileContent(owner, repo.name, `${modPath}/pom.xml`);
          if (modPom && isBomOrParentModule(modPom)) {
            allCandidates.push(`${repo.name}/${modPath}`);
          }
        } catch {
          // skip individual module fetch failures
        }
      }
    } catch {
      // skip entire repo on error — do not abort detection for other repos
    }
  }
  return allCandidates;
}
```

- [ ] **Step 4: Run tests to verify they pass**

```bash
cd /Users/mdproctor/claude/overunity/wizard && npm test -- --reporter=verbose org-scanner
```
Expected: existing tests + 3 new PASSED

- [ ] **Step 5: Write failing tests for cases 4-5**

```typescript
  it('fetches exactly 50 module pom.xml files when root POM has 51 modules', async () => {
    const modules = Array.from({ length: 51 }, (_, i) => `mod${i}`);
    const getFileContent = vi.fn().mockImplementation((_o, _r, path: string) => {
      if (path === 'pom.xml') return Promise.resolve(rootPom(modules));
      return Promise.resolve('<project xmlns="http://maven.apache.org/POM/4.0.0"><packaging>jar</packaging></project>');
    });
    const scanner = new OrgScanner(mockClient({ getFileContent }));
    await scanner.detectBomModules([scannedRepo('myrepo')]);
    // 1 root pom.xml + 50 module pom.xml calls (cap applied)
    expect(getFileContent).toHaveBeenCalledTimes(51);
  });

  it('continues scanning remaining repos when one repo throws', async () => {
    const getFileContent = vi.fn().mockImplementation((_o, repo: string, path: string) => {
      if (repo === 'broken' && path === 'pom.xml') return Promise.reject(new Error('rate limit'));
      if (path === 'pom.xml') return Promise.resolve(rootPom(['bom/core-bom']));
      if (path === 'bom/core-bom/pom.xml') return Promise.resolve(bomPom('core-bom'));
      return Promise.resolve(null);
    });
    const scanner = new OrgScanner(mockClient({ getFileContent }));
    const result = await scanner.detectBomModules([
      scannedRepo('broken'),
      scannedRepo('healthy'),
    ]);
    expect(result).toEqual(['healthy/bom/core-bom']);
  });
});
```

- [ ] **Step 6: Run tests to verify they pass**

```bash
cd /Users/mdproctor/claude/overunity/wizard && npm test -- --reporter=verbose org-scanner
```
Expected: all 5 new tests PASSED

- [ ] **Step 7: Commit**

```bash
git -C /Users/mdproctor/claude/overunity add wizard/src/github/org-scanner.ts wizard/src/github/org-scanner.test.ts
git -C /Users/mdproctor/claude/overunity commit -m "feat(wizard): add OrgScanner.detectBomModules for BOM/parent module detection Refs #157"
```

---

### Task 4: `SetupWizard` BOM integration

**Files:**
- Modify: `wizard/src/wizard/setup-wizard.ts`

**Interfaces:**
- Consumes: `OrgScanner.detectBomModules` (Task 3), `this.bomCandidates` state field
- Produces: Pre-populated `topology.buildConfig['base-modules']` shown in Build Config sub-step
- Discovery: Not applicable — UI state update

No unit tests for Lit component logic; verify visually (see Step 5).

- [ ] **Step 1: Add `bomCandidates` state field**

In `setup-wizard.ts`, add after the existing `@state()` declarations (around line 44):
```typescript
@state() private bomCandidates: string[] = [];
```

- [ ] **Step 2: Update `scanRepos` to run BOM detection**

The existing `scanRepos` method (lines 118-129) creates a local `scanner` variable. Add BOM detection after `scanDependencies`, using the same scanner instance:

```typescript
private async scanRepos() {
  if (!this.client) return;
  this.scanning = true;
  try {
    const scanner = new OrgScanner(this.client);
    this.scannedRepos = await scanner.scanOrg(this.orgName);
    this.depEdges = await scanner.scanDependencies(this.scannedRepos.filter(r => r.selected));
    this.bomCandidates = await scanner.detectBomModules(this.scannedRepos);
  } catch (err) {
    this.scannedRepos = [];
  }
  this.scanning = false;
}
```

- [ ] **Step 3: Update `applyScannedRepos` to merge BOM candidates**

The existing `applyScannedRepos` method (lines 135-141) is synchronous — keep it synchronous, using the pre-computed `this.bomCandidates`:

```typescript
private applyScannedRepos() {
  const selected = this.scannedRepos.filter(r => r.selected);
  this.repos = selected.map(r => createRepoEntry({ name: r.name, provider: r.provider }));
  this.topology = { ...this.topology, repos: this.repos, org: this.orgName, name: this.orgName };
  const levels = autoSuggest(this.repos, this.depEdges);
  this.topology = { ...this.topology, levels };
  if (this.bomCandidates.length > 0) {
    const existing: string[] = this.topology.buildConfig['base-modules'] ?? [];
    const merged = [...new Set([...existing, ...this.bomCandidates])];
    this.topology = {
      ...this.topology,
      buildConfig: { ...this.topology.buildConfig, 'base-modules': merged },
    };
  }
}
```

- [ ] **Step 4: Add UI hint in Build Config sub-step**

In `renderConfigSubStep`, in the `'build'` case (around line 333), add the hint before the `<build-config-editor>` element:

```typescript
case 'build':
  return html`
    ${this.bomCandidates.length > 0 ? html`
      <div class="hint" style="color: var(--yellow, #d29922); margin-bottom: 8px;">
        ${this.bomCandidates.length} BOM/parent module(s) detected and added to base-modules.
        Review the list below before continuing.
      </div>
    ` : nothing}
    <build-config-editor
      .config=${this.topology.buildConfig}
      .providerSchema=${this.manifest?.providers.composedSchema ?? {}}
      .baseSchema=${this.manifest?.providers.baseSchema ?? {}}
      @config-changed=${(e: CustomEvent) => {
        this.topology = { ...this.topology, buildConfig: e.detail };
      }}
    ></build-config-editor>`;
```

- [ ] **Step 5: Build and manual smoke test**

```bash
cd /Users/mdproctor/claude/overunity/wizard && npm run build 2>&1 | tail -20
```
Expected: build succeeds with no TypeScript errors.

Then run all wizard tests:
```bash
npm test 2>&1 | tail -20
```
Expected: all tests PASSED, no regressions.

- [ ] **Step 6: Commit**

```bash
git -C /Users/mdproctor/claude/overunity add wizard/src/wizard/setup-wizard.ts
git -C /Users/mdproctor/claude/overunity commit -m "feat(wizard): pre-populate base-modules from BOM/parent module detection Refs #157"
```

---

## Batch 3: Provider tightening + verification

### Task 5: `provider_check_base_cached` update

**Files:**
- Modify: `scripts/providers/maven/provider.sh` — replace `provider_check_base_cached` body
- Modify: `tests/test-ci-scripts.py` — add shell provider test block

**Interfaces:**
- Consumes: `$CACHE_PATH`, `$ARTIFACT_GROUP` env vars (passed as positional args to function)
- Produces: exit 0 with `::notice::` annotation (pom-only artifact found), or exit 1 with `::error::` annotation; exit 0 with `::warning::` when artifact_group is empty
- Discovery: Not applicable — called by `build-level.sh` orchestration

**Test cases:**
1. Cache path with pom-only artifact directory → exits 0, notice annotation — Behavioral, happy path
2. Cache path with only JAR+POM artifact directories → exits 1, error annotation — Correctness
3. Cache path missing entirely → exits 1, error annotation — Robustness
4. Empty `artifact_group` → exits 0, warning annotation — Boundary, guard path
5. Pom-only artifact outside artifact group path → exits 1 (narrowness check) — Correctness

- [ ] **Step 1: Write failing tests**

Add a new test section in `tests/test-ci-scripts.py`. Add these imports at the top if not present: `import re, subprocess, tempfile, pathlib`.

Then add the test block (at the bottom of the file, before the final results reporting):

```python
# ── provider_check_base_cached tests ─────────────────────────────

PROVIDER_SH = os.path.join(REPO_ROOT, 'scripts', 'providers', 'maven', 'provider.sh')

def run_check_base_cached(tmp_dir, artifact_group):
    script = f'source {PROVIDER_SH}; provider_check_base_cached "{tmp_dir}" "{artifact_group}"; echo "EXIT:$?"'
    result = subprocess.run(['bash', '-c', script], capture_output=True, text=True)
    output = result.stdout + result.stderr
    m = re.search(r'EXIT:(\d+)', output)
    exit_code = int(m.group(1)) if m else -1
    return exit_code, output

@test('provider_check_base_cached: pom-only dir exits 0 with notice')
def _():
    with tempfile.TemporaryDirectory() as tmp:
        bom_dir = os.path.join(tmp, 'org', 'kie', 'kie-parent', '1.0')
        os.makedirs(bom_dir)
        pathlib.Path(os.path.join(bom_dir, 'kie-parent-1.0.pom')).touch()
        # no .jar — pom-only
        code, out = run_check_base_cached(tmp, 'org/kie')
        assert code == 0, f'expected exit 0, got {code}\n{out}'
        assert '::notice::' in out, f'expected ::notice:: annotation\n{out}'

@test('provider_check_base_cached: JAR+POM dir exits 1 with error')
def _():
    with tempfile.TemporaryDirectory() as tmp:
        jar_dir = os.path.join(tmp, 'org', 'kie', 'engine', '1.0')
        os.makedirs(jar_dir)
        pathlib.Path(os.path.join(jar_dir, 'engine-1.0.pom')).touch()
        pathlib.Path(os.path.join(jar_dir, 'engine-1.0.jar')).touch()
        # JAR present — not a BOM artifact dir
        code, out = run_check_base_cached(tmp, 'org/kie')
        assert code == 1, f'expected exit 1, got {code}\n{out}'
        assert '::error::' in out, f'expected ::error:: annotation\n{out}'

@test('provider_check_base_cached: missing cache dir exits 1 with error')
def _():
    code, out = run_check_base_cached('/nonexistent/path', 'org/kie')
    assert code == 1, f'expected exit 1, got {code}\n{out}'
    assert '::error::' in out, f'expected ::error:: annotation\n{out}'

@test('provider_check_base_cached: empty artifact_group exits 0 with warning')
def _():
    with tempfile.TemporaryDirectory() as tmp:
        code, out = run_check_base_cached(tmp, '')
        assert code == 0, f'expected exit 0, got {code}\n{out}'
        assert '::warning::' in out, f'expected ::warning:: annotation\n{out}'

@test('provider_check_base_cached: pom-only outside group dir exits 1')
def _():
    with tempfile.TemporaryDirectory() as tmp:
        # Create pom-only artifact under different group (org/spring, not org/kie)
        other_dir = os.path.join(tmp, 'org', 'spring', 'parent', '5.0')
        os.makedirs(other_dir)
        pathlib.Path(os.path.join(other_dir, 'parent-5.0.pom')).touch()
        # Check looks only under org/kie
        code, out = run_check_base_cached(tmp, 'org/kie')
        assert code == 1, f'expected exit 1, got {code}\n{out}'
```

- [ ] **Step 2: Run tests to verify they fail**

```bash
python3 /Users/mdproctor/claude/overunity/tests/test-ci-scripts.py 2>&1 | grep -E "PASS|FAIL|provider_check"
```
Expected: 5 provider_check_base_cached tests FAIL

- [ ] **Step 3: Update `provider_check_base_cached` in `provider.sh`**

Replace the existing `provider_check_base_cached` function body (lines 166-185 of `scripts/providers/maven/provider.sh`):

```bash
provider_check_base_cached() {
  local cache_path="$1"
  local artifact_group="$2"

  if [ -z "$artifact_group" ]; then
    echo "::warning::artifact-group not set — skipping BOM artifact verification"
    return 0
  fi

  local artifact_path="$cache_path/$artifact_group"

  if [ ! -d "$artifact_path" ]; then
    echo "::error::Base module artifacts missing: $artifact_path does not exist — check base-modules config"
    return 1
  fi

  python3 -c "
import os, sys
path = sys.argv[1]
for root, dirs, files in os.walk(path):
    poms = [f for f in files if f.endswith('.pom')]
    jars = [f for f in files if f.endswith('.jar')]
    if poms and not jars:
        rel = os.path.relpath(root, path)
        print('::notice::BOM/parent POM artifacts verified in cache: ' + rel)
        sys.exit(0)
print('::error::No BOM/parent POM artifacts found in ' + path + ' — ensure base-modules includes BOM/parent POMs')
sys.exit(1)
" "$artifact_path"
}
```

- [ ] **Step 4: Run tests to verify they pass**

```bash
python3 /Users/mdproctor/claude/overunity/tests/test-ci-scripts.py 2>&1 | grep -E "PASS|FAIL|provider_check"
```
Expected: 5 provider_check_base_cached tests PASSED

- [ ] **Step 5: Commit**

```bash
git -C /Users/mdproctor/claude/overunity add scripts/providers/maven/provider.sh tests/test-ci-scripts.py
git -C /Users/mdproctor/claude/overunity commit -m "fix(provider): tighten provider_check_base_cached to verify BOM/parent POM artifacts Refs #157"
```

---

### Task 6: Full verification

**Files:** None — read-only verification

- [ ] **Step 1: Run full wizard test suite**

```bash
cd /Users/mdproctor/claude/overunity/wizard && npm test 2>&1 | tail -30
```
Expected: all tests PASSED, no regressions in existing topology, github, or config tests.

- [ ] **Step 2: Run full Python test suite**

```bash
python3 /Users/mdproctor/claude/overunity/tests/test-ci-scripts.py 2>&1 | tail -20
```
Expected: all tests PASSED including the 5 new provider_check_base_cached tests.

- [ ] **Step 3: Run typecheck**

```bash
cd /Users/mdproctor/claude/overunity/wizard && npm run typecheck 2>&1 | tail -20
```
Expected: 0 TypeScript errors.

- [ ] **Step 4: Validate workflow YAML (if actionlint available)**

```bash
which actionlint && actionlint /Users/mdproctor/claude/overunity/.github/workflows/reactor.yml || echo "actionlint not installed — skipping"
```

---

## References

- `/Users/mdproctor/claude/overunity/docs/specs/issue-157-base-modules-bom-docs/2026-12-29-base-modules-bom-docs-design.md` — design spec this plan implements
- `/Users/mdproctor/claude/public/overunity/specs/issue-157-base-modules-bom-docs/test-strategy.md` — test cases source
- `wizard/src/topology/auto-suggest.ts:81-105` — `parseMavenDeps` (sibling function, regex-based)
- `wizard/src/wizard/setup-wizard.ts:118-141` — `scanRepos` and `applyScannedRepos` (integration points)
- `wizard/src/github/org-scanner.ts:52-82` — `scanDependencies` (sibling method)
- `scripts/providers/maven/provider.sh:166-185` — `provider_check_base_cached` (before update)
- `scripts/detect-cross-level-deps.py:30-60` — Python POM parsing with ElementTree (reference pattern)
- mdproctor/overunity#157 — focal issue
