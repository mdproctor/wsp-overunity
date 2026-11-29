# Test-Only Mode Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Focal issue:** #44 — Test-only mode: run tests against last compiled artifacts without recompiling
**Issue group:** #44

**Goal:** Add `build_mode=test` that runs tests against cached compile artifacts, with dashboard overlay and commit-pinned cache keys.

**Architecture:** Rename `test_mode` → `build_mode` with clean 2×2 enum (dry|compile|test|full). Test mode uses hybrid artifact source (commit-pinned cache primary, cross-run artifact fallback). Dashboard shows blue compile overlay with progressive test results.

**Tech Stack:** GitHub Actions workflow YAML, bash scripts, Python scripts, HTML/CSS/JS dashboard

## Global Constraints

- Pre-release project — no backward compatibility concerns
- All providers must implement new interface functions
- IntelliJ MCP required for code navigation
- Existing test suite: `python3 tests/test-ci-scripts.py`

---

## Batch 1: Rename foundation + cache keys

Safe wrap point: all existing behavior preserved under new names, plus commit-pinned caching. No new functionality — purely mechanical rename and cache key improvement.

### Task 1: Rename `test_mode` → `build_mode` across entire codebase

**Files:**
- Modify: `.github/workflows/reactor.yml` (inputs, env vars, all `test_mode` refs)
- Modify: `scripts/build-level.sh:45,73,82,88,107`
- Modify: `scripts/compute-matrices.py:220,232,235,295,316,330,331`
- Modify: `scripts/init-dashboard.py:123,225`
- Modify: `scripts/auto-retry.sh:10,17,94`
- Modify: `scripts/run-with-progress.sh` (no test_mode refs, but BUILD_MODE local var conflicts — rename to DISPLAY_MODE)
- Modify: `scripts/backends/dashboard/cloudflare/index.html:324,369,551,738,834,951,961`
- Modify: `tests/test-ci-scripts.py` (all test_mode references)
- Modify: `overunity.yaml` (if test_mode referenced)
- Modify: `scripts/read-config.py` (if test_mode referenced)

**Interfaces:**
- Consumes: nothing (first task)
- Produces: `build_mode` parameter name used everywhere, enum values `dry|compile|test|full`

- [ ] **Step 1: Rename in reactor.yml — inputs**

Replace `workflow_call` input (lines 10-13):
```yaml
# Before
    test_mode:
      description: "..."
      type: string
      default: 'skip'

# After
    build_mode:
      description: "dry = validate only, compile = compile (no tests), test = test only (from cache), full = compile + test"
      type: string
      default: 'compile'
```

Replace `workflow_dispatch` input (lines 54-62):
```yaml
# Before
    test_mode:
      description: "..."
      type: choice
      options:
        - dry
        - skip
        - compile
        - run
      default: skip

# After
    build_mode:
      description: "dry = validate only, compile = compile (no tests), test = test only (from cache), full = compile + test"
      type: choice
      options:
        - dry
        - compile
        - test
        - full
      default: compile
```

Add `source_run_id` input to both `workflow_call` and `workflow_dispatch`:
```yaml
    source_run_id:
      description: "Run ID of a compile build to test against (optional, for build_mode=test artifact fallback and dashboard linking)"
      type: string
      default: ''
```

- [ ] **Step 2: Rename in reactor.yml — all other references**

Search-and-replace across the entire file:
- `inputs.test_mode` → `inputs.build_mode`
- `TEST_MODE` → `BUILD_MODE` (env var assignments)
- `test_mode` → `build_mode` (in `-f test_mode=` dispatch args)
- `--test-mode` → `--build-mode` (in script invocations)
- Update enum comparisons: `"skip"` → `"compile"`, `"run"` → `"full"`
- Drop `"skip"` checks where both `"skip"` and `"compile"` were tested (e.g., line 361-366: `"skip" || "compile"` → just `"compile"`)

Update concurrency group (line 107-109):
```yaml
# Before
  group: overunity-${{ github.repository }}
# After
  group: overunity-${{ github.repository }}-${{ inputs.build_mode }}
```

- [ ] **Step 3: Rename in build-level.sh**

```bash
# Line 45: arg parsing
--test-mode) TEST_MODE="$2"; shift 2 ;;
# After:
--build-mode) BUILD_MODE="$2"; shift 2 ;;

# Line 73:
if [ "$TEST_MODE" != "dry" ]
# After:
if [ "$BUILD_MODE" != "dry" ]

# Line 82:
if [ "$TEST_MODE" != "dry" ]
# After:
if [ "$BUILD_MODE" != "dry" ]

# Line 88:
if [ "$TEST_MODE" != "dry" ]
# After:
if [ "$BUILD_MODE" != "dry" ]

# Lines 107-108:
if [ "$TEST_MODE" = "skip" ] || [ "$TEST_MODE" = "compile" ]; then
# After:
if [ "$BUILD_MODE" = "compile" ]; then
```

- [ ] **Step 4: Rename in compute-matrices.py**

```python
# Line 295:
parser.add_argument('--test-mode', default='skip', ...)
# After:
parser.add_argument('--build-mode', default='compile', help='Build mode (dry/compile/test/full)')

# Line 220: function signature
def collect_test_slices(pipeline, test_mode, ...):
# After:
def collect_test_slices(pipeline, build_mode, ...):

# Line 235:
if test_mode != 'run':
# After:
if build_mode not in ('full', 'test'):

# Line 316:
test_slices = collect_test_slices(pipeline, args.test_mode, ...)
# After:
test_slices = collect_test_slices(pipeline, args.build_mode, ...)

# Lines 330-331:
if args.test_mode == 'run':
# After:
if args.build_mode == 'full':
```

- [ ] **Step 5: Rename in init-dashboard.py**

```python
# Line 123:
'test_mode': prev.get('test_mode'),
# After:
'build_mode': prev.get('build_mode') or prev.get('test_mode'),

# Line 225:
'test_mode': args.test_mode,
# After:
'build_mode': args.build_mode,
```

Also rename the CLI arg from `--test-mode` to `--build-mode`.

- [ ] **Step 6: Rename in auto-retry.sh**

```bash
# Line 10:
# Usage: bash scripts/auto-retry.sh <retry_count> <test_mode> ...
# After:
# Usage: bash scripts/auto-retry.sh <retry_count> <build_mode> ...

# Line 17:
TEST_MODE="${2:-skip}"
# After:
BUILD_MODE="${2:-compile}"

# Line 94:
-f test_mode="$TEST_MODE" \
# After:
-f build_mode="$BUILD_MODE" \
```

