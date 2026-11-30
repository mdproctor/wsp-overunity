# Build File Contract Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Focal issue:** #66 — Design build_file contract for proper consumer
integration

**Goal:** Remove all Maven-specific naming from the consumer contract
and enforce provider compliance with the build_file argument.

**Architecture:** Rename consumer-facing config keys (`pom:` →
`build-file:`, `maven_extra:` → `extra-args:`), update all 6 providers
to honour the build_file argument, replace single-function warm-cache
with two-phase init/repo interface, cascade internal naming through
orchestration scripts.

**Tech Stack:** Bash (providers, build-level.sh), Python
(compute-matrices.py, tests), YAML (reactor.yml, pipeline fixtures,
docs)

## Global Constraints

- Hard break — no backward compatibility for old key names
- Pre-release with one consumer (casehub-all)
- All files are shell scripts, Python, or YAML — not IDE-managed source
- Consumer contract (overunity.yaml + pipeline.yaml schemas) must be
  stable after this change
- Provider interface changes are also breaking (acceptable pre-release)

---

## Batch 1: Provider contract enforcement

After this batch: all providers honour the build_file argument in
build_cmd/test_cmd, warm-cache uses two-phase interface, compliance
test proves it works. INTERFACE.md updated.

### Task 1: Update providers to honour build_file argument

**Files:**
- Modify: `scripts/providers/npm/provider.sh` (lines 4-10)
- Modify: `scripts/providers/gradle/provider.sh` (lines 4-10)
- Modify: `scripts/providers/rust/provider.sh` (lines 3-6)
- Modify: `scripts/providers/dotnet/provider.sh` (lines 3-10)
- Modify: `scripts/providers/custom/provider.sh` (lines 16-23)
- Modify: `scripts/providers/maven/provider.sh` (lines 17-23)
- Test: `tests/test-ci-scripts.py`

**Interfaces:**
- Produces: All providers' `provider_build_cmd(repo, build_file)` and
  `provider_test_cmd(repo, build_file)` include the build_file path in
  their output.

- [ ] **Step 1: Write provider compliance test**

Add to `tests/test-ci-scripts.py`:

```python
@test('provider: build_cmd uses build_file argument')
def test_provider_build_cmd_uses_build_file():
    """Every provider's build_cmd must include the build_file in its output."""
    providers = {
        'maven': ('repo', 'repo/pom.xml'),
        'npm': ('repo', 'repo/package.json'),
        'gradle': ('repo', 'repo/build.gradle'),
        'rust': ('repo', 'repo/Cargo.toml'),
        'dotnet': ('repo', 'repo/MyProject.csproj'),
        'custom': ('repo', 'repo/Makefile'),
    }
    for provider_name, (repo, build_file) in providers.items():
        result = subprocess.run(
            ['bash', '-c', f'source scripts/providers/{provider_name}/provider.sh && provider_build_cmd "{repo}" "{build_file}"'],
            capture_output=True, text=True, cwd=str(ROOT)
        )
        cmd = result.stdout.strip()
        assert build_file in cmd, (
            f'{provider_name}: provider_build_cmd("{repo}", "{build_file}") '
            f'returned "{cmd}" which does not contain "{build_file}"'
        )

@test('provider: test_cmd uses build_file argument')
def test_provider_test_cmd_uses_build_file():
    """Every provider's test_cmd must include the build_file in its output."""
    providers = {
        'maven': ('repo', 'repo/pom.xml'),
        'npm': ('repo', 'repo/package.json'),
        'gradle': ('repo', 'repo/build.gradle'),
        'rust': ('repo', 'repo/Cargo.toml'),
        'dotnet': ('repo', 'repo/MyProject.csproj'),
        'custom': ('repo', 'repo/Makefile'),
    }
    for provider_name, (repo, build_file) in providers.items():
        result = subprocess.run(
            ['bash', '-c', f'source scripts/providers/{provider_name}/provider.sh && provider_test_cmd "{repo}" "{build_file}"'],
            capture_output=True, text=True, cwd=str(ROOT)
        )
        cmd = result.stdout.strip()
        assert build_file in cmd, (
            f'{provider_name}: provider_test_cmd("{repo}", "{build_file}") '
            f'returned "{cmd}" which does not contain "{build_file}"'
        )
```

- [ ] **Step 2: Run tests to verify they fail for non-compliant providers**

