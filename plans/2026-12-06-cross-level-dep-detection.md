# Cross-Level Dependency Auto-Detection Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Focal issue:** #100 — Auto-detect cross-level dependency violations
**Issue group:** #100

**Goal:** Auto-exclude Maven modules whose dependencies come from
later-level repos in the pipeline topology, eliminating manual
`extra-args` exclusions.

**Architecture:** Prepare job scans all repos' POMs to build an
artifact→repo→level JSON map (via check-cycles.py extension). Each
level job restores the map from Actions cache and runs
detect-cross-level-deps.py to auto-exclude modules with cross-level
or same-level-different-stack dependencies — unless the dependency
artifact is already in the Maven cache.

**Tech Stack:** Python 3, PyYAML, Maven POM XML parsing, GitHub
Actions workflows (YAML)

## Global Constraints

- Tests in `tests/test-ci-scripts.py` using existing `@test` decorator
  pattern (no pytest, no unittest — custom runner)
- Python scripts must work with Python 3.9+ (GitHub Actions runner
  default)
- Existing check-cycles.py functions (`scan_artifacts`,
  `build_artifact_map`, `discover_repos`) must not change behavior
  for existing callers
- `detect-cross-level-deps.py` exit 0 means "no exclusions" (safe
  default) — never exit non-zero for expected conditions

---

## Batch 1: Artifact map generation

### Task 1: Add `--output-map` mode to check-cycles.py

**Files:**
- Modify: `scripts/check-cycles.py` (add `--output-map`, `--pipeline`
  args, new code path in `main()`)
- Modify: `tests/test-ci-scripts.py` (add test section)
- Read: `scripts/providers/maven/heal_resume.py` (reuse
  `find_repo_level`)

**Interfaces:**
- Consumes: existing `scan_artifacts()` (line 96), `build_artifact_map()`
  (line 157), `discover_repos()` (line 52) from check-cycles.py;
  `find_repo_level(repo_name, pipeline)` from heal_resume.py
- Produces: `--output-map <path>` mode that writes JSON
  `{artifactId: {"repo": str, "level": str}}` to the given path.
  Used by Task 2's detect script and Task 3's workflow wiring.

- [ ] **Step 1: Write test fixtures — helper to create mock repos**

Add a helper function near the top of the test section. This creates
a temp directory with mock repo structures (root pom.xml with modules,
each module with its own pom.xml declaring a groupId and artifactId).

Add to `tests/test-ci-scripts.py` before the `# ── Summary ──` line:

```python
# ── Cross-level dependency detection tests ───────────────────────

CHECK_CYCLES = os.path.join(REPO_ROOT, 'scripts', 'check-cycles.py')
DETECT_DEPS = os.path.join(REPO_ROOT, 'scripts', 'detect-cross-level-deps.py')


def create_mock_repo(parent_dir, repo_name, modules, group_id='io.test'):
    """Create a mock Maven repo with modules.

    modules: list of (module_name, artifact_id) tuples
    Returns the repo directory path.
    """
    repo_dir = os.path.join(parent_dir, repo_name)
    os.makedirs(repo_dir, exist_ok=True)
    module_xml = '\n'.join(f'    <module>{m[0]}</module>' for m in modules)
    with open(os.path.join(repo_dir, 'pom.xml'), 'w') as f:
        f.write(f'''<project xmlns="http://maven.apache.org/POM/4.0.0">
  <modelVersion>4.0.0</modelVersion>
  <groupId>{group_id}</groupId>
  <artifactId>{repo_name}-parent</artifactId>
  <version>1.0-SNAPSHOT</version>
  <packaging>pom</packaging>
  <modules>
{module_xml}
  </modules>
</project>''')
    for mod_name, art_id in modules:
        mod_dir = os.path.join(repo_dir, mod_name)
        os.makedirs(mod_dir, exist_ok=True)
        with open(os.path.join(mod_dir, 'pom.xml'), 'w') as f:
            f.write(f'''<project xmlns="http://maven.apache.org/POM/4.0.0">
  <modelVersion>4.0.0</modelVersion>
  <parent>
    <groupId>{group_id}</groupId>
    <artifactId>{repo_name}-parent</artifactId>
    <version>1.0-SNAPSHOT</version>
  </parent>
  <artifactId>{art_id}</artifactId>
</project>''')
    return repo_dir


def create_pipeline_yaml(parent_dir, levels):
    """Create a pipeline.yaml.

    levels: list of (level_id, stacks) where stacks is list of list-of-repo-names
    Returns the pipeline file path.
    """
    pipeline = {'levels': []}
    for level_id, stacks in levels:
        level = {'id': level_id, 'stacks': stacks}
        pipeline['levels'].append(level)
    path = os.path.join(parent_dir, 'pipeline.yaml')
    with open(path, 'w') as f:
        yaml.dump(pipeline, f)
    return path
```

