# Generics Audit Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Focal issue:** #2 — Generics audit: casehub leakage and Maven hardcoding
**Issue group:** #2

**Goal:** Remove all Maven-specific logic from orchestration scripts into
provider SPI functions, eliminate `.m2/repository` fallbacks, and clean up
casehub cosmetics — making overunity fully provider-agnostic.

**Architecture:** Add 4 optional SPI functions (discover_modules,
module_graph, generate_slice_file, verify_artifacts) to the provider
interface. Extract Maven implementations from generate-slices.py,
compute-matrices.py, and verify-artifacts.sh into maven/provider.sh.
Refactor orchestration scripts to call provider functions via subprocess.

**Tech Stack:** Bash (providers), Python (orchestration scripts), YAML
(INTERFACE.md, docs)

## Global Constraints

- All 97 existing tests must continue passing after every batch
- Provider functions are shell functions in `provider.sh` (consistent
  with existing SPI)
- Python orchestration scripts call provider functions via
  `bash -c 'source "$PROVIDER_SH" && ...'` subprocess
- `OVERUNITY_BUILD_PROVIDER` env var must be set for scripts that call
  provider functions (already set by reactor.yml via read-config)
- New functions are optional — providers that don't implement them
  return empty/success

## Spec Refinement

**`provider_module_deps` → `provider_module_graph`**: During planning,
analysis of `build_dependency_graph()` in generate-slices.py revealed
that the per-module `provider_module_deps(module_dir, group_id)` design
requires N+1 subprocess calls and an artifact-to-directory mapping in
the orchestration layer. Replaced with `provider_module_graph(repo_dir,
group_id)` which returns the full dependency graph in one call, using
directory names (not artifact names). This keeps the orchestration layer
fully provider-agnostic — it never touches artifact IDs.

---

## Batch 1: Maven Provider — New SPI Functions

### Task 1: provider_discover_modules and provider_module_graph

**Files:**
- Modify: `scripts/providers/maven/provider.sh` — add two functions
- Test: `tests/test-ci-scripts.py` — add tests

**Interfaces:**
- Produces: `provider_discover_modules(repo_dir)` → one module dir name
  per line on stdout. `provider_module_graph(repo_dir, group_id)` → one
  `module_dir\tdep_dir1,dep_dir2,...` line per module on stdout.

- [ ] **Step 1: Write failing test for provider_discover_modules**

Add to `tests/test-ci-scripts.py` after the existing provider compliance
tests (around line 1980):

```python
@test('provider-maven: provider_discover_modules lists modules from pom.xml')
def _():
    with tempfile.TemporaryDirectory() as tmpdir:
        make_temp_repo(tmpdir, 'myrepo', [
            {'name': 'api', 'has_tests': True},
            {'name': 'core', 'has_tests': True},
            {'name': 'web', 'has_tests': False},
        ])
        result = subprocess.run(
            ['bash', '-c',
             f'source {REPO_ROOT}/scripts/providers/maven/provider.sh && '
             f'provider_discover_modules "{tmpdir}/myrepo"'],
            capture_output=True, text=True)
        modules = [m for m in result.stdout.strip().split('\n') if m]
        assert set(modules) == {'api', 'core', 'web'}, f'expected 3 modules, got {modules}'
```

- [ ] **Step 2: Write failing test for provider_module_graph**

```python
@test('provider-maven: provider_module_graph returns directory-based dep graph')
def _():
    with tempfile.TemporaryDirectory() as tmpdir:
        make_temp_repo(tmpdir, 'myrepo', [
            {'name': 'api', 'has_tests': True, 'deps': ['example-myrepo-core']},
            {'name': 'core', 'has_tests': True},
            {'name': 'web', 'has_tests': True, 'deps': ['example-myrepo-api', 'example-myrepo-core']},
        ])
        result = subprocess.run(
            ['bash', '-c',
             f'source {REPO_ROOT}/scripts/providers/maven/provider.sh && '
             f'provider_module_graph "{tmpdir}/myrepo" "io.example"'],
            capture_output=True, text=True)
        graph = {}
        for line in result.stdout.strip().split('\n'):
            if not line:
                continue
            parts = line.split('\t')
            mod = parts[0]
            deps = parts[1].split(',') if len(parts) > 1 and parts[1] else []
            graph[mod] = set(deps)
        assert graph.get('api') == {'core'}, f'api should depend on core, got {graph.get("api")}'
        assert graph.get('core') == set(), f'core should have no deps, got {graph.get("core")}'
        assert graph.get('web') == {'api', 'core'}, f'web should depend on api+core, got {graph.get("web")}'


@test('provider-maven: provider_module_graph with empty group_id returns empty')
def _():
    with tempfile.TemporaryDirectory() as tmpdir:
        make_temp_repo(tmpdir, 'myrepo', [
            {'name': 'api', 'has_tests': True, 'deps': ['example-myrepo-core']},
            {'name': 'core', 'has_tests': True},
        ])
        result = subprocess.run(
            ['bash', '-c',
             f'source {REPO_ROOT}/scripts/providers/maven/provider.sh && '
             f'provider_module_graph "{tmpdir}/myrepo" ""'],
            capture_output=True, text=True)
        for line in result.stdout.strip().split('\n'):
            if not line:
                continue
            parts = line.split('\t')
            deps = parts[1] if len(parts) > 1 else ''
            assert deps == '', f'empty group_id should have no deps, got {deps}'
```