Run: `python3 tests/test-ci-scripts.py -k provider`

Expected: FAIL for npm, gradle, rust, dotnet (they ignore build_file).
Maven should pass (already uses build_file). Custom may fail depending
on placeholder support.

- [ ] **Step 3: Fix npm provider**

In `scripts/providers/npm/provider.sh`, replace:

```bash
provider_build_cmd() {
  local repo="$1"
  echo "npm run build --prefix $repo"
}

provider_test_cmd() {
  local repo="$1"
  echo "npm test --prefix $repo"
}
```

with:

```bash
provider_build_cmd() {
  local repo="$1"
  local build_file="${2:-$repo/package.json}"
  echo "npm run build --prefix $(dirname "$build_file")"
}

provider_test_cmd() {
  local repo="$1"
  local build_file="${2:-$repo/package.json}"
  echo "npm test --prefix $(dirname "$build_file")"
}
```

- [ ] **Step 4: Fix gradle provider**

In `scripts/providers/gradle/provider.sh`, replace:

```bash
provider_build_cmd() {
  local repo="$1"
  echo "gradle -p $repo build"
}

provider_test_cmd() {
  local repo="$1"
  echo "gradle -p $repo test"
}
```

with:

```bash
provider_build_cmd() {
  local repo="$1"
  local build_file="${2:-$repo/build.gradle}"
  echo "gradle -b $build_file build"
}

provider_test_cmd() {
  local repo="$1"
  local build_file="${2:-$repo/build.gradle}"
  echo "gradle -b $build_file test"
}
```

- [ ] **Step 5: Fix rust provider**

In `scripts/providers/rust/provider.sh`, replace:

```bash
provider_build_cmd() {
  local repo="$1"
  echo "cargo build --manifest-path $repo/Cargo.toml"
}

provider_test_cmd() {
  local repo="$1"
  echo "cargo test --manifest-path $repo/Cargo.toml"
}
```

with:

```bash
provider_build_cmd() {
  local repo="$1"
  local build_file="${2:-$repo/Cargo.toml}"
  echo "cargo build --manifest-path $build_file"
}

provider_test_cmd() {
  local repo="$1"
  local build_file="${2:-$repo/Cargo.toml}"
  echo "cargo test --manifest-path $build_file"
}
```

- [ ] **Step 6: Fix dotnet provider**

In `scripts/providers/dotnet/provider.sh`, update `provider_build_cmd`
and `provider_test_cmd` to use the build_file argument. Also change
`provider_build_file()` from `*.csproj` (glob) to a conventional
sentinel that the build/test commands resolve:

```bash
provider_build_cmd() {
  local repo="$1"
  local build_file="${2:-}"
  if [ -n "$build_file" ] && [ "$build_file" != "$repo/*.csproj" ]; then
    echo "dotnet build $build_file"
  else
    echo "dotnet build $repo"
  fi
}

provider_test_cmd() {
  local repo="$1"
  local build_file="${2:-}"
  if [ -n "$build_file" ] && [ "$build_file" != "$repo/*.csproj" ]; then
    echo "dotnet test $build_file"
  else
    echo "dotnet test $repo"
  fi
}
```

For the compliance test, dotnet will receive
`repo/MyProject.csproj` — a specific file, not a glob — so it should
include it in the output. The glob fallback handles the default case
where no override is specified.

- [ ] **Step 7: Fix custom provider**

In `scripts/providers/custom/provider.sh`, add `{build_file}`
placeholder support alongside existing `{repo}`:

```bash
provider_build_cmd() {
  local repo="$1"
  local build_file="${2:-$repo/Makefile}"
  local cmd="${OVERUNITY_CUSTOM_BUILD_CMD:-make -f {build_file}}"
  cmd="${cmd//\{repo\}/$repo}"
  echo "${cmd//\{build_file\}/$build_file}"
}

provider_test_cmd() {
  local repo="$1"
  local build_file="${2:-$repo/Makefile}"
  local cmd="${OVERUNITY_CUSTOM_TEST_CMD:-make -f {build_file} test}"
  cmd="${cmd//\{repo\}/$repo}"
  echo "${cmd//\{build_file\}/$build_file}"
}
```

- [ ] **Step 8: Confirm maven provider already complies**

Verify that `scripts/providers/maven/provider.sh` already uses the
build_file arg. Current code:

```bash
provider_build_cmd() {
  local repo="$1"
  local pom="${2:-$repo/pom.xml}"
  echo "mvn install -fae -T 1C -f $pom"
}
```

This already works. No change needed.

- [ ] **Step 9: Run compliance tests to verify all pass**

Run: `python3 tests/test-ci-scripts.py -k provider`

Expected: ALL PASS. Every provider's build_cmd and test_cmd now include
the build_file in their output.

- [ ] **Step 10: Commit**

```bash
git add scripts/providers/ tests/test-ci-scripts.py
git commit -m "feat: enforce build_file argument in all providers (#66)

All providers now honour the build_file argument in provider_build_cmd
and provider_test_cmd. Build-file overrides from pipeline.yaml work
across all providers, not just Maven.

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

### Task 2: Two-phase warm-cache interface

**Files:**
- Modify: `scripts/providers/maven/provider.sh` (lines 93-99)
- Modify: `scripts/providers/npm/provider.sh` (lines 118-125)
- Modify: `scripts/providers/gradle/provider.sh` (lines 133-140)
- Modify: `scripts/providers/rust/provider.sh`
- Modify: `scripts/providers/dotnet/provider.sh`
- Modify: `scripts/providers/custom/provider.sh` (lines 90-92)
- Modify: `scripts/providers/INTERFACE.md`
- Test: `tests/test-ci-scripts.py`

**Interfaces:**
- Produces: `provider_warm_cache_init()` (no args, returns single
  command or empty) and `provider_warm_cache_repo(repo, build_file)`
  (returns single command or empty) in every provider.
- Removes: `provider_warm_cache_cmd()` from every provider.

- [ ] **Step 1: Write test for two-phase warm-cache interface**

Add to `tests/test-ci-scripts.py`:

```python
@test('provider: warm_cache_init and warm_cache_repo exist')
def test_provider_warm_cache_two_phase():
    """Every provider must implement warm_cache_init and warm_cache_repo."""
    for provider_name in ['maven', 'npm', 'gradle', 'rust', 'dotnet', 'custom']:
        for func in ['provider_warm_cache_init', 'provider_warm_cache_repo']:
            result = subprocess.run(
                ['bash', '-c', f'source scripts/providers/{provider_name}/provider.sh && type {func}'],
                capture_output=True, text=True, cwd=str(ROOT)
            )
            assert result.returncode == 0, (
                f'{provider_name}: {func} not defined'
            )

@test('provider: warm_cache_cmd removed')
def test_provider_warm_cache_cmd_removed():
    """The old provider_warm_cache_cmd should not exist in any provider."""
    for provider_name in ['maven', 'npm', 'gradle', 'rust', 'dotnet', 'custom']:
        result = subprocess.run(
            ['bash', '-c', f'source scripts/providers/{provider_name}/provider.sh && type provider_warm_cache_cmd'],
            capture_output=True, text=True, cwd=str(ROOT)
        )
        assert result.returncode != 0, (
            f'{provider_name}: provider_warm_cache_cmd still exists — should be removed'
        )
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `python3 tests/test-ci-scripts.py -k warm_cache`

Expected: FAIL — `warm_cache_init` and `warm_cache_repo` don't exist
yet, `warm_cache_cmd` still exists.

- [ ] **Step 3: Update maven provider warm-cache**

Replace `provider_warm_cache_cmd` in
`scripts/providers/maven/provider.sh` with:

```bash
provider_warm_cache_init() {
  local base_modules="${OVERUNITY_BASE_MODULES:-}"
  local first_base
  first_base=$(echo "$base_modules" | awk '{print $1}')
  if [ -z "$first_base" ] || [ ! -f "$first_base/pom.xml" ]; then
    echo ""
    return
  fi
  echo "mvn dependency:go-offline dependency:resolve-plugins -f $first_base/pom.xml --batch-mode -ntp -q"
}

provider_warm_cache_repo() {
  local repo="$1"
  local build_file="${2:-$repo/pom.xml}"
  echo "mvn dependency:go-offline -f $build_file --batch-mode -ntp -q"
}
```

Note: the surefire pre-resolution (5-line multi-command output from the
old function) moves into `provider_warm_cache_init`. Since GitHub
Actions truncates multi-line output, this function returns a single
command. The surefire resolution is a separate concern — it can be run
as an additional step in reactor.yml's warm-cache init block if needed,
or folded into the base module install. For now, the core warm-cache
(dependency:go-offline) is what matters.