- [ ] **Step 2: Write failing test — multi-level map generation**

```python
@test('check-cycles: --output-map produces correct artifact-to-repo-level JSON')
def _():
    with tempfile.TemporaryDirectory() as td:
        create_mock_repo(td, 'platform', [('platform-api', 'platform-api'), ('platform-core', 'platform-core')])
        create_mock_repo(td, 'engine', [('engine-core', 'engine-core'), ('engine-api', 'engine-api')])
        create_mock_repo(td, 'ras', [('ras-core', 'ras-core'), ('ras-api', 'ras-api')])
        pipeline_path = create_pipeline_yaml(td, [
            ('L0', [['platform']]),
            ('L3', [['engine']]),
            ('L4', [['ras']]),
        ])
        map_path = os.path.join(td, 'artifact-map.json')
        result = subprocess.run(
            ['python3', CHECK_CYCLES, '--scan-poms', td,
             '--output-map', map_path,
             '--pipeline', pipeline_path,
             '--group', 'io.test'],
            capture_output=True, text=True
        )
        assert os.path.isfile(map_path), f'map file not created: {result.stderr}'
        with open(map_path) as f:
            art_map = json.load(f)
        assert art_map['platform-api'] == {'repo': 'platform', 'level': 'L0'}
        assert art_map['engine-core'] == {'repo': 'engine', 'level': 'L3'}
        assert art_map['ras-core'] == {'repo': 'ras', 'level': 'L4'}
        assert len(art_map) == 6  # 2 per repo
```

- [ ] **Step 3: Run test to verify it fails**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep 'output-map'`
Expected: FAIL — `--output-map` not recognized

- [ ] **Step 4: Implement `--output-map` mode in check-cycles.py**

Add `--output-map` and `--pipeline` args to the parser. Add a new code
path in `main()` that bypasses the CSV requirement when both
`--output-map` and `--pipeline` are provided.

In `scripts/check-cycles.py`, add to the argument parser (after `--group`):

```python
parser.add_argument('--output-map', metavar='PATH',
                    help='Write artifact→repo→level JSON map to PATH')
parser.add_argument('--pipeline', metavar='PATH',
                    help='Pipeline YAML (required with --output-map)')
```

Add this import at the top of `main()` (alongside existing `argparse`):
```python
import json as json_mod
```

Add a new code path in `main()`, right after the backward-compat block
(line 289) and before the CSV loading (line 291). This block handles
`--output-map` mode independently of CSV mode:

```python
# --- Output map mode (no CSV dependency) ---
if args.output_map:
    if not args.pipeline:
        print('--output-map requires --pipeline', file=sys.stderr)
        return 2
    if not args.scan_poms:
        print('--output-map requires --scan-poms', file=sys.stderr)
        return 2

    try:
        import yaml as yaml_mod
    except ImportError:
        print('ERROR: PyYAML required for --output-map', file=sys.stderr)
        return 2

    with open(args.pipeline) as pf:
        pipeline = yaml_mod.safe_load(pf)

    # Derive repo list from pipeline YAML
    repo_names = []
    for level in pipeline.get('levels', []):
        for stack in level.get('stacks', []):
            if isinstance(stack, dict):
                repo_names.extend(stack.get('repos', []))
            elif isinstance(stack, list):
                repo_names.extend(stack)
            elif isinstance(stack, str):
                repo_names.append(stack)

    root = Path(args.scan_poms).resolve()
    group = args.group
    if '/' in group:
        group = group.replace('/', '.')

    repos = discover_repos(root, repo_names)
    art_to_repo, collisions = build_artifact_map(repos, group)

    # Build level map using heal_resume's find_repo_level
    sys.path.insert(0, str(Path(__file__).resolve().parent / 'providers' / 'maven'))
    from heal_resume import find_repo_level

    art_map = {}
    for art_id, repo_name in art_to_repo.items():
        level_id = find_repo_level(repo_name, pipeline)
        if level_id:
            art_map[art_id] = {'repo': repo_name, 'level': level_id}

    # Write map BEFORE diagnostic checks (write-before-check ordering)
    map_path = Path(args.output_map)
    map_path.parent.mkdir(parents=True, exist_ok=True)
    with open(map_path, 'w') as mf:
        json_mod.dump(art_map, mf, indent=2, sort_keys=True)

    print(f'Artifact map: {len(art_map)} artifacts from {len(repos)} repos → {args.output_map}',
          file=sys.stderr)

    # Continue with diagnostic checks (may exit non-zero — map already written)
    if not csv_paths and not args.csv:
        return 0  # No CSVs to check against — map-only mode
    # Fall through to existing POM scan mode if CSVs are available