- [ ] **Step 3: Run tests to verify they fail**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep 'provider-maven: provider_'`
Expected: FAIL — functions not defined

- [ ] **Step 4: Implement provider_discover_modules in maven/provider.sh**

Add after `provider_publish_metadata` (before the direct invocation block
at line 386):

```bash
provider_discover_modules() {
  local repo_dir="$1"
  python3 -c "
import xml.etree.ElementTree as ET, os
ns = {'m': 'http://maven.apache.org/POM/4.0.0'}
pom = os.path.join('$repo_dir', 'pom.xml')
if not os.path.isfile(pom):
    exit(0)
tree = ET.parse(pom)
for mod in tree.findall('.//m:modules/m:module', ns):
    if mod.text:
        print(mod.text)
"
}
```

- [ ] **Step 5: Implement provider_module_graph in maven/provider.sh**

```bash
provider_module_graph() {
  local repo_dir="$1"
  local group_id="$2"
  python3 -c "
import xml.etree.ElementTree as ET, os
ns = {'m': 'http://maven.apache.org/POM/4.0.0'}
repo = '$repo_dir'
gid = '$group_id'

pom = os.path.join(repo, 'pom.xml')
if not os.path.isfile(pom):
    exit(0)
tree = ET.parse(pom)
modules = [m.text for m in tree.findall('.//m:modules/m:module', ns) if m.text]

aid_to_dir = {}
for mod in modules:
    mp = os.path.join(repo, mod, 'pom.xml')
    if not os.path.isfile(mp):
        continue
    try:
        mt = ET.parse(mp)
        a = mt.find('m:artifactId', ns)
        if a is not None and a.text:
            aid_to_dir[a.text] = mod
    except ET.ParseError:
        pass

for mod in modules:
    deps = []
    if gid:
        mp = os.path.join(repo, mod, 'pom.xml')
        if os.path.isfile(mp):
            try:
                mt = ET.parse(mp)
                for dep in mt.findall('.//m:dependencies/m:dependency', ns):
                    g = dep.find('m:groupId', ns)
                    a = dep.find('m:artifactId', ns)
                    if g is not None and a is not None and g.text == gid:
                        dep_dir = aid_to_dir.get(a.text)
                        if dep_dir and dep_dir != mod:
                            deps.append(dep_dir)
            except ET.ParseError:
                pass
    print(mod + '\t' + ','.join(deps))
"
}
```

- [ ] **Step 6: Run tests to verify they pass**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep 'provider-maven: provider_'`
Expected: PASS for all three new tests

- [ ] **Step 7: Run full test suite**

Run: `python3 tests/test-ci-scripts.py`
Expected: All tests pass (97 existing + 3 new = 100)

- [ ] **Step 8: Commit**

```bash
git add scripts/providers/maven/provider.sh tests/test-ci-scripts.py
git commit -m "feat: add provider_discover_modules and provider_module_graph to Maven SPI (#2)"
```

### Task 2: provider_generate_slice_file and provider_verify_artifacts

**Files:**
- Modify: `scripts/providers/maven/provider.sh` — add two functions
- Test: `tests/test-ci-scripts.py` — add tests

**Interfaces:**
- Produces: `provider_generate_slice_file(artifact_id, name, modules_file,
  repo_dir, group_id)` → aggregator POM XML on stdout.
  `provider_verify_artifacts(repo, cache_path, artifact_group)` →
  `VERIFIED|MISSING|CORRUPT <name>` lines on stdout, exit 0/1/2.

- [ ] **Step 1: Write failing test for provider_generate_slice_file**