- [ ] **Step 4: Update npm provider warm-cache**

Replace `provider_warm_cache_cmd` in
`scripts/providers/npm/provider.sh` with:

```bash
provider_warm_cache_init() {
  echo ""
}

provider_warm_cache_repo() {
  local repo="$1"
  local build_file="${2:-$repo/package.json}"
  echo "npm ci --prefix $(dirname "$build_file")"
}
```

- [ ] **Step 5: Update gradle provider warm-cache**

Replace `provider_warm_cache_cmd` in
`scripts/providers/gradle/provider.sh` with:

```bash
provider_warm_cache_init() {
  echo ""
}

provider_warm_cache_repo() {
  local repo="$1"
  local build_file="${2:-$repo/build.gradle}"
  echo "gradle -b $build_file dependencies --quiet"
}
```

- [ ] **Step 6: Update rust provider warm-cache**

Replace `provider_warm_cache_cmd` with:

```bash
provider_warm_cache_init() {
  echo ""
}

provider_warm_cache_repo() {
  local repo="$1"
  local build_file="${2:-$repo/Cargo.toml}"
  echo "cargo fetch --manifest-path $build_file"
}
```

- [ ] **Step 7: Update dotnet provider warm-cache**

Replace `provider_warm_cache_cmd` with:

```bash
provider_warm_cache_init() {
  echo ""
}

provider_warm_cache_repo() {
  local repo="$1"
  local build_file="${2:-}"
  if [ -n "$build_file" ] && [ "$build_file" != "$repo/*.csproj" ]; then
    echo "dotnet restore $build_file"
  else
    echo "dotnet restore $repo"
  fi
}
```

- [ ] **Step 8: Update custom provider warm-cache**

Replace `provider_warm_cache_cmd` with:

```bash
provider_warm_cache_init() {
  echo ""
}

provider_warm_cache_repo() {
  local repo="$1"
  local build_file="${2:-}"
  echo "${OVERUNITY_CUSTOM_WARM_CACHE_CMD:-}"
}
```

- [ ] **Step 9: Update INTERFACE.md**

In `scripts/providers/INTERFACE.md`, in the Required Functions table:

Remove the row for `provider_warm_cache_cmd`.

Add two new rows:

```
| `provider_warm_cache_init` | — | Command string | One-time global warm-cache setup (called once before per-repo loop) |
| `provider_warm_cache_repo` | `repo` `build_file` | Command string | Per-repo warm-cache command. Provider returns the full command with all tool-specific flags. |
```

Add a note after the table:

```markdown
### Build file argument contract

`build_file` is a full path (e.g. `repo/pom.xml`, not just `pom.xml`).
It is resolved by the orchestration layer — the provider receives either
the default path (`$repo/<provider_build_file output>`) or an override
from the consumer's pipeline.yaml or overunity.yaml.

**Providers MUST include `build_file` in the returned command string.**
Build-file overrides depend on this. A provider that ignores the
argument breaks the override mechanism for its consumers.
```

- [ ] **Step 10: Update the existing warm-cache test reference**

In `tests/test-ci-scripts.py`, find the test at line 517 that checks
for `provider_warm_cache_cmd` and update it to check for
`provider_warm_cache_init` and `provider_warm_cache_repo` instead.

- [ ] **Step 11: Run all tests**

Run: `python3 tests/test-ci-scripts.py`

Expected: ALL PASS.

- [ ] **Step 12: Commit**