```

Wait — the existing code after line 291 loads CSVs and exits if none
found. We need to handle the case where `--output-map` wrote the map
but no CSVs exist. The block above returns 0 when no CSVs are available.
If CSVs ARE available, it falls through to the existing POM scan mode
which does cycle checking.

Actually, the simplest approach: after writing the map, return 0
immediately. The existing check-cycles invocation (reactor.yml:578) is
a separate step — it doesn't need `--output-map`. The map generation
step and the cycle-checking step are independent.

Replace the fall-through logic above with just `return 0` after writing:

```python
    print(f'Artifact map: {len(art_map)} artifacts from {len(repos)} repos → {args.output_map}',
          file=sys.stderr)
    return 0
```

- [ ] **Step 5: Run test to verify it passes**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep 'output-map'`
Expected: PASS

- [ ] **Step 6: Write test — collision handling**

```python
@test('check-cycles: --output-map collision excludes artifact from map')
def _():
    with tempfile.TemporaryDirectory() as td:
        # Two repos producing the same artifactId
        create_mock_repo(td, 'alpha', [('shared', 'common-utils')])
        create_mock_repo(td, 'beta', [('shared', 'common-utils')])
        pipeline_path = create_pipeline_yaml(td, [
            ('L1', [['alpha']]),
            ('L2', [['beta']]),
        ])
        map_path = os.path.join(td, 'artifact-map.json')
        result = subprocess.run(
            ['python3', CHECK_CYCLES, '--scan-poms', td,
             '--output-map', map_path,
             '--pipeline', pipeline_path,
             '--group', 'io.test'],
            capture_output=True, text=True
        )
        with open(map_path) as f:
            art_map = json.load(f)
        assert 'common-utils' not in art_map, 'colliding artifact should be excluded'
```

- [ ] **Step 7: Run test to verify it passes**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep 'collision'`
Expected: PASS (collision handling already in `build_artifact_map()`)

- [ ] **Step 8: Write test — missing pom.xml skipped**

```python
@test('check-cycles: --output-map skips repos without pom.xml')
def _():
    with tempfile.TemporaryDirectory() as td:
        create_mock_repo(td, 'valid', [('mod-a', 'valid-mod-a')])
        # Create a bare directory (no pom.xml)
        os.makedirs(os.path.join(td, 'nopom'))
        pipeline_path = create_pipeline_yaml(td, [
            ('L1', [['valid', 'nopom']]),
        ])
        map_path = os.path.join(td, 'artifact-map.json')
        result = subprocess.run(
            ['python3', CHECK_CYCLES, '--scan-poms', td,
             '--output-map', map_path,
             '--pipeline', pipeline_path,
             '--group', 'io.test'],
            capture_output=True, text=True
        )
        with open(map_path) as f:
            art_map = json.load(f)
        assert 'valid-mod-a' in art_map
        assert len(art_map) == 1  # only valid repo's artifact
```

- [ ] **Step 9: Run test to verify it passes**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep 'without pom'`
Expected: PASS

- [ ] **Step 10: Write test — group format conversion (slash to dot)**

```python
@test('check-cycles: --output-map accepts slash-form group')
def _():
    with tempfile.TemporaryDirectory() as td:
        create_mock_repo(td, 'myrepo', [('core', 'myrepo-core')], group_id='io.myorg')
        pipeline_path = create_pipeline_yaml(td, [('L1', [['myrepo']])])
        map_path = os.path.join(td, 'artifact-map.json')
        result = subprocess.run(
            ['python3', CHECK_CYCLES, '--scan-poms', td,
             '--output-map', map_path,
             '--pipeline', pipeline_path,
             '--group', 'io/myorg'],
            capture_output=True, text=True
        )
        assert result.returncode == 0, f'failed: {result.stderr}'
        with open(map_path) as f:
            art_map = json.load(f)
        assert 'myrepo-core' in art_map
```

- [ ] **Step 11: Run test to verify it passes**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep 'slash-form'`
Expected: PASS

- [ ] **Step 12: Commit Batch 1**

```bash
git add scripts/check-cycles.py tests/test-ci-scripts.py
git commit -m "feat(#100): add --output-map mode to check-cycles.py

Generates artifact→repo→level JSON map from pipeline YAML and POM scan.
Reuses existing scan_artifacts() and build_artifact_map() — no new POM
parsing code. Bypasses CSV requirement when --pipeline is provided.
Write-before-check ordering ensures map is available even on non-zero exit.