```python
@test('provider-maven: provider_generate_slice_file generates aggregator POM')
def _():
    with tempfile.TemporaryDirectory() as tmpdir:
        modules_file = os.path.join(tmpdir, 'modules.txt')
        with open(modules_file, 'w') as f:
            f.write('api\ncore\n')
        result = subprocess.run(
            ['bash', '-c',
             f'source {REPO_ROOT}/scripts/providers/maven/provider.sh && '
             f'provider_generate_slice_file "myorg-platform-base" '
             f'"Myorg :: Platform :: Base" "{modules_file}" "platform" "io.myorg"'],
            capture_output=True, text=True)
        pom = result.stdout
        assert '<groupId>io.myorg</groupId>' in pom, 'missing groupId'
        assert '<artifactId>myorg-platform-base</artifactId>' in pom, 'missing artifactId'
        assert '<module>../../platform/api</module>' in pom, 'missing api module'
        assert '<module>../../platform/core</module>' in pom, 'missing core module'
        assert 'casehub' not in pom.lower(), 'no casehub references'
```

- [ ] **Step 2: Write failing test for provider_verify_artifacts**

```python
@test('provider-maven: provider_verify_artifacts detects missing and corrupt')
def _():
    with tempfile.TemporaryDirectory() as tmpdir:
        make_temp_repo(tmpdir, 'myrepo', [
            {'name': 'api', 'has_tests': True, 'deps': ['example-myrepo-core']},
            {'name': 'core', 'has_tests': True},
        ])
        cache = os.path.join(tmpdir, 'cache')
        group_path = os.path.join(cache, 'io', 'example')
        os.makedirs(group_path, exist_ok=True)
        # core artifact dir missing — will be reported MISSING
        result = subprocess.run(
            ['bash', '-c',
             f'export OVERUNITY_ARTIFACT_GROUP="io/example" && '
             f'source {REPO_ROOT}/scripts/providers/maven/provider.sh && '
             f'provider_verify_artifacts "{tmpdir}/myrepo/api" "{cache}" "io/example"'],
            capture_output=True, text=True)
        assert 'MISSING' in result.stdout, f'expected MISSING, got: {result.stdout}'
        assert result.returncode == 2, f'expected exit 2 for missing, got {result.returncode}'


@test('provider-maven: provider_verify_artifacts returns 0 when all verified')
def _():
    with tempfile.TemporaryDirectory() as tmpdir:
        make_temp_repo(tmpdir, 'myrepo', [
            {'name': 'api', 'has_tests': True},
        ])
        cache = os.path.join(tmpdir, 'cache')
        os.makedirs(cache, exist_ok=True)
        result = subprocess.run(
            ['bash', '-c',
             f'source {REPO_ROOT}/scripts/providers/maven/provider.sh && '
             f'provider_verify_artifacts "{tmpdir}/myrepo/api" "{cache}" ""'],
            capture_output=True, text=True)
        assert result.returncode == 0, f'expected exit 0, got {result.returncode}'
```

- [ ] **Step 3: Run tests to verify they fail**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep 'provider-maven: provider_'`
Expected: FAIL — functions not defined

- [ ] **Step 4: Implement provider_generate_slice_file**

Add to maven/provider.sh:

```bash
provider_generate_slice_file() {
  local artifact_id="$1" name="$2" modules_file="$3" repo_dir="$4" group_id="$5"
  python3 -c "
import sys
modules_file = '$modules_file'
modules = [m.strip() for m in open(modules_file) if m.strip()]
entries = '\n'.join(f'    <module>../../$repo_dir/{m}</module>' for m in modules)
print(f'''<?xml version=\"1.0\" encoding=\"UTF-8\"?>
<!-- AUTO-GENERATED by generate-slices.py — do not edit manually. -->
<project xmlns=\"http://maven.apache.org/POM/4.0.0\"
         xmlns:xsi=\"http://www.w3.org/2001/XMLSchema-instance\"
         xsi:schemaLocation=\"http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd\">
  <modelVersion>4.0.0</modelVersion>
  <groupId>$group_id</groupId>
  <artifactId>$artifact_id</artifactId>
  <version>0.4-SNAPSHOT</version>
  <packaging>pom</packaging>
  <name>$name</name>
  <modules>
{entries}
  </modules>
</project>''')
"
}
```

- [ ] **Step 5: Implement provider_verify_artifacts**

```bash
provider_verify_artifacts() {
  local repo="$1" cache_path="$2" artifact_group="$3"
  local group_id="${artifact_group//\//.}"
  python3 -c "
import xml.etree.ElementTree as ET, os, sys
ns = {'m': 'http://maven.apache.org/POM/4.0.0'}
repo = '$repo'
cache = '$cache_path'
ag = '$artifact_group'
gid = '$group_id'
artifact_dir = os.path.join(cache, ag) if ag else cache

if not gid or not os.path.isfile(os.path.join(repo, 'pom.xml')):
    sys.exit(0)

own_modules = set()
for root, dirs, files in os.walk(repo):
    if 'pom.xml' in files and root != repo:
        try:
            t = ET.parse(os.path.join(root, 'pom.xml'))
            a = t.find('m:artifactId', ns)
            if a is not None and a.text:
                own_modules.add(a.text)
        except: pass

try:
    tree = ET.parse(os.path.join(repo, 'pom.xml'))
except:
    sys.exit(0)

missing = 0
corrupt = 0
verified = 0
for dep in tree.findall('.//m:dependencies/m:dependency', ns):
    g = dep.find('m:groupId', ns)
    a = dep.find('m:artifactId', ns)
    if g is None or a is None or g.text != gid:
        continue
    if a.text in own_modules:
        continue
    name = a.text
    d = os.path.join(artifact_dir, name)
    if not os.path.isdir(d):
        print(f'MISSING {name}')
        missing += 1
        continue
    jars = [f for f in os.listdir(d) if f.endswith('.jar')
            and not f.endswith('-sources.jar') and not f.endswith('-javadoc.jar')]
    found_jar = False
    for subdir, _, files in os.walk(d):
        for f in files:
            if f.endswith('.jar') and not f.endswith(('-sources.jar', '-javadoc.jar')):
                path = os.path.join(subdir, f)
                with open(path, 'rb') as fh:
                    magic = fh.read(4)
                if magic != b'PK\x03\x04':
                    print(f'CORRUPT {name}')
                    corrupt += 1
                else:
                    verified += 1
                found_jar = True
                break
        if found_jar:
            break
    if not found_jar:
        print(f'MISSING {name}')
        missing += 1

if corrupt > 0:
    sys.exit(1)
elif missing > 0:
    sys.exit(2)
sys.exit(0)
"
}
```

- [ ] **Step 6: Run tests to verify they pass**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep 'provider-maven: provider_'`
Expected: PASS for all 5 provider-maven tests