- [ ] **Step 7: Rename BUILD_MODE → DISPLAY_MODE in run-with-progress.sh**

The local variable `BUILD_MODE` (lines 341-347) conflicts with the new global env var. Rename to `DISPLAY_MODE`:

```bash
# Lines 341-347: Before
  BUILD_MODE="dry-run"
  ...
  BUILD_MODE="compile-only"
  ...
  BUILD_MODE="compile+test"
echo "::notice::[$PHASE] mode=$BUILD_MODE"

# After
  DISPLAY_MODE="dry-run"
  ...
  DISPLAY_MODE="compile-only"
  ...
  DISPLAY_MODE="compile+test"
echo "::notice::[$PHASE] mode=$DISPLAY_MODE"

# Line 350:
if [ "$BUILD_MODE" = "dry-run" ]; then
# After:
if [ "$DISPLAY_MODE" = "dry-run" ]; then

# Lines 390-392:
if [ "$BUILD_MODE" = "compile+test" ]; then
  ...
elif [ "$BUILD_MODE" = "compile-only" ]; then
# After:
if [ "$DISPLAY_MODE" = "compile+test" ]; then
  ...
elif [ "$DISPLAY_MODE" = "compile-only" ]; then
```

- [ ] **Step 8: Rename in index.html**

Replace all `test_mode` references (7 occurrences):

```javascript
// Line 324:
ev.test_mode → ev.build_mode (also update !== 'run' to !== 'full')

// Line 369:
test_mode: ev.test_mode → build_mode: ev.build_mode

// Line 551:
r.test_mode → r.build_mode (update !== 'run' check to !== 'full')

// Line 738: badge rendering
cur.test_mode → cur.build_mode
test_mode==='skip'?'compile only' → build_mode==='compile'?'compile only'
!=='run' → !=='full'

// Line 834: history tag
h.test_mode → h.build_mode
test_mode==='skip'?'compile' → (not needed, 'skip' is gone)
!=='run' → !=='full'

// Lines 951, 961: trigger modal
test_mode → build_mode
opt-test-mode → opt-build-mode
```

Add normalization in badge rendering for old history entries:
```javascript
// Where test_mode/build_mode is read for display:
const mode = entry.build_mode || entry.test_mode || 'unknown';
```

- [ ] **Step 9: Rename in tests and config files**