Refs #100

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

---

## Batch 2: Cross-level detection rewrite

### Task 2: Rewrite detect-cross-level-deps.py for JSON map

**Files:**
- Modify: `scripts/detect-cross-level-deps.py` (rewrite to use JSON
  map, remove heuristic, add same-level-different-stack check)
- Modify: `tests/test-ci-scripts.py` (add detection tests)

**Interfaces:**
- Consumes: JSON artifact map from Task 1
  (`{artifactId: {"repo": str, "level": str}}`)
- Produces: stdout output of `-pl !mod1,!mod2,...` or empty string;
  exit code 0 always (safe default). Used by Task 3's build-level.sh
  hook.

- [ ] **Step 1: Write test fixture — helper to add dependencies to modules**

Add to `tests/test-ci-scripts.py` after the `create_pipeline_yaml`
helper:

```python
def add_module_deps(repo_dir, module_name, deps, group_id='io.test'):
    """Add dependencies to a module's pom.xml.

    deps: list of artifactId strings
    """
    mod_pom = os.path.join(repo_dir, module_name, 'pom.xml')
    tree = ET.parse(mod_pom)
    root = tree.getroot()
    ns = 'http://maven.apache.org/POM/4.0.0'
    deps_el = ET.SubElement(root, f'{{{ns}}}dependencies')
    for dep_aid in deps:
        dep_el = ET.SubElement(deps_el, f'{{{ns}}}dependency')
        gid_el = ET.SubElement(dep_el, f'{{{ns}}}groupId')
        gid_el.text = group_id
        aid_el = ET.SubElement(dep_el, f'{{{ns}}}artifactId')
        aid_el.text = dep_aid
    tree.write(mod_pom, xml_declaration=True)
```

Add `import xml.etree.ElementTree as ET` near the top of the file if
not already present.

- [ ] **Step 2: Write failing test — later-level dependency excluded**

```python
@test('detect-deps: module depending on later-level artifact is excluded')
def _():
    with tempfile.TemporaryDirectory() as td:
        engine_dir = create_mock_repo(td, 'engine', [
            ('engine-core', 'engine-core'),
            ('ras-adapter', 'ras-adapter'),
        ])
        add_module_deps(engine_dir, 'ras-adapter', ['ras-core'])

        art_map = {
            'engine-core': {'repo': 'engine', 'level': 'L3'},
            'ras-adapter': {'repo': 'engine', 'level': 'L3'},
            'ras-core': {'repo': 'ras', 'level': 'L4'},
        }
        map_path = os.path.join(td, 'artifact-map.json')
        with open(map_path, 'w') as f:
            json.dump(art_map, f)

        result = subprocess.run(
            ['python3', DETECT_DEPS,
             '--level', 'L3', '--repos', 'engine',
             '--artifact-group', 'io/test',
             '--artifact-map', map_path],
            capture_output=True, text=True, cwd=td
        )
        assert result.returncode == 0
        assert '-pl !ras-adapter' in result.stdout, f'got: {result.stdout!r}'
```

- [ ] **Step 3: Run test to verify it fails**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep 'later-level'`
Expected: FAIL — the existing script uses CSV format, not JSON

- [ ] **Step 4: Rewrite detect-cross-level-deps.py**

Replace the entire file with the JSON-based implementation:

```python
#!/usr/bin/env python3
"""
detect-cross-level-deps.py — auto-detect modules with dependencies on
later-level repos or same-level repos in a different stack.

Reads a pre-computed artifact→repo→level JSON map (from check-cycles.py
--output-map) and scans module POMs for dependencies that cannot be
satisfied at the current build level.

If the artifact map is unavailable, exits 0 (no exclusions — safe default).
Cache-aware: skips exclusion when the dependency artifact already exists
in the local Maven cache.

Usage:
  python3 scripts/detect-cross-level-deps.py \
    --level L3 \
    --repos "engine" \
    --artifact-group "io/casehub" \
    --cache-path "~/.m2/repository" \
    --artifact-map /tmp/artifact-map.json

Output: -pl !ras-adapter,!goal-adapter   (or empty string)
"""

import argparse
import json
import os
import re
import sys
import xml.etree.ElementTree as ET

POM_NS = {'m': 'http://maven.apache.org/POM/4.0.0'}


def load_artifact_map(path):
    """Load JSON artifact map: artifactId → {repo, level}."""
    if not path or not os.path.isfile(path):
        return {}
    try:
        with open(path) as f:
            return json.load(f)
    except (json.JSONDecodeError, OSError):
        return {}