- [ ] **Step 7: Run full test suite**

Run: `python3 tests/test-ci-scripts.py`
Expected: All tests pass (97 + 5 new = 102)

- [ ] **Step 8: Commit**

```bash
git add scripts/providers/maven/provider.sh tests/test-ci-scripts.py
git commit -m "feat: add provider_generate_slice_file and provider_verify_artifacts to Maven SPI (#2)"
```

---

## Batch 2: Provider Stubs + Orchestration Refactoring

### Task 3: Provider stubs and compliance test

**Files:**
- Modify: `scripts/providers/npm/provider.sh`
- Modify: `scripts/providers/gradle/provider.sh`
- Modify: `scripts/providers/rust/provider.sh`
- Modify: `scripts/providers/dotnet/provider.sh`
- Modify: `scripts/providers/custom/provider.sh`
- Test: `tests/test-ci-scripts.py` — add compliance test

**Interfaces:**
- Produces: All providers implement the 4 new optional functions (stubs).

- [ ] **Step 1: Write failing compliance test**

Add near the existing provider compliance tests:

```python
@test('provider: all providers implement optional slice/verify functions')
def _():
    providers_dir = os.path.join(REPO_ROOT, 'scripts', 'providers')
    optional_fns = ['provider_discover_modules', 'provider_module_graph',
                    'provider_generate_slice_file', 'provider_verify_artifacts']
    for provider_name in os.listdir(providers_dir):
        provider_sh = os.path.join(providers_dir, provider_name, 'provider.sh')
        if not os.path.isfile(provider_sh):
            continue
        for fn in optional_fns:
            result = subprocess.run(
                ['bash', '-c',
                 f'source "{provider_sh}" && type -t {fn}'],
                capture_output=True, text=True)
            assert result.returncode == 0, \
                f'{provider_name}: missing {fn}'
```

- [ ] **Step 2: Run test to verify it fails**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep 'provider: all providers implement optional'`
Expected: FAIL — npm, gradle, rust, dotnet, custom missing functions

- [ ] **Step 3: Add stubs to all 5 non-Maven providers**

Add to the end of each provider (before any direct invocation block):

```bash
provider_discover_modules() { :; }
provider_module_graph() { :; }
provider_generate_slice_file() { :; }
provider_verify_artifacts() { return 0; }
```

Files: `npm/provider.sh`, `gradle/provider.sh`, `rust/provider.sh`,
`dotnet/provider.sh`, `custom/provider.sh`

- [ ] **Step 4: Run test to verify it passes**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep 'provider: all providers implement optional'`
Expected: PASS

- [ ] **Step 5: Run full test suite**

Run: `python3 tests/test-ci-scripts.py`
Expected: All tests pass (103)

- [ ] **Step 6: Commit**

```bash
git add scripts/providers/npm/provider.sh scripts/providers/gradle/provider.sh \
  scripts/providers/rust/provider.sh scripts/providers/dotnet/provider.sh \
  scripts/providers/custom/provider.sh tests/test-ci-scripts.py
git commit -m "feat: add slice/verify stubs to all non-Maven providers (#2)"
```

