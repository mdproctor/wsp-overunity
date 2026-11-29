# generate-slices.py Config-Driven Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Focal issue:** #3 — BLOCKER: generate-slices.py hardcoded to casehub
**Issue group:** #3

**Goal:** Remove all hardcoded casehub references from
`scripts/generate-slices.py` so any project can use test slicing by
configuring `artifact-group` and `org` in `overunity.yaml`.

**Architecture:** Add `--config` flag to parse `overunity.yaml`. Thread
`group_id` (from `build.artifact-group`, slash→dot converted) and `org`
through all functions that currently hardcode casehub values. Rename
`get_casehub_deps` → `get_project_deps`.

**Tech Stack:** Python 3, xml.etree.ElementTree, PyYAML

## Global Constraints

- `artifact-group` in config uses slash form (`io/myorg`); convert to
  dot form (`io.myorg`) for Maven groupId matching
- In `--dry-run` mode, missing config is tolerated (empty group_id skips
  dep filtering, empty org uses placeholder naming)
- When generating real POMs (not dry-run), config must exist and both
  `artifact-group` and `org` must be non-empty
- No changes to `read-config.py`, `overunity.yaml` schema, or any other
  script

---

## Batch 1: Config loading and function parameterization

### Task 1: Add config loading and parameterize all functions

**Files:**
- Modify: `scripts/generate-slices.py`
- Test: `tests/test-ci-scripts.py`

**Interfaces:**
- Produces:
  - `load_config(path: str) -> tuple[str, str]` — returns `(group_id, org)`.
    `group_id` is dot-form (`io.myorg`), `org` is raw string.
  - `get_project_deps(module_dir: str, group_id: str) -> set[str]` —
    replaces `get_casehub_deps`. Returns empty set when `group_id` is empty.
  - `build_dependency_graph(repo_dir: str, modules: list[str], group_id: str) -> tuple`
  - `generate_aggregator_pom(artifact_id: str, name: str, modules: list, repo_dir: str, group_id: str) -> str`
  - `process_level(level: dict, repo_root: str, output_dir: str, dry_run: bool, group_id: str, org: str) -> dict | None`

- [ ] **Step 1: Write failing tests for config loading and parameterized functions**

Add these tests to `tests/test-ci-scripts.py` before the `# ── Summary`
section. They import functions directly from `generate-slices.py`.