def parse_level_num(level_str):
    """Extract numeric level from 'L3' → 3."""
    return int(re.sub(r'\D', '', level_str))


def get_modules(repo_dir):
    """Read <module> entries from a repo's root pom.xml."""
    pom = os.path.join(repo_dir, 'pom.xml')
    if not os.path.isfile(pom):
        return []
    try:
        tree = ET.parse(pom)
    except ET.ParseError:
        return []
    modules = []
    for mod in tree.findall('.//m:modules/m:module', POM_NS):
        if mod.text:
            modules.append(mod.text)
    if not modules:
        for mod in tree.findall('.//modules/module'):
            if mod.text:
                modules.append(mod.text)
    return modules


def get_dependencies(pom_path, group_id):
    """Extract dependency artifactIds matching the given groupId."""
    if not os.path.isfile(pom_path):
        return []
    try:
        tree = ET.parse(pom_path)
    except ET.ParseError:
        return []
    deps = []
    for dep in tree.findall('.//m:dependencies/m:dependency', POM_NS):
        gid = dep.find('m:groupId', POM_NS)
        aid = dep.find('m:artifactId', POM_NS)
        if gid is not None and aid is not None and gid.text == group_id and aid.text:
            deps.append(aid.text)
    for dep in tree.findall('.//dependencies/dependency'):
        gid = dep.find('groupId')
        aid = dep.find('artifactId')
        if gid is not None and aid is not None and gid.text == group_id and aid.text:
            if aid.text not in deps:
                deps.append(aid.text)
    return deps


def detect_violations(repo_dir, repo_name, modules, current_level,
                      current_repos, artifact_map, group_id, cache_path):
    """Find modules with deps on later-level or same-level-different-stack repos."""
    violations = []
    for mod in modules:
        mod_pom = os.path.join(repo_dir, mod, 'pom.xml')
        if not os.path.isfile(mod_pom):
            continue
        deps = get_dependencies(mod_pom, group_id)
        for dep_artifact in deps:
            info = artifact_map.get(dep_artifact)
            if not info:
                continue
            dep_repo = info['repo']
            dep_level = parse_level_num(info['level'])
            if dep_repo == repo_name:
                continue
            if cache_path:
                cache_artifact_path = os.path.join(
                    cache_path, group_id.replace('.', '/'), dep_artifact)
                if os.path.isdir(cache_artifact_path):
                    continue
            if dep_level > current_level:
                violations.append((mod, dep_artifact, dep_repo, info['level']))
                break
            if dep_level == current_level and dep_repo not in current_repos:
                violations.append((mod, dep_artifact, dep_repo, info['level']))
                break
    return violations


def main():
    parser = argparse.ArgumentParser(description='Detect cross-level dependency violations')
    parser.add_argument('--level', required=True, help='Current level (e.g. L3)')
    parser.add_argument('--repos', required=True, help='Space-separated repo directories')
    parser.add_argument('--artifact-group', default='io/casehub', help='Artifact group path')
    parser.add_argument('--artifact-map', default='', help='Path to artifact-map.json')
    parser.add_argument('--cache-path', default='', help='Build cache path')
    args = parser.parse_args()

    artifact_map = load_artifact_map(args.artifact_map)
    if not artifact_map:
        sys.exit(0)

    current_level = parse_level_num(args.level)
    group_id = args.artifact_group.replace('/', '.')
    cache_path = os.path.expanduser(args.cache_path) if args.cache_path else ''
    current_repos = set(args.repos.split())

    all_violations = []
    for repo in args.repos.split():
        if repo == '.':
            continue
        modules = get_modules(repo)
        violations = detect_violations(
            repo, repo, modules, current_level, current_repos,
            artifact_map, group_id, cache_path)
        all_violations.extend(violations)

    if all_violations:
        mod_names = sorted(set(v[0] for v in all_violations))
        exclusion = '-pl ' + ','.join(f'!{m}' for m in mod_names)
        for mod, dep, dep_repo, dep_level in all_violations:
            print(f'::notice::Cross-level dep: {mod} depends on {dep} '
                  f'(from {dep_repo} at {dep_level}) — auto-excluded',
                  file=sys.stderr)
        print(exclusion)


if __name__ == '__main__':
    main()
```

- [ ] **Step 5: Run test to verify it passes**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep 'later-level'`
Expected: PASS

- [ ] **Step 6: Write test — own-repo dependency not excluded**