### Task 4: Refactor generate-slices.py to use provider SPI

**Files:**
- Modify: `scripts/generate-slices.py` — replace Maven-specific parsing
  with provider subprocess calls
- Test: `tests/test-ci-scripts.py` — update existing tests

**Interfaces:**
- Consumes: `provider_discover_modules(repo_dir)`,
  `provider_module_graph(repo_dir, group_id)`,
  `provider_generate_slice_file(artifact_id, name, modules_file, repo_dir, group_id)`
  from Batch 1.

- [ ] **Step 1: Verify existing generate-slices tests pass**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep 'generate-slices'`
Expected: All existing tests pass

- [ ] **Step 2: Refactor generate-slices.py**

Replace the Maven-specific functions with provider calls. Keep the
orchestration logic (dependency graph, bin-packing, timing estimation).

Key changes to `scripts/generate-slices.py`:

1. Remove `NS = {'m': 'http://maven.apache.org/POM/4.0.0'}` constant
2. Remove `parse_modules()` function
3. Remove `get_artifact_id()` function
4. Remove `get_project_deps()` function
5. Remove `generate_aggregator_pom()` function
6. Add `import subprocess`
7. Add provider path resolution:

```python
def get_provider_sh():
    provider = os.environ.get('OVERUNITY_BUILD_PROVIDER', 'maven')
    scripts_dir = os.path.dirname(os.path.abspath(__file__))
    return os.path.join(scripts_dir, 'providers', provider, 'provider.sh')


def call_provider(fn_call):
    provider_sh = get_provider_sh()
    result = subprocess.run(
        ['bash', '-c', f'source "{provider_sh}" && {fn_call}'],
        capture_output=True, text=True)
    return result.stdout


def discover_modules(repo_dir):
    output = call_provider(f'provider_discover_modules "{repo_dir}"')
    return [m for m in output.strip().split('\n') if m]


def build_dependency_graph(repo_dir, modules, group_id):
    output = call_provider(f'provider_module_graph "{repo_dir}" "{group_id}"')
    dependents = defaultdict(set)
    deps_of = defaultdict(set)
    for line in output.strip().split('\n'):
        if not line:
            continue
        parts = line.split('\t')
        mod = parts[0]
        dep_dirs = [d for d in (parts[1].split(',') if len(parts) > 1 and parts[1] else []) if d]
        for dep in dep_dirs:
            if dep != mod and dep in modules:
                dependents[dep].add(mod)
                deps_of[mod].add(dep)
    return dependents, deps_of


def generate_slice_file(artifact_id, name, modules, repo_dir, group_id, output_path):
    with tempfile.NamedTemporaryFile(mode='w', suffix='.txt', delete=False) as f:
        f.write('\n'.join(modules) + '\n')
        modules_file = f.name
    try:
        content = call_provider(
            f'provider_generate_slice_file "{artifact_id}" "{name}" '
            f'"{modules_file}" "{repo_dir}" "{group_id}"')
        with open(output_path, 'w') as out:
            out.write(content)
    finally:
        os.unlink(modules_file)
```

8. Update `build_dependency_graph()` — replace current implementation
   that uses `get_artifact_id` and `get_project_deps` with the new
   version above. Remove the `artifact_to_module` return value —
   it's no longer needed since the graph uses directory names directly.

9. Update `assign_modules()` — no changes needed (it already works
   with module directory names).

10. Update `process_level()` — replace `parse_modules(repo_dir)` with
    `discover_modules(repo_dir)`. Replace `generate_aggregator_pom()`
    calls with `generate_slice_file()`. Remove `topo_sort` call in POM
    generation (provider handles ordering). Add `import tempfile`.

11. Add `--provider` CLI argument as fallback:
```python
parser.add_argument('--provider', type=str, default=None,
    help='Provider name (default: from OVERUNITY_BUILD_PROVIDER env)')