```bash
git add scripts/providers/ tests/test-ci-scripts.py
git commit -m "feat: two-phase warm-cache interface — init + per-repo (#66)

Replace provider_warm_cache_cmd() (broken for non-Maven, multi-line
truncation) with provider_warm_cache_init() and
provider_warm_cache_repo(repo, build_file). Each returns a single
command. Orchestration calls init once, then loops repos.

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

---

## Batch 2: Orchestration renames

After this batch: build-level.sh, compute-matrices.py, and reactor.yml
all use provider-agnostic naming. Test suite passes with updated
fixtures.

### Task 3: Rename build-level.sh internals

**Files:**
- Modify: `scripts/build-level.sh` (arg parsing, variables, exports)

**Interfaces:**
- Consumes: Provider functions from Task 1-2 (unchanged signatures).
- Produces: `--build-file-overrides` CLI arg (replaces
  `--pom-overrides`). Exports `BUILD_FLAGS` and `BUILD_ARGS` (replaces
  `MVN_COMMON` and `MAVEN_ARGS`).

- [ ] **Step 1: Rename in build-level.sh**

In `scripts/build-level.sh`:

1. Arg parser (line 50): `--pom-overrides)` → `--build-file-overrides)`
   and `POM_OVERRIDES="$2"` → `BUILD_FILE_OVERRIDES="$2"`

2. Default (line 57): `POM_OVERRIDES="${POM_OVERRIDES:-{}}"` →
   `BUILD_FILE_OVERRIDES="${BUILD_FILE_OVERRIDES:-{}}"`

3. Exports (lines 66-68): Replace:
   ```bash
   export MVN_COMMON="$BUILD_FLAGS"
   export MAVEN_ARGS="$BUILD_ARGS"
   ```
   with:
   ```bash
   export BUILD_FLAGS="$BUILD_FLAGS"
   export BUILD_ARGS="$BUILD_ARGS"
   ```
   Wait — `BUILD_FLAGS` is already set from the `--build-flags` arg.
   The export just makes it available to child processes. The variable
   names don't change — but the EXPORT names do. Currently the script
   exports `MVN_COMMON` and `MAVEN_ARGS` which are read by the
   provider's direct-invocation mode and by `run-with-progress.sh`.

   Check if anything reads `MVN_COMMON` or `MAVEN_ARGS`:

   ```bash
   grep -rn 'MVN_COMMON\|MAVEN_ARGS' scripts/
   ```

   If only `build-level.sh` and `providers/maven/provider.sh` (direct
   invocation mode) reference them, rename to generic names. The direct
   invocation mode in maven provider.sh reads `$GITHUB_OUTPUT` not env
   vars, so the export names are for child processes (run-with-progress,
   provider functions).

   Replace:
   ```bash
   export MVN_COMMON="$BUILD_FLAGS"
   export MAVEN_ARGS="$BUILD_ARGS"
   ```
   with:
   ```bash
   export OVERUNITY_BUILD_FLAGS="$BUILD_FLAGS"
   export OVERUNITY_BUILD_EXTRA="$BUILD_ARGS"
   ```

4. Build loop (line 147): `POM_OVERRIDES` → `BUILD_FILE_OVERRIDES`

5. Build command (line 164): The line currently passes
   `$MVN_COMMON $MAVEN_ARGS` to `run-with-progress.sh`. Replace with
   `$OVERUNITY_BUILD_FLAGS $OVERUNITY_BUILD_EXTRA`.

6. Usage comment at top: update `--pom-overrides` → `--build-file-overrides`

- [ ] **Step 2: Check for MVN_COMMON / MAVEN_ARGS references elsewhere**

Run: `grep -rn 'MVN_COMMON\|MAVEN_ARGS' scripts/ .github/`

If `run-with-progress.sh` or other scripts read these env vars, update
those references too.

- [ ] **Step 3: Run test suite**

Run: `python3 tests/test-ci-scripts.py`

Expected: PASS (build-level.sh is not directly tested by the Python
suite — it's integration-tested via CI).

- [ ] **Step 4: Commit**

```bash
git add scripts/build-level.sh
git commit -m "refactor: rename Maven-specific vars in build-level.sh (#66)

--pom-overrides → --build-file-overrides
MVN_COMMON → OVERUNITY_BUILD_FLAGS
MAVEN_ARGS → OVERUNITY_BUILD_EXTRA

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

### Task 4: Update compute-matrices.py and test fixture

**Files:**
- Modify: `scripts/compute-matrices.py` (lines 155-193, 248-281)
- Modify: `tests/fixtures/sample-pipeline.yaml` (lines 48-49, 87-89)
- Modify: `tests/test-ci-scripts.py` (lines referencing
  `pom_overrides`, `maven_extra`)

**Interfaces:**
- Consumes: pipeline.yaml with `build-file:` and `extra-args:` keys.
- Produces: Matrix JSON with `build_file_overrides` and `extra_args`
  keys (replacing `pom_overrides` and `maven_extra`).

- [ ] **Step 1: Update test fixture**

In `tests/fixtures/sample-pipeline.yaml`:

Replace `pom:` with `build-file:` (line 87-88):
```yaml
    build-file:
      drafthouse: drafthouse/server/pom.xml
```