```python
@test('detect-deps: own-repo dependency not excluded')
def _():
    with tempfile.TemporaryDirectory() as td:
        engine_dir = create_mock_repo(td, 'engine', [
            ('engine-core', 'engine-core'),
            ('engine-api', 'engine-api'),
        ])
        add_module_deps(engine_dir, 'engine-api', ['engine-core'])

        art_map = {
            'engine-core': {'repo': 'engine', 'level': 'L3'},
            'engine-api': {'repo': 'engine', 'level': 'L3'},
        }
        map_path = os.path.join(td, 'artifact-map.json')
        with open(map_path, 'w') as f:
            json.dump(art_map, f)

        result = subprocess.run(
            ['python3', DETECT_DEPS,
             '--level', 'L3', '--repos', 'engine',
             '--artifact-group', 'io/test',
             '--artifact-map', map_path],
            capture_output=True, text=True, cwd=td
        )
        assert result.stdout.strip() == '', f'should not exclude own-repo: {result.stdout!r}'
```

- [ ] **Step 7: Run test to verify it passes**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep 'own-repo'`
Expected: PASS

- [ ] **Step 8: Write test — prior-level dependency not excluded**

```python
@test('detect-deps: prior-level dependency not excluded')
def _():
    with tempfile.TemporaryDirectory() as td:
        engine_dir = create_mock_repo(td, 'engine', [
            ('engine-core', 'engine-core'),
        ])
        add_module_deps(engine_dir, 'engine-core', ['platform-api'])

        art_map = {
            'engine-core': {'repo': 'engine', 'level': 'L3'},
            'platform-api': {'repo': 'platform', 'level': 'L0'},
        }
        map_path = os.path.join(td, 'artifact-map.json')
        with open(map_path, 'w') as f:
            json.dump(art_map, f)

        result = subprocess.run(
            ['python3', DETECT_DEPS,
             '--level', 'L3', '--repos', 'engine',
             '--artifact-group', 'io/test',
             '--artifact-map', map_path],
            capture_output=True, text=True, cwd=td
        )
        assert result.stdout.strip() == '', f'should not exclude prior-level: {result.stdout!r}'
```

- [ ] **Step 9: Write test — same-level different-stack excluded**

```python
@test('detect-deps: same-level different-stack dependency excluded')
def _():
    with tempfile.TemporaryDirectory() as td:
        engine_dir = create_mock_repo(td, 'engine', [
            ('engine-core', 'engine-core'),
            ('work-bridge', 'work-bridge'),
        ])
        add_module_deps(engine_dir, 'work-bridge', ['work-api'])

        art_map = {
            'engine-core': {'repo': 'engine', 'level': 'L3'},
            'work-bridge': {'repo': 'engine', 'level': 'L3'},
            'work-api': {'repo': 'work', 'level': 'L3'},
        }
        map_path = os.path.join(td, 'artifact-map.json')
        with open(map_path, 'w') as f:
            json.dump(art_map, f)

        result = subprocess.run(
            ['python3', DETECT_DEPS,
             '--level', 'L3', '--repos', 'engine',
             '--artifact-group', 'io/test',
             '--artifact-map', map_path],
            capture_output=True, text=True, cwd=td
        )
        assert '-pl !work-bridge' in result.stdout, f'should exclude different-stack: {result.stdout!r}'
```

- [ ] **Step 10: Write test — cache-aware skip**

```python
@test('detect-deps: cached artifact skips exclusion')
def _():
    with tempfile.TemporaryDirectory() as td:
        engine_dir = create_mock_repo(td, 'engine', [
            ('ras-adapter', 'ras-adapter'),
        ])
        add_module_deps(engine_dir, 'ras-adapter', ['ras-core'])

        # Simulate ras-core in .m2 cache
        cache_dir = os.path.join(td, 'cache')
        os.makedirs(os.path.join(cache_dir, 'io', 'test', 'ras-core', '1.0'))

        art_map = {
            'ras-adapter': {'repo': 'engine', 'level': 'L3'},
            'ras-core': {'repo': 'ras', 'level': 'L4'},
        }
        map_path = os.path.join(td, 'artifact-map.json')
        with open(map_path, 'w') as f:
            json.dump(art_map, f)

        result = subprocess.run(
            ['python3', DETECT_DEPS,
             '--level', 'L3', '--repos', 'engine',
             '--artifact-group', 'io/test',
             '--cache-path', cache_dir,
             '--artifact-map', map_path],
            capture_output=True, text=True, cwd=td
        )
        assert result.stdout.strip() == '', f'should skip when cached: {result.stdout!r}'