```
In main(), if `args.provider` is set:
`os.environ['OVERUNITY_BUILD_PROVIDER'] = args.provider`

- [ ] **Step 3: Update existing generate-slices tests**

The existing tests import `generate-slices.py` as a module and call
its functions directly (`_gs.parse_modules`, `_gs.get_project_deps`,
`_gs.generate_aggregator_pom`, `_gs.process_level`). These functions
no longer exist. Update the tests:

1. Remove tests that called `_gs.parse_modules` — replaced by provider
   tests from Task 1.

2. Remove tests that called `_gs.get_project_deps` — replaced by
   provider_module_graph tests from Task 1.

3. Remove test `generate-slices: generate_aggregator_pom uses config
   group_id` — replaced by provider_generate_slice_file test from
   Task 2.

4. Update `generate-slices: process_level uses org for artifact naming`
   — set `OVERUNITY_BUILD_PROVIDER=maven` in env, then call
   `_gs.process_level()`. The test body stays the same (it checks the
   output files), only the env setup changes.

5. Update `generate-slices: dry-run with missing config succeeds` —
   set `OVERUNITY_BUILD_PROVIDER=maven` in env.

6. Update `generate-slices: load_config reads artifact-group and org`
   — no change needed (load_config is still a module function).

```python
@test('generate-slices: process_level uses org for artifact naming')
def _():
    old_env = os.environ.get('OVERUNITY_BUILD_PROVIDER')
    os.environ['OVERUNITY_BUILD_PROVIDER'] = 'maven'
    try:
        with tempfile.TemporaryDirectory() as tmpdir:
            make_temp_repo(tmpdir, 'platform', [
                {'name': 'api', 'has_tests': True},
                {'name': 'core', 'has_tests': True},
            ])
            output_dir = os.path.join(tmpdir, 'output')
            os.makedirs(output_dir)
            level = {'id': 'L0', 'repos': ['platform'], 'slices': 2}
            result = _gs.process_level(level, tmpdir, output_dir, False,
                                       'io.myorg', 'myorg')
            base_pom_path = os.path.join(output_dir, 'platform-slices',
                                         'aggregator-base.xml')
            assert os.path.isfile(base_pom_path), 'aggregator-base.xml not created'
            with open(base_pom_path) as f:
                content = f.read()
            assert '<groupId>io.myorg</groupId>' in content
            assert 'myorg-platform-aggregator-base' in content
            assert 'casehub' not in content.lower()
    finally:
        if old_env is None:
            os.environ.pop('OVERUNITY_BUILD_PROVIDER', None)
        else:
            os.environ['OVERUNITY_BUILD_PROVIDER'] = old_env
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep 'generate-slices'`
Expected: All updated tests pass

- [ ] **Step 5: Run full test suite**

Run: `python3 tests/test-ci-scripts.py`
Expected: All tests pass

- [ ] **Step 6: Commit**

```bash
git add scripts/generate-slices.py tests/test-ci-scripts.py
git commit -m "refactor: generate-slices.py uses provider SPI instead of Maven parsing (#2)"
```

### Task 5: Refactor compute-matrices.py and verify-artifacts.sh

**Files:**
- Modify: `scripts/compute-matrices.py` — replace Maven-specific
  `parse_modules()` with provider call
- Modify: `scripts/verify-artifacts.sh` — replace inline Maven logic
  with `provider_verify_artifacts` call
- Test: `tests/test-ci-scripts.py` — verify existing tests pass

**Interfaces:**
- Consumes: `provider_discover_modules` (from Batch 1),
  `provider_verify_artifacts` (from Batch 1)

- [ ] **Step 1: Refactor compute-matrices.py**

Key changes:

1. Remove `POM_NS` constant and `import xml.etree.ElementTree as ET`
2. Remove `parse_modules()` function
3. Add provider call helper:

```python
def discover_modules(repo_dir):
    provider = os.environ.get('OVERUNITY_BUILD_PROVIDER', 'maven')
    scripts_dir = os.path.dirname(os.path.abspath(__file__))
    provider_sh = os.path.join(scripts_dir, 'providers', provider, 'provider.sh')
    result = subprocess.run(
        ['bash', '-c', f'source "{provider_sh}" && provider_discover_modules "{repo_dir}"'],
        capture_output=True, text=True)
    return [m for m in result.stdout.strip().split('\n') if m]
```

4. Update `auto_distribute_test_slices()` line 74:
   `all_modules = discover_modules(repo_dir)` (was `parse_modules(repo_dir)`)

5. Add `import subprocess` if not already present.

- [ ] **Step 2: Refactor verify-artifacts.sh**

Replace the Maven-specific inline Python (lines 44-79) with a call to
`provider_verify_artifacts`. The script already sources the provider
earlier in the workflow via `build-level.sh`, but verify-artifacts.sh
runs standalone — it needs to source the provider itself.

New verify-artifacts.sh structure:

```bash
#!/usr/bin/env bash
set -euo pipefail

ARTIFACT_GROUP="${OVERUNITY_ARTIFACT_GROUP:-}"
CACHE_PATH="${OVERUNITY_CACHE_PATH:?ERROR: OVERUNITY_CACHE_PATH not set}"
PROVIDER="${OVERUNITY_BUILD_PROVIDER:-maven}"
RESUME="${RESUME_FROM:-}"
MISSING=0
CORRUPT=0
VERIFIED=0

echo "=== Artifact verification (mode: ${RESUME:+resume}${RESUME:-full}) ==="