Replace `maven_extra:` with `extra-args:` (lines 48-49):
```yaml
    extra-args:
      qhorus: "-pl api -am"
```

Also replace the `maven_extra:` on line 86:
```yaml
    extra-args:
      mosaic: "-pl !npm-packages"
```

And the comment on line 17:
```
# pom:    override POM path for a repo (default: $repo/pom.xml)
```
→
```
# build-file: override build file path for a repo (default: $repo/<provider_build_file>)
```

And the comment on line 17 for maven_extra:
```
# maven_extra: per-repo extra Maven args (e.g. "-pl !npm-packages")
```
→
```
# extra-args: per-repo extra build args (e.g. "-pl !npm-packages")
```

- [ ] **Step 2: Update compute-matrices.py**

In `scripts/compute-matrices.py`:

1. `build_matrix` function (line 155):
   `pom_overrides = level.get('pom', {})` →
   `build_file_overrides = level.get('build-file', {})`

2. All references to `pom_overrides` in `build_matrix` → `build_file_overrides`

3. Matrix key (lines 174, 193):
   `entry['pom_overrides']` → `entry['build_file_overrides']`

4. `maven_extra` references (lines 156, 167, 184, 186):
   `maven_extra = level.get('maven_extra', {})` →
   `extra_args = level.get('extra-args', {})`
   `entry['maven_extra']` → `entry['extra_args']`

5. Test-slice section (lines 248-281):
   `pom_overrides = level.get('pom', {})` →
   `build_file_overrides = level.get('build-file', {})`
   `pom_overrides.get(...)` → `build_file_overrides.get(...)`
   `entry['pom_overrides']` → `entry['build_file_overrides']`