```

- [ ] **Step 11: Write test — no artifact map exits cleanly**

```python
@test('detect-deps: missing artifact map produces no exclusions')
def _():
    with tempfile.TemporaryDirectory() as td:
        create_mock_repo(td, 'engine', [('engine-core', 'engine-core')])
        result = subprocess.run(
            ['python3', DETECT_DEPS,
             '--level', 'L3', '--repos', 'engine',
             '--artifact-group', 'io/test',
             '--artifact-map', '/nonexistent/path.json'],
            capture_output=True, text=True, cwd=td
        )
        assert result.returncode == 0
        assert result.stdout.strip() == ''
```

- [ ] **Step 12: Write test — multiple modules excluded**

```python
@test('detect-deps: multiple modules excluded, sorted and comma-separated')
def _():
    with tempfile.TemporaryDirectory() as td:
        engine_dir = create_mock_repo(td, 'engine', [
            ('engine-core', 'engine-core'),
            ('ras-adapter', 'ras-adapter'),
            ('goal-adapter', 'goal-adapter'),
        ])
        add_module_deps(engine_dir, 'ras-adapter', ['ras-core'])
        add_module_deps(engine_dir, 'goal-adapter', ['goal-api'])

        art_map = {
            'engine-core': {'repo': 'engine', 'level': 'L3'},
            'ras-adapter': {'repo': 'engine', 'level': 'L3'},
            'goal-adapter': {'repo': 'engine', 'level': 'L3'},
            'ras-core': {'repo': 'ras', 'level': 'L4'},
            'goal-api': {'repo': 'goal', 'level': 'L5'},
        }
        map_path = os.path.join(td, 'artifact-map.json')
        with open(map_path, 'w') as f:
            json.dump(art_map, f)

        result = subprocess.run(
            ['python3', DETECT_DEPS,
             '--level', 'L3', '--repos', 'engine',
             '--artifact-group', 'io/test',
             '--artifact-map', map_path],
            capture_output=True, text=True, cwd=td
        )
        assert result.stdout.strip() == '-pl !goal-adapter,!ras-adapter', f'got: {result.stdout!r}'
```

- [ ] **Step 13: Run all detection tests**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep 'detect-deps'`
Expected: all PASS

- [ ] **Step 14: Commit Batch 2**

```bash
git add scripts/detect-cross-level-deps.py tests/test-ci-scripts.py
git commit -m "feat(#100): rewrite detect-cross-level-deps.py for JSON artifact map

Replaces CSV-based artifact mapping with JSON map from check-cycles.py.
Removes heuristic infer_repo_from_artifact() — requires pre-computed map.
Adds same-level-different-stack exclusion (parallel runners).
Cache-aware: skips exclusion when artifact is in .m2.
Missing map → no exclusions (safe default).

Refs #100

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

---

## Batch 3: Workflow wiring

### Task 3: Wire artifact map through reactor.yml, build-level.yml, build-level.sh

**Files:**
- Modify: `.github/workflows/reactor.yml` (prepare job: submodule init,
  map generation, cache save)
- Modify: `.github/workflows/build-level.yml` (cache restore, env var)
- Modify: `scripts/build-level.sh` (pass `--artifact-map` to detect
  script, remove `--pipeline`)

**Interfaces:**
- Consumes: `check-cycles.py --output-map` from Task 1,
  `detect-cross-level-deps.py --artifact-map` from Task 2
- Produces: end-to-end pipeline where artifact map flows from prepare
  to level jobs via Actions cache

- [ ] **Step 1: Add artifact map steps to reactor.yml prepare job**

In `.github/workflows/reactor.yml`, add three steps after the
"Check dependency graph for cycles" step (line 578-579), before the
"Validate pipeline consistency" step (line 581):

```yaml
      - name: Init all submodules for artifact map
        if: hashFiles('.gitmodules') != ''
        run: git submodule update --init --depth=1

      - name: Compute artifact map cache key
        if: hashFiles('.gitmodules') != ''
        id: map-key
        run: |
          echo "hash=$(git ls-tree HEAD | grep '^160000' | awk '{print $3, $4}' | sort | sha256sum | cut -d' ' -f1)" >> $GITHUB_OUTPUT

      - name: Generate artifact map
        if: hashFiles('.gitmodules') != '' && steps.map-key.outputs.hash != ''
        continue-on-error: true
        run: |
          python3 .overunity/scripts/check-cycles.py \
            --scan-poms . \
            --output-map /tmp/artifact-map.json \
            --pipeline "${{ needs.read-config.outputs.pipeline-path }}" \
            --group "${{ needs.read-config.outputs.artifact-group }}"

      - name: Save artifact map to cache
        if: hashFiles('.gitmodules') != '' && steps.map-key.outputs.hash != ''
        uses: actions/cache/save@v4
        with:
          path: /tmp/artifact-map.json
          key: artifact-map-${{ steps.map-key.outputs.hash }}
        continue-on-error: true