SCRIPTS_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
source "$SCRIPTS_DIR/providers/$PROVIDER/provider.sh"

for repo in "$@"; do
  output=$(provider_verify_artifacts "$repo" "$CACHE_PATH" "$ARTIFACT_GROUP" 2>/dev/null) || true
  rc=$?

  while IFS= read -r line; do
    case "$line" in
      VERIFIED*) VERIFIED=$((VERIFIED + 1)) ;;
      MISSING*)
        echo "  $line (needed by $repo)"
        MISSING=$((MISSING + 1)) ;;
      CORRUPT*)
        echo "  $line (in $repo)"
        CORRUPT=$((CORRUPT + 1)) ;;
    esac
  done <<< "$output"
done

echo "  verified=$VERIFIED missing=$MISSING corrupt=$CORRUPT"

if [ $((MISSING + CORRUPT)) -eq 0 ]; then
  echo '{"verified":true,"source":"cache","count":'$VERIFIED'}' > /tmp/artifact-status.json
  echo "=== All artifacts verified ==="
  exit 0
fi

echo '{"verified":false,"missing":'$MISSING',"corrupt":'$CORRUPT'}' > /tmp/artifact-status.json

if [ "$CORRUPT" -gt 0 ]; then
  echo "::error::Artifact verification failed: $MISSING missing, $CORRUPT corrupt"
  exit 1
fi

echo "::warning::$MISSING artifacts missing — build tool will attempt remote resolution"
exit 0
```

- [ ] **Step 3: Run full test suite**

Run: `python3 tests/test-ci-scripts.py`
Expected: All tests pass

- [ ] **Step 4: Commit**

```bash
git add scripts/compute-matrices.py scripts/verify-artifacts.sh
git commit -m "refactor: compute-matrices and verify-artifacts use provider SPI (#2)"
```

---

## Batch 3: Leakage Removal + Cosmetics + Docs

### Task 6: Remove .m2/repository fallbacks and fix defaults

**Files:**
- Modify: `scripts/validate-cache.sh:18`
- Modify: `scripts/publish-packages.sh:23`
- Modify: `scripts/compute-matrices.py:300` — build-file default
- Modify: `scripts/run-with-progress.sh:384` — LOC counting fallback

- [ ] **Step 1: Fix validate-cache.sh**

Line 18 — change:
```bash
CACHE_PATH="${OVERUNITY_CACHE_PATH:-${M2_REPO:-$HOME/.m2/repository}}"
```
to:
```bash
CACHE_PATH="${OVERUNITY_CACHE_PATH:?ERROR: OVERUNITY_CACHE_PATH not set — check overunity.yaml build.cache-path}"
```

- [ ] **Step 2: Fix publish-packages.sh**

Line 23 — change:
```bash
CACHE_PATH="${OVERUNITY_CACHE_PATH:-$HOME/.m2/repository}"
```
to:
```bash
CACHE_PATH="${OVERUNITY_CACHE_PATH:?ERROR: OVERUNITY_CACHE_PATH not set — check overunity.yaml build.cache-path}"
```

- [ ] **Step 3: Fix compute-matrices.py default**

Line 300-301 — change:
```python
parser.add_argument('--build-file', default='pom.xml',
    help='Default build file name from provider (e.g. pom.xml, package.json)')
```
to:
```python
parser.add_argument('--build-file', default='',
    help='Default build file name from provider (required for auto test_slices)')
```

Also update `collect_test_slices` to guard on empty build_file — at the
start of the function, after `if build_mode not in ('full', 'test'):`:

```python
if not default_build_file:
    return injections
```

- [ ] **Step 4: Fix run-with-progress.sh LOC counting fallback**

Line 384 — change:
```bash
BUILD_FILE_NAME="$(type -t provider_build_file >/dev/null 2>&1 && provider_build_file || echo 'pom.xml')"
```
to:
```bash
BUILD_FILE_NAME="$(type -t provider_build_file >/dev/null 2>&1 && provider_build_file || echo '')"
```

This means if `provider_build_file` isn't available, `BUILD_FILE_NAME`
is empty and `_loc_count` with `-name ""` finds nothing — correct
behavior (count nothing if provider is unknown).

- [ ] **Step 5: Run full test suite**

Run: `python3 tests/test-ci-scripts.py`
Expected: All tests pass

- [ ] **Step 6: Commit**

```bash
git add scripts/validate-cache.sh scripts/publish-packages.sh \
  scripts/compute-matrices.py scripts/run-with-progress.sh