6. Hardcoded fallback (line 249):
   `pom = pom_overrides.get(repos[0], repos[0] + '/pom.xml')` →
   Add `--build-file` CLI arg to compute-matrices.py. Use it as
   default: `bf = build_file_overrides.get(repos[0], repos[0] + '/' + args.build_file)`
   Default value for the arg: `pom.xml` (backward compat for the
   script's standalone use).

7. `get_repo_modules` function (line 25-29): This function hardcodes
   `pom.xml` for parsing modules. Add `build_file` parameter with
   `pom.xml` default — only Maven repos have parseable module lists,
   so the default is fine.

- [ ] **Step 3: Update test references in test-ci-scripts.py**

In `tests/test-ci-scripts.py`:

1. Test at line 159: `'maven_extra'` → `'extra_args'` in the bad-names
   list. Actually — this test checks that raw pipeline dict keys don't
   leak into matrix entries. The key name changes from `maven_extra` to
   `extra-args` in pipeline.yaml, but the matrix key becomes
   `extra_args`. So the bad-name check for pipeline-level keys should
   use the new config key `extra-args`. Read the test carefully to
   understand what it checks before modifying.

2. Test at line 690: same pattern — update the bad-names list.

3. Test at line 716 (`cross: level jobs pass build-extra`): Update
   references from `maven_extra` to `extra-args` throughout. The test
   reads pipeline.yaml keys, so `level.get('maven_extra')` →
   `level.get('extra-args')`. Update assertion messages.

4. Test at line 739 (`cross: level jobs pass pom-overrides`): Rename
   test to reference `build-file-overrides`. Update
   `level.get('pom', {})` → `level.get('build-file', {})`.
   Update string checks from `pom-overrides` / `pom_overrides` to
   `build-file-overrides` / `build_file_overrides`.

5. Test-slice tests (lines 1197, 1294, 1325, 1345, 1368): These read
   `e['maven_extra']` from matrix entries. Change to `e['extra_args']`.

- [ ] **Step 4: Run test suite**

Run: `python3 tests/test-ci-scripts.py`

Expected: ALL PASS.

- [ ] **Step 5: Commit**

```bash
git add scripts/compute-matrices.py tests/fixtures/sample-pipeline.yaml tests/test-ci-scripts.py
git commit -m "refactor: rename pom→build-file, maven_extra→extra-args in matrices (#66)

Consumer config keys: pom: → build-file:, maven_extra: → extra-args:
Matrix keys: pom_overrides → build_file_overrides, maven_extra → extra_args
compute-matrices.py gains --build-file arg for provider-agnostic default.

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

### Task 5: Update reactor.yml

**Files:**
- Modify: `.github/workflows/reactor.yml`

**Interfaces:**
- Consumes: Matrix keys `build_file_overrides` and `extra_args` from
  Task 4. Provider functions `provider_warm_cache_init` and
  `provider_warm_cache_repo` from Task 2. `--build-file-overrides` arg
  from Task 3.

- [ ] **Step 1: Update warm-cache job**

In `.github/workflows/reactor.yml`, find the warm-cache job's
"Verify and complete dependencies" step (around line 252-275).

Replace the Maven-specific warm-cache code:
```bash
WARM_CMD="${{ steps.provider.outputs.warm_cmd }}"
BUILD_FILE="${{ steps.provider.outputs.build_file }}"
...
if [ -n "$FIRST_BASE" ] && [ -n "$WARM_CMD" ] && [ -f "$FIRST_BASE/$BUILD_FILE" ]; then
  $WARM_CMD -f "$FIRST_BASE/$BUILD_FILE" --batch-mode -ntp 2>/dev/null || true
fi
for repo in ...; do
  if [ -f "$repo/$BUILD_FILE" ]; then
    ( $WARM_CMD -f "$repo/$BUILD_FILE" --batch-mode -ntp -q 2>/dev/null || true; echo "  ✓ $repo" ) &
  fi
done
```

with:
```bash
BUILD_FILE="${{ steps.provider.outputs.build_file }}"
PIPELINE="${{ needs.read-config.outputs.pipeline-path }}"
INIT_CMD=$(provider_warm_cache_init)
if [ -n "$INIT_CMD" ]; then
  eval "$INIT_CMD" 2>/dev/null || true
fi
for repo in $(python3 -c "import yaml;_p=yaml.safe_load(open('$PIPELINE'));print(' '.join(sorted(set(r for _l in _p['levels'] for r in (_l.get('repos') or [n for _s in _l['stacks'] for n in (_s['repos'] if isinstance(_s,dict) else _s)])))))"); do
  if [ -f "$repo/$BUILD_FILE" ]; then
    WARM_CMD=$(provider_warm_cache_repo "$repo" "$repo/$BUILD_FILE")
    if [ -n "$WARM_CMD" ]; then
      ( eval "$WARM_CMD" 2>/dev/null || true; echo "  ✓ $repo" ) &
    fi
  fi
done
wait
```

Also remove the `warm_cmd` output from the "Resolve provider" step
(line 240) — it's no longer needed as a step output.

- [ ] **Step 2: Update config job warm-cache**

Find the config job's "Base: build" step (around line 534-548).
The current code:
```bash
BUILD_FILE=$(provider_build_file)
if [ -n "$LAST_BASE" ] && [ -f "$LAST_BASE/$BUILD_FILE" ]; then
  BUILD_CMD=$(provider_build_cmd "$LAST_BASE" "$LAST_BASE/$BUILD_FILE")
```

This already uses `provider_build_file` and passes it to
`provider_build_cmd` correctly. No change needed here — this is
the base module build, not warm-cache.

- [ ] **Step 3: Rename matrix references in all level jobs**

In every build-level.sh invocation (L1-L7), replace:
- `--pom-overrides '${{ matrix.pom_overrides || '{}' }}'` →
  `--build-file-overrides '${{ matrix.build_file_overrides || '{}' }}'`

There are 7 occurrences (lines 654, 737, 820, 903, 986, 1069, 1152).

Also in each level job's matrix reference, if any step uses
`matrix.maven_extra`, replace with `matrix.extra_args`. Check each
level job — the build-level.sh invocation already passes
`--build-extra "${{ matrix.maven_extra || '' }}"`. Rename to
`--build-extra "${{ matrix.extra_args || '' }}"`.

- [ ] **Step 4: Update the warm-cache test reference**

In `tests/test-ci-scripts.py`, find any test that checks reactor.yml
for `warm_cmd` in step outputs (around line 517). Update to check for
`provider_warm_cache_init` and `provider_warm_cache_repo` patterns
instead.

- [ ] **Step 5: Run test suite**

Run: `python3 tests/test-ci-scripts.py`

Expected: ALL PASS.

- [ ] **Step 6: Commit**

```bash
git add .github/workflows/reactor.yml tests/test-ci-scripts.py
git commit -m "refactor: provider-agnostic warm-cache and matrix refs in reactor.yml (#66)

Warm-cache: provider_warm_cache_init + provider_warm_cache_repo replaces
inline Maven flags. Matrix: pom_overrides → build_file_overrides,
maven_extra → extra_args in all level jobs (L1-L7).

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

---

## Batch 3: Documentation and consumer migration

After this batch: all docs reflect the new naming, casehub-all's
pipeline.yaml is updated. The contract is stable.

### Task 6: Update documentation

**Files:**
- Modify: `docs/configuration.md`
- Modify: `docs/pipeline-format.md`
- Modify: `docs/providers.md`

**Interfaces:**
- None (documentation only).

- [ ] **Step 1: Update docs/configuration.md**

In the `### overrides` section, rename `pom` to `build-file`:

```markdown
| Key | Type | Description |
|-----|------|-------------|
| `build-file` | string | Override build file path |
| `skip_tests` | boolean | Skip tests for this repo |
| `timeout` | integer | Build timeout in minutes (default: 30) |
```

Update the example:
```yaml
overrides:
  legacy-service:
    build-file: server/pom.xml
    skip_tests: true
    timeout: 60
```

- [ ] **Step 2: Update docs/pipeline-format.md**

1. Level properties table: `pom` → `build-file`
2. Example: `pom:` → `build-file:`
3. Comment: update `pom_overrides` → `build_file_overrides`
4. `maven_extra` → `extra-args` throughout

- [ ] **Step 3: Update docs/providers.md**

If it references `pom.xml` as "Build file", update to note this is the
provider default and that overrides apply via `build-file:` in
pipeline.yaml.

- [ ] **Step 4: Commit**

```bash
git add docs/
git commit -m "docs: rename pom→build-file, maven_extra→extra-args in reference docs (#66)

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

### Task 7: Migrate casehub-all

**Files:**
- Modify: `/Users/mdproctor/claude/casehub/casehub-all/docs/pipeline.yaml`
  (lines 16, 87-89)

**Interfaces:**
- None (consumer config only).

- [ ] **Step 1: Check casehub-all's current config**

Read the pipeline.yaml to identify all `pom:` and `maven_extra:` keys.

- [ ] **Step 2: Rename in casehub-all pipeline.yaml**

```
pom:         → build-file:
maven_extra: → extra-args:
```

Also update any comments referencing the old names.

- [ ] **Step 3: Check casehub-all's overunity.yaml for pom overrides**

```bash
grep -n 'pom' /Users/mdproctor/claude/casehub/casehub-all/overunity.yaml
```

If any `pom:` keys exist in the overrides section, rename to
`build-file:`.

- [ ] **Step 4: Commit in casehub-all**

```bash
git -C /Users/mdproctor/claude/casehub/casehub-all add docs/pipeline.yaml overunity.yaml
git -C /Users/mdproctor/claude/casehub/casehub-all commit -m "refactor: rename pom→build-file, maven_extra→extra-args for overunity contract (#66)

Overunity consumer contract change: provider-agnostic config key naming.

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

- [ ] **Step 5: Run overunity test suite one final time**

Run: `python3 tests/test-ci-scripts.py`

Expected: ALL PASS.

- [ ] **Step 6: Update HANDOFF.md for casehub-all workspace**

Record the casehub-all commit in
`/Users/mdproctor/claude/public/casehub/work/HANDOFF.md`.

---

## References

- [2026-11-30-build-file-contract-design.md] — design spec this plan implements
- [scripts/build-level.sh] — build lifecycle, build file resolution
- [scripts/compute-matrices.py] — matrix generation
- [.github/workflows/reactor.yml] — reusable workflow
- [scripts/providers/INTERFACE.md] — provider function contract
- [scripts/providers/maven/provider.sh] — reference provider
- [scripts/providers/npm/provider.sh] — non-compliant provider
- [scripts/providers/gradle/provider.sh] — non-compliant provider
- [scripts/providers/rust/provider.sh] — non-compliant provider
- [scripts/providers/dotnet/provider.sh] — wildcard edge case
- [scripts/providers/custom/provider.sh] — template-based provider
- [tests/test-ci-scripts.py] — regression test suite
- [tests/fixtures/sample-pipeline.yaml] — test fixture
- [docs/configuration.md] — consumer config reference
- [docs/pipeline-format.md] — pipeline format reference
- [GitHub #66] — focal issue
- [GitHub #6] — predecessor (Maven fallback removal)