```

Note: the "Init all submodules for artifact map" step uses `--depth=1`
(shallow) and runs only in prepare (skipped on resume). The existing
`update-submodules.sh` step later handles depth updates.

- [ ] **Step 2: Add cache restore to build-level.yml**

In `.github/workflows/build-level.yml`, add two steps before the
"Build" step (line 184), after "Configure Maven settings" (line 165):

```yaml
      - name: Compute artifact map cache key
        id: map-key
        run: |
          if [ -f .gitmodules ]; then
            echo "hash=$(git ls-tree HEAD | grep '^160000' | awk '{print $3, $4}' | sort | sha256sum | cut -d' ' -f1)" >> $GITHUB_OUTPUT
          fi
      - name: Restore artifact map
        if: steps.map-key.outputs.hash != ''
        uses: actions/cache/restore@v4
        with:
          path: /tmp/artifact-map.json
          key: artifact-map-${{ steps.map-key.outputs.hash }}
        continue-on-error: true
```

Add `OVERUNITY_ARTIFACT_MAP` to the Build step's env block (line 185):

```yaml
      - name: Build
        env:
          GH_TOKEN: ${{ secrets.GH_PAT }}
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          GH_PACKAGES_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          CI_DASHBOARD_TOKEN: ${{ secrets.DASHBOARD_TOKEN }}
          OVERUNITY_ARTIFACT_MAP: /tmp/artifact-map.json
```

- [ ] **Step 3: Update build-level.sh hook**

In `scripts/build-level.sh`, update the cross-level detection block
(lines 185-200). Replace:

```bash
# Auto-detect cross-level dependency violations
PIPELINE_PATH="${OVERUNITY_PIPELINE:-pipeline.yaml}"
if [ -f "$PIPELINE_PATH" ] && [ -f "$SCRIPTS_PATH/detect-cross-level-deps.py" ]; then
  CROSS_LEVEL_EXCL=$(python3 "$SCRIPTS_PATH/detect-cross-level-deps.py" \
    --pipeline "$PIPELINE_PATH" --level "$LEVEL" --repos "$REPOS" \
    --artifact-group "${ARTIFACT_GROUP:-}" --cache-path "$CACHE_PATH" || true)
```

With:

```bash
# Auto-detect cross-level dependency violations
ARTIFACT_MAP="${OVERUNITY_ARTIFACT_MAP:-}"
if [ -f "$SCRIPTS_PATH/detect-cross-level-deps.py" ]; then
  CROSS_LEVEL_EXCL=$(python3 "$SCRIPTS_PATH/detect-cross-level-deps.py" \
    --level "$LEVEL" --repos "$REPOS" \
    --artifact-group "${ARTIFACT_GROUP:-}" --cache-path "$CACHE_PATH" \
    --artifact-map "${ARTIFACT_MAP}" || true)
```

The rest of the merge logic (lines 192-200) stays unchanged — it already
correctly merges the exclusion output into `BUILD_EXTRA`.

- [ ] **Step 4: Run full test suite**

Run: `python3 tests/test-ci-scripts.py`
Expected: All tests pass (including all new tests from Batches 1-2)

- [ ] **Step 5: Validate workflow YAML**

Run: `actionlint .github/workflows/reactor.yml .github/workflows/build-level.yml`
(if actionlint is available; skip if not installed)

- [ ] **Step 6: Commit Batch 3**

```bash
git add .github/workflows/reactor.yml .github/workflows/build-level.yml scripts/build-level.sh
git commit -m "feat(#100): wire artifact map through CI pipeline

Prepare job: shallow submodule init + check-cycles.py --output-map
generates artifact→repo→level JSON, cached with git-ls-tree hash.
Level jobs: restore from Actions cache, pass via OVERUNITY_ARTIFACT_MAP
to build-level.sh. Self-sufficient cache key — no prepare→level output
dependency, works on resume.

Refs #100

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

---

## References

- [2026-12-06-cross-level-dep-detection-design.md] — design spec
- [scripts/check-cycles.py:96-175] — scan_artifacts(), build_artifact_map()
- [scripts/check-cycles.py:276-370] — main() that needs --output-map path
- [scripts/detect-cross-level-deps.py] — existing 204-line script to rewrite
- [scripts/providers/maven/heal_resume.py:76-92] — find_repo_level()
- [scripts/build-level.sh:185-200] — existing detection hook
- [.github/workflows/reactor.yml:526-658] — prepare job
- [.github/workflows/build-level.yml:58-195] — level job
- [tests/test-ci-scripts.py] — test file (6054 lines, custom @test runner)
- [GitHub #100] — focal issue