git commit -m "fix: remove .m2/repository fallbacks — error if OVERUNITY_CACHE_PATH unset (#2)"
```

### Task 7: Cosmetic fixes + INTERFACE.md + docs

**Files:**
- Modify: `scripts/backends/dashboard/cloudflare/index.html:6`
- Modify: `scripts/read-config.py:19`
- Modify: `scripts/build-level.sh:21`
- Modify: `scripts/providers/maven/heal_resume.py:19-20`
- Modify: `scripts/run-with-progress.sh:87`
- Modify: `scripts/providers/INTERFACE.md`
- Modify: `docs/providers.md`

- [ ] **Step 1: Dashboard title**

`scripts/backends/dashboard/cloudflare/index.html` line 6:
```html
<title>CaseHub CI Dashboard</title>
```
→
```html
<title>Overunity CI Dashboard</title>
```

- [ ] **Step 2: Comment examples**

`scripts/read-config.py` line 19:
```
OVERUNITY_ARTIFACT_GROUP      — artifact group path (e.g. io/casehub)
```
→
```
OVERUNITY_ARTIFACT_GROUP      — artifact group path (e.g. io/myorg)
```

`scripts/build-level.sh` line 21:
```bash
#     --artifact-group "io/casehub" \
```
→
```bash
#     --artifact-group "io/myorg" \
```

`scripts/providers/maven/heal_resume.py` lines 19-20:
```python
For artifact group 'io/casehub' and repos ['engine', 'work', ...],
generates: [('io.casehub.engine.', 'engine'), ('io.casehub.work.', 'work'), ...]
```
→
```python
For artifact group 'io/myorg' and repos ['engine', 'work', ...],
generates: [('io.myorg.engine.', 'engine'), ('io.myorg.work.', 'work'), ...]
```

`scripts/run-with-progress.sh` line 87:
```bash
#   Repair:  Delete .lock files from ~/.m2/repository.
```
→
```bash
#   Repair:  Delete .lock files from the provider cache directory.
```

`scripts/providers/maven/provider.sh` line 6:
```bash
#   2. Called directly to compute build flags (backward compat with casehub-all)
```
→
```bash
#   2. Called directly to compute build flags (backward compat)
```

- [ ] **Step 3: Update INTERFACE.md**

Add the 4 new functions to the Optional Functions table:

```markdown
## Optional Functions

| Function | Args | Returns | Purpose |
|----------|------|---------|---------|
| `provider_heal` | `classes logfile cache_path artifact_group` | Extra heal classes (stdout only) | Provider-specific self-healing. Diagnostic messages must go to stderr; only extra class names to stdout |
| `provider_parse_stats` | `logfile` | JSON string | Parse build log for provider-specific stats |
| `provider_discover_modules` | `repo_dir` | Module dirs (stdout, one per line) | List module directories from the repo's root build file |
| `provider_module_graph` | `repo_dir group_id` | `dir\tdep1,dep2` lines (stdout) | Intra-project dependency graph using directory names |
| `provider_generate_slice_file` | `artifact_id name modules_file repo_dir group_id` | Build file content (stdout) | Generate an aggregator build file for a test slice |
| `provider_verify_artifacts` | `repo cache_path artifact_group` | `VERIFIED\|MISSING\|CORRUPT name` lines | Verify prior-level artifacts exist and are valid. Exit 0=ok, 1=corrupt, 2=missing |
```

Update the function count in the docs comment to reflect 19 required +
6 optional.

- [ ] **Step 4: Update docs/providers.md**

Add the 4 new optional functions to the provider function table and
update the total function count in the narrative text.

- [ ] **Step 5: Run full test suite**

Run: `python3 tests/test-ci-scripts.py`
Expected: All tests pass

- [ ] **Step 6: Commit**

```bash
git add scripts/backends/dashboard/cloudflare/index.html \
  scripts/read-config.py scripts/build-level.sh \
  scripts/providers/maven/heal_resume.py scripts/run-with-progress.sh \
  scripts/providers/maven/provider.sh scripts/providers/INTERFACE.md \
  docs/providers.md
git commit -m "docs: remove casehub references, update INTERFACE.md with new SPI functions (#2)"
```

---

## References

- [2026-11-30-generics-audit-design.md] — design spec this plan implements
- [scripts/providers/INTERFACE.md] — current SPI contract (19 req + 2 opt)
- [scripts/generate-slices.py] — Maven-specific slicing (refactored in Task 4)
- [scripts/compute-matrices.py:24-38] — Maven-specific parse_modules (refactored in Task 5)
- [scripts/verify-artifacts.sh:46-79] — Maven-specific verification (refactored in Task 5)
- [scripts/providers/maven/provider.sh] — Maven provider (extended in Tasks 1-2)
- [tests/test-ci-scripts.py] — existing test suite (97 tests)
- [GitHub #2] — focal issue
- [GitHub #5] — prior provider_heal extraction (pattern reference)
- [GitHub #66] — prior build_file contract (pattern reference)