```python
# ── generate-slices config-driven tests ─────────────────────────

sys.path.insert(0, os.path.join(REPO_ROOT, 'scripts'))
import importlib.util as _ilu
_gs_spec = _ilu.spec_from_file_location('generate_slices',
    os.path.join(REPO_ROOT, 'scripts', 'generate-slices.py'))
_gs = _ilu.module_from_spec(_gs_spec)
_gs_spec.loader.exec_module(_gs)


@test('generate-slices: load_config reads artifact-group and org')
def _():
    config_path = os.path.join(SCRIPT_DIR, 'fixtures', 'sample-overunity.yaml')
    group_id, org = _gs.load_config(config_path)
    assert group_id == 'io.testorg', f'expected io.testorg, got {group_id}'
    assert org == 'testorg', f'expected testorg, got {org}'


@test('generate-slices: load_config returns empty strings for missing file')
def _():
    group_id, org = _gs.load_config('/nonexistent/overunity.yaml')
    assert group_id == '', f'expected empty group_id, got {group_id}'
    assert org == '', f'expected empty org, got {org}'


@test('generate-slices: get_project_deps filters by group_id')
def _():
    with tempfile.TemporaryDirectory() as tmpdir:
        make_temp_repo(tmpdir, 'myrepo', [
            {'name': 'api', 'has_tests': True, 'deps': ['example-myrepo-core']},
            {'name': 'core', 'has_tests': True},
        ])
        mod_dir = os.path.join(tmpdir, 'myrepo', 'api')
        deps = _gs.get_project_deps(mod_dir, 'io.example')
        assert 'example-myrepo-core' in deps, f'expected core dep, got {deps}'
        deps_wrong = _gs.get_project_deps(mod_dir, 'io.other')
        assert len(deps_wrong) == 0, f'wrong groupId should find no deps, got {deps_wrong}'


@test('generate-slices: get_project_deps returns empty set when group_id empty')
def _():
    with tempfile.TemporaryDirectory() as tmpdir:
        make_temp_repo(tmpdir, 'myrepo', [
            {'name': 'api', 'has_tests': True, 'deps': ['example-myrepo-core']},
            {'name': 'core', 'has_tests': True},
        ])
        mod_dir = os.path.join(tmpdir, 'myrepo', 'api')
        deps = _gs.get_project_deps(mod_dir, '')
        assert len(deps) == 0, f'empty group_id should return empty set, got {deps}'


@test('generate-slices: generate_aggregator_pom uses config group_id')
def _():
    pom = _gs.generate_aggregator_pom(
        'myorg-platform-aggregator-base', 'Myorg :: Platform :: Base',
        ['mod-a', 'mod-b'], 'platform', 'io.myorg')
    assert '<groupId>io.myorg</groupId>' in pom, f'expected io.myorg groupId in POM'
    assert 'io.casehub' not in pom, f'casehub should not appear in POM'


@test('generate-slices: process_level uses org for artifact naming')
def _():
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
        assert '<groupId>io.myorg</groupId>' in content, \
            'base POM should use io.myorg groupId'
        assert 'myorg-platform-aggregator-base' in content, \
            f'base POM artifactId should use org prefix, got: {content}'
        assert 'Myorg :: Platform :: Base' in content, \
            f'base POM name should use org title, got: {content}'
        assert 'casehub' not in content.lower(), \
            f'no casehub references should remain in generated POM'


@test('generate-slices: dry-run with missing config succeeds')
def _():
    with tempfile.TemporaryDirectory() as tmpdir:
        make_temp_repo(tmpdir, 'platform', [
            {'name': 'api', 'has_tests': True},
            {'name': 'core', 'has_tests': True},
        ])
        level = {'id': 'L0', 'repos': ['platform'], 'slices': 2}
        result = _gs.process_level(level, tmpdir, tmpdir, True, '', '')
        assert result is not None, 'dry-run should succeed with empty config'
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep -E 'generate-slices|FAIL'`
Expected: FAIL — `load_config` does not exist, `get_project_deps` does
not exist, `generate_aggregator_pom` has wrong signature, `process_level`
has wrong signature.

- [ ] **Step 3: Implement config loading**

Add `load_config` function to `scripts/generate-slices.py` after the
imports and before `parse_modules`:

```python
def load_config(config_path):
    """Load artifact-group and org from overunity.yaml.

    Returns (group_id, org) where group_id is dot-form (io.myorg).
    Returns ('', '') if the file doesn't exist.
    """
    if not os.path.isfile(config_path):
        return '', ''
    try:
        import yaml
    except ImportError:
        return '', ''
    with open(config_path) as f:
        raw = yaml.safe_load(f) or {}
    artifact_group = raw.get('build', {}).get('artifact-group', '')
    group_id = artifact_group.replace('/', '.') if artifact_group else ''
    org = raw.get('org', '')
    return group_id, org
```

- [ ] **Step 4: Rename and parameterize `get_casehub_deps`**

Rename `get_casehub_deps` to `get_project_deps` and add `group_id`
parameter. Update the function body:

```python
def get_project_deps(module_dir, group_id):
    """Get dependency artifactIds matching group_id from a module's pom.xml."""
    if not group_id:
        return set()
    pom_path = os.path.join(module_dir, 'pom.xml')
    if not os.path.isfile(pom_path):
        return set()
    try:
        tree = ET.parse(pom_path)
        deps = set()
        for dep in tree.findall('.//m:dependencies/m:dependency', NS):
            g = dep.find('m:groupId', NS)
            a = dep.find('m:artifactId', NS)
            if g is not None and a is not None and g.text == group_id:
                deps.add(a.text)
        return deps
    except ET.ParseError:
        return set()
```

- [ ] **Step 5: Update `build_dependency_graph` to accept `group_id`**

Change signature and the call to `get_project_deps`:

```python
def build_dependency_graph(repo_dir, modules, group_id):
    # ... (existing code unchanged until the dep-collection loop)
    for mod in modules:
        mod_dir = os.path.join(repo_dir, mod)
        deps = get_project_deps(mod_dir, group_id)
        # ... rest unchanged
```

- [ ] **Step 6: Update `generate_aggregator_pom` to accept `group_id`**

Change signature and replace the hardcoded `<groupId>io.casehub</groupId>`:

```python
def generate_aggregator_pom(artifact_id, name, modules, repo_dir, group_id):
    # ... existing module_entries code unchanged ...
    return f'''<?xml version="1.0" encoding="UTF-8"?>
<!-- AUTO-GENERATED by generate-slices.py — do not edit manually.
     Modules are assigned dynamically from the repo's pom.xml at build time.
     To change the slice count, edit docs/pipeline.yaml (slices: N). -->
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>

  <groupId>{group_id}</groupId>
  <artifactId>{artifact_id}</artifactId>
  <version>0.4-SNAPSHOT</version>
  <packaging>pom</packaging>

  <name>{name}</name>

  <modules>
{{chr(10).join(module_entries)}}
  </modules>
</project>
'''
```

- [ ] **Step 7: Update `process_level` to accept and use `group_id` and `org`**

Change signature and all call sites within the function:

```python
def process_level(level, repo_root, output_dir, dry_run, group_id, org):
    # ... existing code until build_dependency_graph call ...
    artifact_to_module, dependents, deps_of = build_dependency_graph(
        repo_dir, modules, group_id)
    # ... existing code until POM generation ...

    # Base POM
    base_sorted = topo_sort(base_modules, deps_of)
    base_pom = generate_aggregator_pom(
        f'{org}-{repo_name}-aggregator-base',
        f'{org.title()} :: {repo_name.title()} :: Base',
        base_sorted, repo_name, group_id)

    # Slice POMs
    for i, slice_mods in enumerate(slices):
        label = SLICE_LABELS[i]
        slice_pom = generate_aggregator_pom(
            f'{org}-{repo_name}-aggregator-slice-{label}',
            f'{org.title()} :: {repo_name.title()} :: Slice {label.upper()}',
            slice_mods, repo_name, group_id)
```

- [ ] **Step 8: Update `main()` to load config and thread values**

Add `--config` argument and load config in `main()`:

```python
def main():
    parser = argparse.ArgumentParser(description='Generate dynamic slice aggregator POMs')
    parser.add_argument('--dry-run', action='store_true',
                        help='Print assignments without writing POMs')
    parser.add_argument('--level', type=str, default=None,
                        help='Process only this level (e.g. L0)')
    parser.add_argument('--pipeline', type=str, default='docs/pipeline.yaml',
                        help='Path to pipeline.yaml')
    parser.add_argument('--output', type=str, default='build',
                        help='Output directory for aggregator POMs')
    parser.add_argument('--config', type=str, default='overunity.yaml',
                        help='Path to overunity.yaml')
    args = parser.parse_args()

    # Load config
    group_id, org = load_config(args.config)
    if not args.dry_run and (not group_id or not org):
        print(f'ERROR: --config {args.config} must define build.artifact-group '
              f'and org (or use --dry-run)', file=sys.stderr)
        sys.exit(1)

    # ... existing yaml import and pipeline loading ...

    for level in pipeline.get('levels', []):
        if args.level and level['id'] != args.level:
            continue
        if level.get('slices'):
            result = process_level(level, repo_root, args.output,
                                   dry_run=args.dry_run,
                                   group_id=group_id, org=org)
```

- [ ] **Step 9: Run all tests**

Run: `python3 tests/test-ci-scripts.py`
Expected: All tests PASS, including the new generate-slices tests.

- [ ] **Step 10: Commit**

```bash
git add scripts/generate-slices.py tests/test-ci-scripts.py
git commit -m "fix: remove hardcoded casehub refs from generate-slices.py

Read artifact-group and org from overunity.yaml config instead of
hardcoding io.casehub groupId and casehub-* artifact naming.
Rename get_casehub_deps → get_project_deps.

Fixes #3"
```

## References

- `docs/specs/issue-003-generate-slices-casehub-hardcode/2026-11-29-generate-slices-config-driven-design.md` — design spec
- `scripts/generate-slices.py` — file being modified
- `scripts/read-config.py` — config parser (artifact-group format reference)
- `tests/test-ci-scripts.py` — test file (existing patterns, `make_temp_repo` fixture)
- `tests/fixtures/sample-overunity.yaml` — test config fixture (has `artifact-group: io/testorg`, `org: testorg`)
- `docs/configuration.md` — config schema docs
- GitHub #3 — BLOCKER: generate-slices.py hardcoded to casehub