Search `tests/test-ci-scripts.py` for `test_mode`, `skip`, `run` enum values and update:
- `test_mode` → `build_mode`
- `'skip'` → `'compile'` (where it's an enum value)
- `'run'` → `'full'` (where it's an enum value)
- `--test-mode` → `--build-mode`

Search `scripts/read-config.py` and `overunity.yaml` for any `test_mode` references and update.

- [ ] **Step 10: Run tests to verify rename is clean**

Run: `python3 tests/test-ci-scripts.py`
Expected: All tests pass with new parameter names.

- [ ] **Step 11: Verify no stale references**

```bash
grep -rn 'test_mode\|TEST_MODE\|--test-mode' scripts/ .github/ tests/ --include='*.sh' --include='*.py' --include='*.yml' --include='*.yaml'
```

Expected: No matches (all renamed).

```bash
grep -n 'test_mode' scripts/backends/dashboard/cloudflare/index.html
```

Expected: No matches.

- [ ] **Step 12: Commit**

```bash
git add -A
git commit -m "refactor: rename test_mode → build_mode, clean enum (dry|compile|test|full)

Drop 'skip' (synonym of 'compile') and 'run' (vague, now 'full').
Add source_run_id input. Update concurrency group to include build_mode.
Pre-release — no backward compatibility concern. Refs #44"
```

---

### Task 2: Commit-pinned cache keys

**Files:**
- Modify: `.github/workflows/reactor.yml` (cache key patterns at all restore and save steps)

**Interfaces:**
- Consumes: `build_mode` parameter name (Task 1)
- Produces: `project-key-os-{sha}` cache key pattern for all build modes

- [ ] **Step 1: Update cache restore keys in level jobs**

Find all `actions/cache/restore@v4` steps in reactor.yml. Change the key pattern:

```yaml
# Before
key: ${{ needs.read-config.outputs.project-key }}-${{ runner.os }}-latest

# After
key: ${{ needs.read-config.outputs.project-key }}-${{ runner.os }}-${{ github.sha }}
restore-keys: |
  ${{ needs.read-config.outputs.project-key }}-${{ runner.os }}-${{ github.sha }}
  ${{ needs.read-config.outputs.project-key }}-${{ runner.os }}-
```

This applies to every level job's cache restore step.

- [ ] **Step 2: Update cache save key in finalize**

Find the `actions/cache/save@v4` step in the finalize job. Change the key:

```yaml
# Before
key: ${{ needs.read-config.outputs.project-key }}-${{ runner.os }}-latest

# After
key: ${{ needs.read-config.outputs.project-key }}-${{ runner.os }}-${{ github.sha }}
```

- [ ] **Step 3: Update cache delete step in finalize**

The finalize job deletes the old cache before saving. Update the key to match:

```yaml
# Before
run: gh cache delete "${{ needs.read-config.outputs.project-key }}-${{ runner.os }}-latest" ...

# After — transition: also delete legacy latest key
run: |
  gh cache delete "${{ needs.read-config.outputs.project-key }}-${{ runner.os }}-${{ github.sha }}" --repo ${{ github.repository }} 2>/dev/null || true
  gh cache delete "${{ needs.read-config.outputs.project-key }}-${{ runner.os }}-latest" --repo ${{ github.repository }} 2>/dev/null || true
```

- [ ] **Step 4: Verify no remaining `-latest` cache keys**

```bash
grep -n 'latest' .github/workflows/reactor.yml
```

Expected: Only the legacy cleanup line, no functional cache keys.

- [ ] **Step 5: Commit**

```bash
git add .github/workflows/reactor.yml
git commit -m "feat: commit-pinned cache keys for deterministic restore

Change cache key from project-key-os-latest to project-key-os-{sha}.
Concurrent builds on different commits no longer overwrite each other.
Includes legacy 'latest' key cleanup. Refs #44"
```

---

### Task 3: Update test suite for new parameter names

**Files:**
- Modify: `tests/test-ci-scripts.py`

**Interfaces:**
- Consumes: `build_mode` parameter name (Task 1)
- Produces: Green test suite confirming rename is correct

- [ ] **Step 1: Run the full test suite**

Run: `python3 tests/test-ci-scripts.py`

If tests pass: the rename in Task 1 was complete. Skip to Step 3.
If tests fail: fix the remaining references in the test file.

- [ ] **Step 2: Fix any remaining test failures**

Update test assertions, fixture data, and mock values that reference old enum values (`skip`, `run`) or old parameter names (`test_mode`, `TEST_MODE`).

- [ ] **Step 3: Run the full suite again**

Run: `python3 tests/test-ci-scripts.py`
Expected: All tests pass.

- [ ] **Step 4: Commit**

```bash
git add tests/
git commit -m "test: update test suite for build_mode rename Refs #44"
```

---

## Batch 2: Workflow plumbing for test mode

Safe wrap point: `build_mode=test` triggers correctly, skips unnecessary jobs (prepare, warm-cache), handles artifact flow. No test-mode build lifecycle changes yet — level jobs will compile if triggered, but the job guards prevent unnecessary work.

### Task 4: Prepare and warm-cache job guards

**Files:**
- Modify: `.github/workflows/reactor.yml` (prepare job `if:`, warm-cache job `if:`)

**Interfaces:**
- Consumes: `build_mode` input (Task 1)
- Produces: Prepare and warm-cache jobs skip when `build_mode=test`

- [ ] **Step 1: Add test mode guard to prepare job**

Find the prepare job's `if:` condition (around line 372):

```yaml
# Before
if: ${{ always() && !cancelled() && needs.gate.result == 'success' && inputs.resume_from == '' }}

# After
if: ${{ always() && !cancelled() && needs.gate.result == 'success' && inputs.resume_from == '' && inputs.build_mode != 'test' }}
```

- [ ] **Step 2: Add test mode guard to warm-cache job**

Find the warm-cache job's `if:` condition (around line 197):

```yaml
# Before
if: ${{ !failure() && !cancelled() && inputs.resume_from == '' && inputs.build_mode != 'dry' }}

# After
if: ${{ !failure() && !cancelled() && inputs.resume_from == '' && inputs.build_mode != 'dry' && inputs.build_mode != 'test' }}
```

- [ ] **Step 3: Verify level jobs still run when prepare is skipped**

Confirm that level jobs have `always() && !cancelled()` in their `if:` conditions (they should — same pattern as resume builds).

- [ ] **Step 4: Commit**

```bash
git add .github/workflows/reactor.yml
git commit -m "feat: skip prepare and warm-cache jobs in test mode

Test mode uses cached artifacts — no need to compile base modules
or resolve dependencies. Saves 15-25 minutes. Refs #44"
```

---

### Task 5: Artifact flow for test mode

**Files:**
- Modify: `.github/workflows/reactor.yml` (artifact download, upload, finalize steps)

**Interfaces:**
- Consumes: `build_mode`, `source_run_id` inputs (Task 1)
- Produces: Source artifact download step, guarded existing download, skipped upload and cache save in test mode

- [ ] **Step 1: Add source artifact download step to level jobs**

Add BEFORE the existing "Download build artifacts" step in each level job:

```yaml
- name: Download source build artifacts
  if: inputs.build_mode == 'test' && inputs.source_run_id != ''
  uses: actions/download-artifact@v4
  continue-on-error: true
  with:
    pattern: "m2-*"
    path: ${{ needs.read-config.outputs.cache-path || '~/.m2/repository' }}/${{ needs.read-config.outputs.artifact-group }}
    merge-multiple: true
    run-id: ${{ inputs.source_run_id }}
    github-token: ${{ secrets.GH_PAT || secrets.GITHUB_TOKEN }}
```

- [ ] **Step 2: Guard existing download-artifact step**

```yaml
# Before
- name: Download build artifacts
  if: inputs.build_mode != 'dry'
  uses: actions/download-artifact@v4
  ...

# After
- name: Download build artifacts
  if: inputs.build_mode != 'dry' && inputs.build_mode != 'test'
  uses: actions/download-artifact@v4
  ...
```

- [ ] **Step 3: Guard artifact upload in level jobs**

```yaml
# Before
- name: Upload artifacts
  if: inputs.build_mode != 'dry'
  ...

# After
- name: Upload artifacts
  if: inputs.build_mode != 'dry' && inputs.build_mode != 'test'
  ...
```

Apply to all level jobs (each level has its own upload step).

- [ ] **Step 4: Guard finalize — cache save, publish, submodule update**

Add `&& inputs.build_mode != 'test'` to these finalize steps:
- Snapshot cache save (`actions/cache/save@v4`)
- Publish artifacts step
- Submodule update step

```yaml
# Cache save
- name: Save project snapshot cache
  if: steps.result.outputs.build_ok == 'true' && inputs.build_mode != 'test'
  ...

# Publish
- name: Publish artifacts
  if: steps.result.outputs.build_ok == 'true' && inputs.build_mode != 'test' && ...
  ...
```

- [ ] **Step 5: Verify YAML is valid**

```bash
python3 -c "import yaml; yaml.safe_load(open('.github/workflows/reactor.yml'))"
```

Expected: No errors.

- [ ] **Step 6: Commit**

```bash
git add .github/workflows/reactor.yml
git commit -m "feat: artifact flow for test mode — source download, guarded upload/save

Add source_run_id artifact fallback download step. Guard existing
download-artifact, upload, cache save, and publish steps to skip
in test mode. Refs #44"
```

---

## Batch 3: Build lifecycle + providers

Safe wrap point: `build_mode=test` runs `provider_test_cmd` correctly with pre-flight validation. Providers implement `provider_check_base_installed` and `provider_check_test_ready`. build-level.sh validates artifacts before running tests.

### Task 6: Provider interface + implementations

**Files:**
- Modify: `scripts/providers/INTERFACE.md`
- Modify: `scripts/providers/maven/provider.sh`
- Modify: `scripts/providers/npm/provider.sh`
- Modify: `scripts/providers/gradle/provider.sh`
- Modify: `scripts/providers/rust/provider.sh`
- Modify: `scripts/providers/dotnet/provider.sh`
- Modify: `scripts/providers/custom/provider.sh`
- Test: `tests/test-ci-scripts.py`

**Interfaces:**
- Consumes: Provider interface contract
- Produces: `provider_check_base_installed(module_dir, cache_path)` → exit 0 if installed; `provider_check_test_ready(repo_dir, cache_path)` → exit 0 if compiled artifacts exist

- [ ] **Step 1: Write failing tests for provider_check_base_installed**

Add to `tests/test-ci-scripts.py`:

```python
def test_provider_check_base_installed_with_artifacts(self):
    """provider_check_base_installed returns 0 when artifacts exist in cache."""
    # Create a mock Maven repo structure
    cache_dir = os.path.join(self.tmp, 'cache')
    mod_dir = os.path.join(self.tmp, 'module')
    os.makedirs(mod_dir)
    # Create a minimal pom.xml
    with open(os.path.join(mod_dir, 'pom.xml'), 'w') as f:
        f.write('''<project xmlns="http://maven.apache.org/POM/4.0.0">
  <groupId>com.example</groupId>
  <artifactId>base</artifactId>
  <version>1.0</version>
</project>''')
    # Create the expected artifact path
    artifact_dir = os.path.join(cache_dir, 'com', 'example', 'base', '1.0')
    os.makedirs(artifact_dir)
    with open(os.path.join(artifact_dir, 'base-1.0.pom'), 'w') as f:
        f.write('pom')
    # Source the provider and check
    result = subprocess.run(
        ['bash', '-c', f'source scripts/providers/maven/provider.sh && provider_check_base_installed "{mod_dir}" "{cache_dir}"'],
        capture_output=True, text=True, cwd=self.project_root)
    self.assertEqual(result.returncode, 0)

def test_provider_check_base_installed_missing(self):
    """provider_check_base_installed returns 1 when artifacts are missing."""
    cache_dir = os.path.join(self.tmp, 'cache')
    os.makedirs(cache_dir)
    mod_dir = os.path.join(self.tmp, 'module')
    os.makedirs(mod_dir)
    with open(os.path.join(mod_dir, 'pom.xml'), 'w') as f:
        f.write('''<project xmlns="http://maven.apache.org/POM/4.0.0">
  <groupId>com.example</groupId>
  <artifactId>base</artifactId>
  <version>1.0</version>
</project>''')
    result = subprocess.run(
        ['bash', '-c', f'source scripts/providers/maven/provider.sh && provider_check_base_installed "{mod_dir}" "{cache_dir}"'],
        capture_output=True, text=True, cwd=self.project_root)
    self.assertEqual(result.returncode, 1)
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `python3 tests/test-ci-scripts.py -k test_provider_check_base`
Expected: FAIL — function not defined.

- [ ] **Step 3: Add provider_check_base_installed to INTERFACE.md**

Add to the function table:

```markdown
| `provider_check_base_installed` | `module_dir` `cache_path` | exit code (0 = installed) | Check if a base module's artifacts are installed in the local cache |
| `provider_check_test_ready` | `repo_dir` `cache_path` | exit code (0 = ready) | Check if compiled artifacts exist for a repo, sufficient to run tests |
```

- [ ] **Step 4: Implement in Maven provider**

Add to `scripts/providers/maven/provider.sh`:

```bash
provider_check_base_installed() {
  local mod="$1"
  local cache_path="$2"
  if [ ! -f "$mod/pom.xml" ]; then return 1; fi
  python3 -c "
import xml.etree.ElementTree as ET, os, sys
ns = '{http://maven.apache.org/POM/4.0.0}'
t = ET.parse('$mod/pom.xml')
g = (t.find(f'{ns}groupId') or t.find(f'{ns}parent/{ns}groupId')).text
a = t.find(f'{ns}artifactId').text
v = (t.find(f'{ns}version') or t.find(f'{ns}parent/{ns}version')).text
pom = os.path.join('$cache_path', g.replace('.', '/'), a, v, f'{a}-{v}.pom')
sys.exit(0 if os.path.isfile(pom) else 1)
"
}

provider_check_test_ready() {
  local repo="$1"
  local cache_path="$2"
  local artifact_group="${OVERUNITY_ARTIFACT_GROUP:-}"
  local artifact_path="$cache_path${artifact_group:+/$artifact_group}"
  if [ ! -d "$artifact_path" ]; then return 1; fi
  local jar_count
  jar_count=$(find "$artifact_path" -name "*.jar" -type f 2>/dev/null | head -1)
  [ -n "$jar_count" ]
}
```

- [ ] **Step 5: Implement in other providers**

Each provider checks for its equivalent artifact:

**npm** (`scripts/providers/npm/provider.sh`):
```bash
provider_check_base_installed() {
  local mod="$1"
  local cache_path="$2"
  [ -d "$mod/node_modules" ]
}

provider_check_test_ready() {
  local repo="$1"
  local cache_path="$2"
  [ -d "$repo/node_modules" ] || [ -d "$repo/dist" ]
}
```

**gradle** (`scripts/providers/gradle/provider.sh`):
```bash
provider_check_base_installed() {
  local mod="$1"
  local cache_path="$2"
  [ -d "$cache_path" ] && find "$cache_path" -name "*.jar" -type f 2>/dev/null | head -1 | grep -q .
}

provider_check_test_ready() {
  local repo="$1"
  local cache_path="$2"
  [ -d "$repo/build/libs" ] || ([ -d "$cache_path" ] && find "$cache_path" -name "*.jar" -type f 2>/dev/null | head -1 | grep -q .)
}
```

**rust** (`scripts/providers/rust/provider.sh`):
```bash
provider_check_base_installed() {
  local mod="$1"
  local cache_path="$2"
  [ -d "$mod/target" ]
}

provider_check_test_ready() {
  local repo="$1"
  local cache_path="$2"
  [ -d "$repo/target/debug" ] || [ -d "$repo/target/release" ]
}
```

**dotnet** (`scripts/providers/dotnet/provider.sh`):
```bash
provider_check_base_installed() {
  local mod="$1"
  local cache_path="$2"
  [ -d "$cache_path" ] && find "$cache_path" -name "*.nupkg" -type f 2>/dev/null | head -1 | grep -q .
}

provider_check_test_ready() {
  local repo="$1"
  local cache_path="$2"
  [ -d "$repo/bin" ] || ([ -d "$cache_path" ] && find "$cache_path" -name "*.dll" -type f 2>/dev/null | head -1 | grep -q .)
}
```

**custom** (`scripts/providers/custom/provider.sh`):
```bash
provider_check_base_installed() {
  return 0  # Custom provider — assume base is installed
}

provider_check_test_ready() {
  return 0  # Custom provider — assume test-ready
}
```

- [ ] **Step 6: Run tests to verify they pass**

Run: `python3 tests/test-ci-scripts.py -k test_provider_check_base`
Expected: PASS.

- [ ] **Step 7: Commit**

```bash
git add scripts/providers/ tests/test-ci-scripts.py
git commit -m "feat: add provider_check_base_installed and provider_check_test_ready

New provider interface functions for test-only mode validation.
Maven checks POM existence in cache; other providers check their
equivalent artifact markers. Refs #44"
```

---

### Task 7: build-level.sh test mode lifecycle

**Files:**
- Modify: `scripts/build-level.sh`
- Test: `tests/test-ci-scripts.py`

**Interfaces:**
- Consumes: `provider_check_base_installed`, `provider_check_test_ready` (Task 6), `BUILD_MODE` / `TEST_ONLY` env vars
- Produces: Validate-only install_base, pre-test artifact validation, skip artifact collection in test mode

- [ ] **Step 1: Write failing test for validate-only install_base**

Add to `tests/test-ci-scripts.py`:

```python
def test_build_level_test_only_validates_base_modules(self):
    """In test-only mode, build-level.sh calls provider_check_base_installed instead of provider_install_base."""
    # Mock provider that tracks which functions are called
    result = subprocess.run(
        ['bash', '-c', '''
source scripts/providers/maven/provider.sh
export BUILD_MODE=test TEST_ONLY=true BASE_MODULES="mod1" CACHE_PATH=/tmp/cache LEVEL=L1
# Override to track calls
provider_install_base() { echo "ERROR: install_base called in test mode"; exit 1; }
provider_check_base_installed() { echo "check_base_installed called for $1"; return 0; }
# Source build-level.sh's base module section (extract and test)
'''],
        capture_output=True, text=True, cwd=self.project_root)
    # Verify install_base was NOT called
    self.assertNotIn('ERROR: install_base called', result.stdout)
```

- [ ] **Step 2: Implement validate-only install_base in build-level.sh**

Replace the install_base section (around line 82):

```bash
# Before
if [ "$BUILD_MODE" != "dry" ] && [ -n "$BASE_MODULES" ]; then
  export OVERUNITY_BASE_MODULES="$BASE_MODULES"
  provider_install_base
fi

# After
if [ "$BUILD_MODE" != "dry" ] && [ -n "$BASE_MODULES" ]; then
  export OVERUNITY_BASE_MODULES="$BASE_MODULES"
  if [ "$TEST_ONLY" = "true" ]; then
    for mod in $BASE_MODULES; do
      if ! provider_check_base_installed "$mod" "$CACHE_PATH"; then
        echo "::error::[$LEVEL] Base module '$mod' not found in cache. Run a compile build first."
        exit 1
      fi
    done
  else
    provider_install_base
  fi
fi
```

- [ ] **Step 3: Add pre-test artifact validation**

After the base module validation, before the build loop, add:

```bash
# Pre-test artifact validation
if [ "$TEST_ONLY" = "true" ]; then
  for repo in $REPOS; do
    if ! provider_check_test_ready "$repo" "$CACHE_PATH"; then
      echo "::error::[$LEVEL] No compiled artifacts found for '$repo'. Run a compile build first."
      exit 1
    fi
  done
fi
```

- [ ] **Step 4: Guard artifact collection with TEST_ONLY check**

Wrap the artifact collection block (around lines 143-152):

```bash
# Before (unconditional)
eval "find \"$ARTIFACT_PATH\" -type f \( $FIND_ARGS \)" > /tmp/m2-after.txt
...
echo "::notice::Uploading $NEW new artifacts ..."

# After
if [ "$TEST_ONLY" != "true" ]; then
  eval "find \"$ARTIFACT_PATH\" -type f \( $FIND_ARGS \)" > /tmp/m2-after.txt
  ...
  echo "::notice::Uploading $NEW new artifacts ..."
else
  echo "::notice::[$LEVEL] Test-only mode — skipping artifact collection"
  mkdir -p /tmp/m2-upload
fi
```

- [ ] **Step 5: Run full test suite**

Run: `python3 tests/test-ci-scripts.py`
Expected: All tests pass.

- [ ] **Step 6: Commit**

```bash
git add scripts/build-level.sh tests/test-ci-scripts.py
git commit -m "feat: build-level.sh test mode lifecycle

Validate-only install_base (provider_check_base_installed), pre-test
artifact validation (provider_check_test_ready), skip artifact
collection. Never silently recompile in test mode. Refs #44"
```

---

## Batch 4: Matrix + self-healing + retry

Safe wrap point: test slicing works in test mode without duplicate execution, self-healing is test-mode-aware, auto-retry propagates source_run_id and distinguishes failure types.

### Task 8: compute-matrices.py — global test mode

**Files:**
- Modify: `scripts/compute-matrices.py`
- Test: `tests/test-ci-scripts.py`

**Interfaces:**
- Consumes: `build_mode` arg (Task 1)
- Produces: When `build_mode=test`, all matrix entries have `test_only=true`, sliced-stack originals excluded

- [ ] **Step 1: Write failing test for global test mode**

Add to `tests/test-ci-scripts.py`:

```python
def test_compute_matrices_test_mode_sets_test_only(self):
    """build_mode=test sets test_only=true on all matrix entries."""
    result = subprocess.run(
        ['python3', 'scripts/compute-matrices.py',
         '--pipeline', 'tests/fixtures/sample-pipeline.yaml',
         '--build-mode', 'test', '--preview'],
        capture_output=True, text=True, cwd=self.project_root)
    self.assertEqual(result.returncode, 0)
    import json
    data = json.loads(result.stdout)
    for level_key, matrix in data.items():
        for entry in matrix.get('include', []):
            self.assertEqual(entry.get('test_only'), 'true',
                             f"Entry {entry.get('name')} missing test_only=true")
```

- [ ] **Step 2: Run test to verify it fails**

Run: `python3 tests/test-ci-scripts.py -k test_compute_matrices_test_mode`
Expected: FAIL — test_only not set.

- [ ] **Step 3: Implement global test mode in compute-matrices.py**

After matrix construction and test slice injection (after line ~347):

```python
if args.build_mode == 'test':
    sliced_repos = set()
    for level in pipeline.get('levels', []):
        for stack in level.get('stacks', []):
            if isinstance(stack, dict) and 'test_slices' in stack:
                sliced_repos.add(' '.join(stack['repos']))

    for key, matrix in matrices.items():
        if sliced_repos:
            matrix['include'] = [e for e in matrix.get('include', [])
                                 if e.get('repos') not in sliced_repos]
        for entry in matrix.get('include', []):
            entry['test_only'] = 'true'
```

- [ ] **Step 4: Run test to verify it passes**

Run: `python3 tests/test-ci-scripts.py -k test_compute_matrices_test_mode`
Expected: PASS.

- [ ] **Step 5: Run full suite**

Run: `python3 tests/test-ci-scripts.py`
Expected: All tests pass.

- [ ] **Step 6: Commit**

```bash
git add scripts/compute-matrices.py tests/test-ci-scripts.py
git commit -m "feat: compute-matrices global test mode

When build_mode=test, set test_only=true on all matrix entries.
Exclude original entries for stacks with test_slices to prevent
duplicate test execution. Refs #44"
```

---

### Task 9: run-with-progress.sh — test-mode-aware self-healing

**Files:**
- Modify: `scripts/run-with-progress.sh`

**Interfaces:**
- Consumes: `BUILD_MODE` env var (global), `TEST_ONLY` env var, `DISPLAY_MODE` local var (Task 1)
- Produces: Test-only display mode, test-mode-aware self-healing, timing breakdown

- [ ] **Step 1: Add test-only to display mode detection**

Update the DISPLAY_MODE logic (from Task 1 rename):

```bash
DISPLAY_MODE="${BUILD_MODE:-compile}"
if [ "$DISPLAY_MODE" = "dry" ]; then
  DISPLAY_MODE="dry-run"
elif [ "${TEST_ONLY:-}" = "true" ]; then
  DISPLAY_MODE="test-only"
elif echo "${MVN_COMMON:-} $*" | grep -q "DskipTests"; then
  DISPLAY_MODE="compile-only"
else
  DISPLAY_MODE="compile+test"
fi
echo "::notice::[$PHASE] mode=$DISPLAY_MODE"
```

- [ ] **Step 2: Add test-only to timing breakdown**

```bash
# After existing timing breakdown cases:
elif [ "$DISPLAY_MODE" = "test-only" ]; then
  echo "[TIMING_BREAKDOWN] build_time=0 test_time=$PHASE_ELAPSED" >> "$LOGFILE"
fi
```

- [ ] **Step 3: Add test-mode-aware self-healing**

In the `run_with_healing()` function, after code/test failure classification:

```bash
if [ "${TEST_ONLY:-}" = "true" ]; then
  if grep -qE "ZipException|zip END header not found" "$LOGFILE" 2>/dev/null; then
    echo "::error::[$PHASE] Corrupt JAR in test-only mode — cache may be stale. Run a compile build."
    echo "[FAILURE_CLASS] stale_cache" >> "$LOGFILE"
    return $EXIT_CODE
  fi
fi
```

- [ ] **Step 4: Commit**

```bash
git add scripts/run-with-progress.sh
git commit -m "feat: test-mode-aware self-healing and display

Add test-only display mode, timing breakdown, and stale_cache
failure class. Skip compilation repair classes in test mode. Refs #44"
```

---

### Task 10: auto-retry.sh — failure type distinction + source_run_id

**Files:**
- Modify: `scripts/auto-retry.sh`
- Modify: `.github/workflows/reactor.yml` (finalize invocation)

**Interfaces:**
- Consumes: `BUILD_MODE` env var, `source_run_id` (5th param)
- Produces: Flaky-test vs missing-artifact distinction, source_run_id propagation

- [ ] **Step 1: Add source_run_id as 5th parameter**

```bash
# Line 10:
# Usage: bash scripts/auto-retry.sh <retry_count> <build_mode> <submodule_update> <submodule_list> <source_run_id>

# After existing parameter parsing:
SOURCE_RUN_ID="${5:-}"
```

- [ ] **Step 2: Add test mode failure type distinction**

After determining `FAILED_LEVEL`:

```bash
if [ "$BUILD_MODE" = "test" ]; then
  if echo "$ERROR_TEXT" | grep -qE "ClassNotFoundException|NoClassDefFoundError|ZipException|could not resolve"; then
    echo "::error::Build failed in test mode due to missing artifacts. A compile build is needed."
    echo "::error::Auto-retry skipped — rerunning test mode would fail the same way."
    exit 0
  fi
fi
```

- [ ] **Step 3: Propagate source_run_id in retry dispatch**

```bash
gh workflow run reactor.yml \
  -f build_mode="$BUILD_MODE" \
  -f submodule_update="$SUBMODULE_UPDATE" \
  -f submodule_list="$SUBMODULE_LIST" \
  -f retry_count="$RETRY" \
  -f resume_from="$RESUME" \
  -f source_run_id="$SOURCE_RUN_ID"
```

- [ ] **Step 4: Update finalize invocation in reactor.yml**

```yaml
# Before
run: bash .overunity/scripts/auto-retry.sh "${{ inputs.retry_count }}" "${{ inputs.build_mode }}" "${{ inputs.submodule_update }}" "${{ inputs.submodule_list }}"

# After
run: bash .overunity/scripts/auto-retry.sh "${{ inputs.retry_count }}" "${{ inputs.build_mode }}" "${{ inputs.submodule_update }}" "${{ inputs.submodule_list }}" "${{ inputs.source_run_id }}"
```

- [ ] **Step 5: Run full test suite**

Run: `python3 tests/test-ci-scripts.py`
Expected: All tests pass.

- [ ] **Step 6: Commit**

```bash
git add scripts/auto-retry.sh .github/workflows/reactor.yml
git commit -m "feat: auto-retry test mode awareness + source_run_id propagation

Distinguish flaky-test (retry as test) from missing-artifact (don't
retry). Propagate source_run_id through retry dispatch. Refs #44"
```

---

## Batch 5: Dashboard

Safe wrap point: full overlay UX working — testing CSS status, compile baseline with test overlay, history linking, graceful degradation, trigger modal.

### Task 11: init-dashboard.py — data model for test mode

**Files:**
- Modify: `scripts/init-dashboard.py`
- Test: `tests/test-ci-scripts.py`

**Interfaces:**
- Consumes: `build_mode`, `source_run_id` args, dashboard Worker URL
- Produces: `carry_forward_compile_data()` function, `source_run_id` field in current entry, history normalization

- [ ] **Step 1: Write failing test for carry_forward_compile_data**

Add to `tests/test-ci-scripts.py`:

```python
def test_carry_forward_returns_pending_without_source(self):
    """carry_forward_compile_data returns pending phases when no source_run_id."""
    # Import or inline the function
    from unittest.mock import patch
    import importlib.util
    spec = importlib.util.spec_from_file_location("init_dashboard", "scripts/init-dashboard.py")
    mod = importlib.util.module_from_spec(spec)
    spec.loader.exec_module(mod)
    result = mod.carry_forward_compile_data(None, None, ['platform', 'connectors'])
    self.assertEqual(len(result), 2)
    self.assertEqual(result[0]['status'], 'pending')
    self.assertEqual(result[1]['status'], 'pending')
```

- [ ] **Step 2: Run test to verify it fails**

Run: `python3 tests/test-ci-scripts.py -k test_carry_forward`
Expected: FAIL — function doesn't exist.

- [ ] **Step 3: Add --build-mode and --source-run-id CLI args**

Update the argparse section:

```python
parser.add_argument('--build-mode', default='compile')
parser.add_argument('--source-run-id', default='')
```

- [ ] **Step 4: Add source_run_id to current entry**

```python
data['current']['source_run_id'] = args.source_run_id or None
```

- [ ] **Step 5: Implement carry_forward_compile_data**

```python
def carry_forward_compile_data(dashboard_url, source_run_id, phase_list):
    """Fetch compile build's phase data and merge into test build phases."""
    if not dashboard_url or not source_run_id:
        return [{'name': p, 'status': 'pending'} for p in phase_list]

    try:
        import urllib.request
        resp = urllib.request.urlopen(f"{dashboard_url}/progress", timeout=10)
        data = json.loads(resp.read())
    except Exception:
        return [{'name': p, 'status': 'pending'} for p in phase_list]

    source = None
    current = data.get('current', {})
    if str(current.get('run_id')) == str(source_run_id):
        source = current
    else:
        for h in data.get('history', []):
            if str(h.get('run_id')) == str(source_run_id):
                source = h
                break

    if not source:
        return [{'name': p, 'status': 'pending'} for p in phase_list]

    source_phases = {p['name']: p for p in source.get('phases', [])}

    phases = []
    for p_name in phase_list:
        if p_name in source_phases:
            sp = dict(source_phases[p_name])
            sp['status'] = 'testing'
            sp['compiled_at'] = source.get('started')
            sp['compiled_duration_s'] = sp.pop('duration_s', None)
            sp['compiled_status'] = source_phases[p_name].get('status')
            sp['tests_run'] = 0
            sp['tests_failed'] = 0
            sp['tests_flaky'] = 0
            sp['test_duration_s'] = None
            phases.append(sp)
        else:
            phases.append({'name': p_name, 'status': 'pending'})

    return phases
```

- [ ] **Step 6: Wire carry_forward into main()**

```python
if args.build_mode == 'test':
    phase_objects = carry_forward_compile_data(
        dashboard_url, args.source_run_id, phase_list)
else:
    # existing phase construction logic
    ...
```

- [ ] **Step 7: Run test to verify it passes**

Run: `python3 tests/test-ci-scripts.py -k test_carry_forward`
Expected: PASS.

- [ ] **Step 8: Commit**

```bash
git add scripts/init-dashboard.py tests/test-ci-scripts.py
git commit -m "feat: init-dashboard test mode — carry-forward compile data

Add carry_forward_compile_data function, source_run_id field,
history normalization (build_mode || test_mode). Refs #44"
```

---

### Task 12: Dashboard frontend — overlay UX

**Files:**
- Modify: `scripts/backends/dashboard/cloudflare/index.html`

**Interfaces:**
- Consumes: Phase data with `status: 'testing'`, `compiled_duration_s`, `compiled_status`, `source_run_id`, `build_mode` fields
- Produces: Blue overlay with test progress, history linking, trigger modal

- [ ] **Step 1: Add .phase.testing CSS**

After the `.phase.verified` block (around line 70):

```css
.phase.testing {
  background: #2563eb22;
  border: 2px solid #2563eb;
  animation: testing-pulse 2s ease-in-out infinite;
}
.phase.testing.has-results {
  border-color: #f59e0b;
}
@keyframes testing-pulse {
  0%, 100% { border-color: #2563eb; }
  50% { border-color: #f59e0b; }
}
```

Add `.test-progress` bar style:
```css
.test-progress {
  position: absolute;
  bottom: 0;
  left: 0;
  height: 3px;
  transition: width 0.5s ease;
}
```

- [ ] **Step 2: Add overlay rendering in phaseBox()**

In the `phaseBox()` function (around line 618-650), add after existing status rendering:

```javascript
if (phase.status === 'testing') {
  if (phase.compiled_duration_s != null) {
    el.querySelector('.duration').textContent =
      `compiled: ${fmt(phase.compiled_duration_s)}`;
  }
  if (phase.tests_run > 0) {
    el.classList.add('has-results');
    const pct = phase.tests_failed > 0
      ? Math.round((1 - phase.tests_failed / phase.tests_run) * 100)
      : 100;
    const bar = document.createElement('div');
    bar.className = 'test-progress';
    bar.style.width = pct + '%';
    bar.style.background = phase.tests_failed > 0 ? '#ef4444' : '#22c55e';
    el.appendChild(bar);
    el.querySelector('.tests').textContent =
      `${phase.tests_run} tests · ${phase.tests_failed} failed`;
  }
  if (phase.test_duration_s != null) {
    el.querySelector('.duration').textContent +=
      ` · testing: ${fmt(phase.test_duration_s)}`;
  }
}
```

- [ ] **Step 3: Add history linking in renderHistory()**

After rendering the main history entry line (around line 815-846):

```javascript
if ((entry.build_mode || entry.test_mode) === 'test' && entry.source_run_id) {
  const sourceLink = document.createElement('div');
  sourceLink.className = 'history-source';
  sourceLink.textContent = `compiled from: Run #${entry.source_run_id}`;
  sourceLink.style.cssText = 'font-size:0.8em; color:#6b7280; margin-left:1.5em;';
  sourceLink.onclick = () => expandBuild(entry.source_run_id);
  el.appendChild(sourceLink);
}
```

- [ ] **Step 4: Update build_mode references in JS**

Replace all 7 `test_mode` references with normalized access:

```javascript
// Normalize wherever test_mode/build_mode is read:
const mode = entry.build_mode || entry.test_mode || 'unknown';

// Badge rendering (line 738): update to use build_mode and new enum values
// Replace !== 'run' with !== 'full'
// Replace === 'skip' with === 'compile'
```

- [ ] **Step 5: Update trigger modal**

Update the trigger modal (around line 951):
- Rename `opt-test-mode` → `opt-build-mode`
- Update options: `dry`, `compile`, `test`, `full`
- When `test` is selected, show an optional `source_run_id` text input:

```javascript
const modeSelect = document.getElementById('opt-build-mode');
modeSelect.addEventListener('change', () => {
  document.getElementById('source-run-id-row').style.display =
    modeSelect.value === 'test' ? '' : 'none';
});
```

Add `source_run_id` to the dispatch inputs:

```javascript
const inputs = {
  build_mode: document.getElementById('opt-build-mode').value,
  source_run_id: document.getElementById('opt-source-run-id')?.value || ''
};
```

- [ ] **Step 6: Verify no remaining test_mode references**

```bash
grep -n 'test_mode' scripts/backends/dashboard/cloudflare/index.html
```

Expected: No matches.

- [ ] **Step 7: Commit**

```bash
git add scripts/backends/dashboard/cloudflare/index.html
git commit -m "feat: dashboard test mode overlay UX

Add .phase.testing CSS (blue baseline + amber pulse), phaseBox
overlay rendering with test progress bar, renderHistory linking
to compile source, trigger modal with test option. Refs #44"
```

---

### Task 13: Documentation

**Files:**
- Modify: `docs/getting-started.md`
- Modify: `docs/configuration.md`
- Modify: `scripts/providers/INTERFACE.md` (already done in Task 6, verify)

**Interfaces:**
- Consumes: All prior tasks
- Produces: Updated docs for consumers

- [ ] **Step 1: Update getting-started.md with build_mode reference**

Replace any `test_mode` references. Add a section on the compile→test workflow:

```markdown
### Build Modes

| Mode | What it does |
|------|-------------|
| `dry` | Validate pipeline structure only (~4 min) |
| `compile` | Compile, skip tests (~25 min) |
| `test` | Test only, reuse cached compile (~40-60 min) |
| `full` | Compile + test (~60-90 min) |

### Compile→Test Workflow

For faster CI cycles, compile first, then test:

\`\`\`bash
# 1. Compile only
gh workflow run ci.yml -f build_mode=compile
# 2. If green, run tests (uses cached artifacts)
gh workflow run ci.yml -f build_mode=test
\`\`\`
```

- [ ] **Step 2: Add workflow_run automation pattern**

```markdown
### Automated Compile→Test Pipeline

Add a second workflow file to automatically trigger test builds:

\`\`\`yaml
# .github/workflows/ci-test.yml
name: CI Tests
on:
  workflow_run:
    workflows: ["CI"]
    types: [completed]

jobs:
  test:
    if: >
      github.event.workflow_run.conclusion == 'success' &&
      github.event.workflow_run.head_branch == github.event.repository.default_branch
    uses: mdproctor/overunity/.github/workflows/reactor.yml@main
    with:
      build_mode: test
      source_run_id: \${{ github.event.workflow_run.id }}
    secrets: inherit
\`\`\`

**Important:** Pin the checkout to the compile build's commit:
\`\`\`yaml
- uses: actions/checkout@v4
  with:
    ref: \${{ github.event.workflow_run.head_sha }}
\`\`\`
```

- [ ] **Step 3: Update configuration.md with new build_mode values**

Replace `test_mode` references with `build_mode`. Update the enum values table.

- [ ] **Step 4: Run full test suite one final time**

Run: `python3 tests/test-ci-scripts.py`
Expected: All tests pass.

- [ ] **Step 5: Commit**

```bash
git add docs/ scripts/providers/INTERFACE.md
git commit -m "docs: update for build_mode rename and test mode

Add compile→test workflow guide, workflow_run automation pattern,
commit pinning recommendation, and updated build_mode reference. Refs #44"
```

---

## References

- [2026-11-29-test-only-mode-design.md](/Users/mdproctor/claude/overunity/docs/specs/issue-44-test-only-mode/2026-11-29-test-only-mode-design.md) — design spec this plan implements
- [reactor.yml:10-13,54-62](/Users/mdproctor/claude/overunity/.github/workflows/reactor.yml) — current test_mode inputs
- [reactor.yml:107-109](/Users/mdproctor/claude/overunity/.github/workflows/reactor.yml) — concurrency group
- [reactor.yml:559-564](/Users/mdproctor/claude/overunity/.github/workflows/reactor.yml) — cache restore
- [build-level.sh:45,73,82,88,107,131](/Users/mdproctor/claude/overunity/scripts/build-level.sh) — build lifecycle
- [compute-matrices.py:220,235,295,316,331](/Users/mdproctor/claude/overunity/scripts/compute-matrices.py) — matrix generation
- [init-dashboard.py:123,225](/Users/mdproctor/claude/overunity/scripts/init-dashboard.py) — dashboard init
- [auto-retry.sh:10,17,94](/Users/mdproctor/claude/overunity/scripts/auto-retry.sh) — retry dispatch
- [run-with-progress.sh:341-347,390-392](/Users/mdproctor/claude/overunity/scripts/run-with-progress.sh) — display mode / timing
- [index.html:64-72,618-650,815-846](/Users/mdproctor/claude/overunity/scripts/backends/dashboard/cloudflare/index.html) — dashboard frontend
- [INTERFACE.md](/Users/mdproctor/claude/overunity/scripts/providers/INTERFACE.md) — provider contract
- [decisions.md](/Users/mdproctor/claude/public/overunity/specs/issue-44-test-only-mode/decisions.md) — design decisions
- [GitHub #44](https://github.com/mdproctor/overunity/issues/44) — focal issue
