# POM Scan False Positives Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Focal issue:** #75 — POM scan false positives from worktrees and naming collisions
**Issue group:** #75

**Goal:** Eliminate false positives in `check-cycles.py --scan-poms` by
expanding directory skip patterns, adding groupId filtering to artifact
collection, and detecting artifact collisions across repos.

**Architecture:** Three layered fixes to `scripts/check-cycles.py`:
SKIP_PARTS expansion (defense in depth), groupId-qualified artifact
collection (correct identity semantics), and collision detection with
skip-and-warn (safe fallback for genuine conflicts). New test file
`tests/test-check-cycles.py` covers all three.

**Tech Stack:** Python 3, xml.etree.ElementTree, unittest, tempfile

## Global Constraints

- All changes in `scripts/check-cycles.py` (single file)
- New test file `tests/test-check-cycles.py`
- Tests use temporary directory trees with minimal POM files — no network,
  no real Maven repos
- `MAVEN_GROUP` default (`io.casehub`) is not changed
- Scanner must remain generic — no casehub-specific logic

---

## Batch 1: SKIP_PARTS and GroupId Filtering

### Task 1: Expand SKIP_PARTS with tests

**Files:**
- Modify: `scripts/check-cycles.py:26-30`
- Create: `tests/test-check-cycles.py`

**Interfaces:**
- Consumes: `_is_module_pom(pom: Path, repo_root: Path, declared_modules: set[str] | None) -> bool`
- Produces: Updated `SKIP_PARTS` frozenset (no API change)

- [ ] **Step 1: Create test file with SKIP_PARTS filtering tests**

```python
#!/usr/bin/env python3
"""Tests for check-cycles.py POM scanning."""
import sys
import tempfile
import textwrap
import unittest
import xml.etree.ElementTree as ET
from pathlib import Path

sys.path.insert(0, str(Path(__file__).resolve().parent.parent / 'scripts'))
from importlib import import_module
cc = import_module('check-cycles')


MINIMAL_POM = textwrap.dedent("""\
    <?xml version="1.0"?>
    <project xmlns="http://maven.apache.org/POM/4.0.0">
        <groupId>io.casehub</groupId>
        <artifactId>test-module</artifactId>
    </project>
""")


class TestIsModulePom(unittest.TestCase):

    def _make_pom(self, tmp: Path, *parts: str) -> Path:
        d = tmp
        for p in parts:
            d = d / p
        d.mkdir(parents=True, exist_ok=True)
        pom = d / 'pom.xml'
        pom.write_text(MINIMAL_POM)
        return pom

    def test_root_pom_accepted(self):
        with tempfile.TemporaryDirectory() as tmp:
            repo = Path(tmp)
            pom = repo / 'pom.xml'
            pom.write_text(MINIMAL_POM)
            self.assertTrue(cc._is_module_pom(pom, repo))

    def test_declared_module_accepted(self):
        with tempfile.TemporaryDirectory() as tmp:
            repo = Path(tmp)
            pom = self._make_pom(repo, 'core')
            self.assertTrue(cc._is_module_pom(pom, repo, {'core'}))

    def test_undeclared_module_rejected(self):
        with tempfile.TemporaryDirectory() as tmp:
            repo = Path(tmp)
            pom = self._make_pom(repo, 'stray')
            self.assertFalse(cc._is_module_pom(pom, repo, {'core'}))

    def test_skip_idea(self):
        with tempfile.TemporaryDirectory() as tmp:
            repo = Path(tmp)
            pom = self._make_pom(repo, '.idea', 'modules')
            self.assertFalse(cc._is_module_pom(pom, repo))

    def test_skip_vscode(self):
        with tempfile.TemporaryDirectory() as tmp:
            repo = Path(tmp)
            pom = self._make_pom(repo, '.vscode', 'cache')
            self.assertFalse(cc._is_module_pom(pom, repo))

    def test_skip_gradle(self):
        with tempfile.TemporaryDirectory() as tmp:
            repo = Path(tmp)
            pom = self._make_pom(repo, '.gradle', 'caches')
            self.assertFalse(cc._is_module_pom(pom, repo))

    def test_skip_settings(self):
        with tempfile.TemporaryDirectory() as tmp:
            repo = Path(tmp)
            pom = self._make_pom(repo, '.settings')
            self.assertFalse(cc._is_module_pom(pom, repo))

    def test_skip_out(self):
        with tempfile.TemporaryDirectory() as tmp:
            repo = Path(tmp)
            pom = self._make_pom(repo, 'out', 'production')
            self.assertFalse(cc._is_module_pom(pom, repo))

    def test_skip_dot_project(self):
        with tempfile.TemporaryDirectory() as tmp:
            repo = Path(tmp)
            pom = self._make_pom(repo, '.project')
            self.assertFalse(cc._is_module_pom(pom, repo))

    def test_existing_skips_still_work(self):
        with tempfile.TemporaryDirectory() as tmp:
            repo = Path(tmp)
            for skip in ['target', '.git', '.claude', 'node_modules',
                         '.mvn', 'src', '.overunity']:
                pom = self._make_pom(repo, skip, 'sub')
                self.assertFalse(cc._is_module_pom(pom, repo),
                                 f'{skip} should be skipped')


if __name__ == '__main__':
    unittest.main()
```

- [ ] **Step 2: Run tests to verify new skip patterns fail**

Run: `python3 tests/test-check-cycles.py TestIsModulePom -v`
Expected: `test_skip_idea`, `test_skip_vscode`, `test_skip_gradle`,
`test_skip_settings`, `test_skip_out`, `test_skip_dot_project` FAIL.
Others PASS.

- [ ] **Step 3: Expand SKIP_PARTS in check-cycles.py**

In `scripts/check-cycles.py`, replace the SKIP_PARTS definition:

```python
SKIP_PARTS = frozenset({
    'target', '.git', '.claude', 'node_modules', '.mvn', 'src',
    '.casehub-packages', 'worktrees', '.worktrees', 'build', 'dist',
    '.overunity', '.idea', '.vscode', '.gradle', '.settings', 'out',
    '.project',
})
```

- [ ] **Step 4: Run tests to verify all pass**

Run: `python3 tests/test-check-cycles.py TestIsModulePom -v`
Expected: All PASS

- [ ] **Step 5: Run existing test suite to check no regressions**

Run: `python3 tests/test-ci-scripts.py`
Expected: All existing tests PASS

- [ ] **Step 6: Commit**

```bash
git add tests/test-check-cycles.py scripts/check-cycles.py
git commit -m "feat(check-cycles): expand SKIP_PARTS with IDE/tool directories

Add .idea, .vscode, .gradle, .settings, out, .project to SKIP_PARTS
to prevent false positives from IDE caches and tool directories.

Refs #75

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

---

### Task 2: GroupId-qualified artifact collection with tests

**Files:**
- Modify: `scripts/check-cycles.py:95-108` (`scan_artifacts` function)
- Modify: `tests/test-check-cycles.py`

**Interfaces:**
- Consumes: `_is_module_pom`, `_get_declared_modules`, `SKIP_PARTS`
- Produces: `scan_artifacts(repo: Path, group: str) -> set[str]` (same
  signature, but now only returns artifacts matching the target groupId)

- [ ] **Step 1: Add groupId filtering tests**

Append to `tests/test-check-cycles.py`:

```python
def _write_pom(path: Path, group_id: str, artifact_id: str,
               parent_group: str | None = None, deps: list | None = None):
    """Write a minimal POM file."""
    parts = ['<?xml version="1.0"?>',
             '<project xmlns="http://maven.apache.org/POM/4.0.0">']
    if parent_group:
        parts.append(f'  <parent><groupId>{parent_group}</groupId>'
                     f'<artifactId>parent</artifactId><version>1</version></parent>')
    if group_id:
        parts.append(f'  <groupId>{group_id}</groupId>')
    parts.append(f'  <artifactId>{artifact_id}</artifactId>')
    if deps:
        parts.append('  <dependencies>')
        for g, a in deps:
            parts.append(f'    <dependency><groupId>{g}</groupId>'
                         f'<artifactId>{a}</artifactId></dependency>')
        parts.append('  </dependencies>')
    parts.append('</project>')
    path.parent.mkdir(parents=True, exist_ok=True)
    path.write_text('\n'.join(parts))


class TestScanArtifactsGroupId(unittest.TestCase):

    def test_matching_group_included(self):
        with tempfile.TemporaryDirectory() as tmp:
            repo = Path(tmp)
            _write_pom(repo / 'pom.xml', 'io.casehub', 'parent')
            _write_pom(repo / 'core' / 'pom.xml', 'io.casehub', 'core-mod')
            (repo / 'pom.xml').write_text(textwrap.dedent("""\
                <?xml version="1.0"?>
                <project xmlns="http://maven.apache.org/POM/4.0.0">
                    <groupId>io.casehub</groupId>
                    <artifactId>parent</artifactId>
                    <modules><module>core</module></modules>
                </project>
            """))
            arts = cc.scan_artifacts(repo, 'io.casehub')
            self.assertIn('core-mod', arts)
            self.assertIn('parent', arts)

    def test_different_group_excluded(self):
        with tempfile.TemporaryDirectory() as tmp:
            repo = Path(tmp)
            _write_pom(repo / 'pom.xml', 'io.casehub', 'parent')
            _write_pom(repo / 'vendor' / 'pom.xml', 'com.other', 'vendor-lib')
            (repo / 'pom.xml').write_text(textwrap.dedent("""\
                <?xml version="1.0"?>
                <project xmlns="http://maven.apache.org/POM/4.0.0">
                    <groupId>io.casehub</groupId>
                    <artifactId>parent</artifactId>
                    <modules><module>vendor</module></modules>
                </project>
            """))
            arts = cc.scan_artifacts(repo, 'io.casehub')
            self.assertNotIn('vendor-lib', arts)

    def test_inherited_group_from_parent(self):
        with tempfile.TemporaryDirectory() as tmp:
            repo = Path(tmp)
            _write_pom(repo / 'pom.xml', 'io.casehub', 'parent')
            _write_pom(repo / 'core' / 'pom.xml', '',
                       'inherited-mod', parent_group='io.casehub')
            (repo / 'pom.xml').write_text(textwrap.dedent("""\
                <?xml version="1.0"?>
                <project xmlns="http://maven.apache.org/POM/4.0.0">
                    <groupId>io.casehub</groupId>
                    <artifactId>parent</artifactId>
                    <modules><module>core</module></modules>
                </project>
            """))
            arts = cc.scan_artifacts(repo, 'io.casehub')
            self.assertIn('inherited-mod', arts)

    def test_no_group_at_all_skipped(self):
        with tempfile.TemporaryDirectory() as tmp:
            repo = Path(tmp)
            pom = repo / 'pom.xml'
            pom.write_text(textwrap.dedent("""\
                <?xml version="1.0"?>
                <project xmlns="http://maven.apache.org/POM/4.0.0">
                    <artifactId>orphan</artifactId>
                </project>
            """))
            arts = cc.scan_artifacts(repo, 'io.casehub')
            self.assertNotIn('orphan', arts)
```

- [ ] **Step 2: Run tests to verify groupId tests fail**

Run: `python3 tests/test-check-cycles.py TestScanArtifactsGroupId -v`
Expected: `test_different_group_excluded` and `test_no_group_at_all_skipped`
FAIL (current code includes them). `test_matching_group_included` and
`test_inherited_group_from_parent` may pass or fail depending on POM
structure.

- [ ] **Step 3: Add groupId filtering to scan_artifacts**

Replace the artifact collection logic in `scan_artifacts`:

```python
def scan_artifacts(repo: Path, group: str = MAVEN_GROUP) -> set[str]:
    declared_modules = _get_declared_modules(repo)
    arts: set[str] = set()
    for pom in repo.rglob('pom.xml'):
        if not _is_module_pom(pom, repo, declared_modules):
            continue
        try:
            r = ET.parse(pom).getroot()
        except ET.ParseError:
            continue
        aid = r.find(f'{NS}artifactId')
        if aid is None or not aid.text:
            continue
        gid_el = r.find(f'{NS}groupId')
        if gid_el is None or not gid_el.text:
            parent_el = r.find(f'{NS}parent')
            if parent_el is not None:
                gid_el = parent_el.find(f'{NS}groupId')
        if gid_el is None or not gid_el.text:
            print(f'  ⚠ {pom}: no resolvable groupId — skipping',
                  file=sys.stderr)
            continue
        if gid_el.text.strip() != group:
            continue
        arts.add(aid.text.strip())
    return arts
```

- [ ] **Step 4: Run tests to verify all pass**

Run: `python3 tests/test-check-cycles.py TestScanArtifactsGroupId -v`
Expected: All PASS

- [ ] **Step 5: Run full test suite**

Run: `python3 tests/test-check-cycles.py -v && python3 tests/test-ci-scripts.py`
Expected: All PASS

- [ ] **Step 6: Commit**

```bash
git add scripts/check-cycles.py tests/test-check-cycles.py
git commit -m "feat(check-cycles): filter scan_artifacts by groupId

scan_artifacts now resolves the effective groupId (own or inherited from
parent) and only collects artifacts matching the target group. Eliminates
false naming collisions between modules with different groupIds.

Refs #75

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

---

### Task 3: Collision detection with tests

**Files:**
- Modify: `scripts/check-cycles.py:278-281` (art_to_repo construction in `main`)
- Modify: `tests/test-check-cycles.py`

**Interfaces:**
- Consumes: `scan_artifacts` (now groupId-filtered from Task 2)
- Produces: `art_to_repo` dict with colliding artifacts removed, warnings
  on stderr

- [ ] **Step 1: Add collision detection tests**

Append to `tests/test-check-cycles.py`:

```python
class TestCollisionDetection(unittest.TestCase):

    def _setup_repos(self, tmp_path: Path,
                     repos: dict[str, list[tuple[str, str]]]) -> dict[str, Path]:
        """Create repo dirs with POMs. repos = {name: [(artifactId, groupId), ...]}"""
        result = {}
        for name, artifacts in repos.items():
            repo = tmp_path / name
            modules = []
            for i, (aid, gid) in enumerate(artifacts):
                mod_dir = f'mod{i}'
                modules.append(mod_dir)
                _write_pom(repo / mod_dir / 'pom.xml', gid, aid)
            mod_xml = ''.join(f'<module>{m}</module>' for m in modules)
            (repo / 'pom.xml').write_text(
                f'<?xml version="1.0"?>'
                f'<project xmlns="http://maven.apache.org/POM/4.0.0">'
                f'<groupId>io.casehub</groupId>'
                f'<artifactId>{name}-parent</artifactId>'
                f'<modules>{mod_xml}</modules>'
                f'</project>')
            result[name] = repo
        return result

    def test_no_collision_different_artifacts(self):
        with tempfile.TemporaryDirectory() as tmp:
            repos = self._setup_repos(Path(tmp), {
                'alpha': [('alpha-core', 'io.casehub')],
                'beta': [('beta-core', 'io.casehub')],
            })
            art_to_repo = {}
            collisions = set()
            for name, path in repos.items():
                for a in cc.scan_artifacts(path, 'io.casehub'):
                    if a in art_to_repo and art_to_repo[a] != name:
                        collisions.add(a)
                    elif a not in collisions:
                        art_to_repo[a] = name
            for a in collisions:
                art_to_repo.pop(a, None)
            self.assertEqual(art_to_repo.get('alpha-core'), 'alpha')
            self.assertEqual(art_to_repo.get('beta-core'), 'beta')
            self.assertEqual(len(collisions), 0)

    def test_collision_same_artifact_same_group(self):
        with tempfile.TemporaryDirectory() as tmp:
            repos = self._setup_repos(Path(tmp), {
                'alpha': [('shared-api', 'io.casehub')],
                'beta': [('shared-api', 'io.casehub')],
            })
            art_to_repo = {}
            collisions = set()
            for name, path in sorted(repos.items()):
                for a in cc.scan_artifacts(path, 'io.casehub'):
                    if a in art_to_repo and art_to_repo[a] != name:
                        collisions.add(a)
                    elif a not in collisions:
                        art_to_repo[a] = name
            for a in collisions:
                art_to_repo.pop(a, None)
            self.assertNotIn('shared-api', art_to_repo)
            self.assertIn('shared-api', collisions)

    def test_no_collision_different_groups(self):
        with tempfile.TemporaryDirectory() as tmp:
            repos = self._setup_repos(Path(tmp), {
                'alpha': [('platform-api', 'io.casehub')],
                'beta': [('platform-api', 'com.other')],
            })
            art_to_repo = {}
            collisions = set()
            for name, path in sorted(repos.items()):
                for a in cc.scan_artifacts(path, 'io.casehub'):
                    if a in art_to_repo and art_to_repo[a] != name:
                        collisions.add(a)
                    elif a not in collisions:
                        art_to_repo[a] = name
            for a in collisions:
                art_to_repo.pop(a, None)
            self.assertEqual(art_to_repo.get('platform-api'), 'alpha')
            self.assertEqual(len(collisions), 0)
```

- [ ] **Step 2: Run tests to verify they pass**

The collision tests duplicate the detection logic inline to validate the
algorithm. They should all pass immediately since they test the algorithm
pattern, not existing code.

Run: `python3 tests/test-check-cycles.py TestCollisionDetection -v`
Expected: All PASS (testing the algorithm itself, not the integration)

- [ ] **Step 3: Add collision detection to main() in check-cycles.py**

Replace the `art_to_repo` construction block in `main()`:

```python
        art_to_repo: dict[str, str] = {}
        collisions: set[str] = set()
        for name, path in repos.items():
            for a in scan_artifacts(path, args.group):
                if a in art_to_repo and art_to_repo[a] != name:
                    print(f'  ⚠ artifact {a} claimed by both '
                          f'{art_to_repo[a]} and {name} — skipping',
                          file=sys.stderr)
                    collisions.add(a)
                elif a not in collisions:
                    art_to_repo[a] = name
        for a in collisions:
            art_to_repo.pop(a, None)
```

- [ ] **Step 4: Run full test suite**

Run: `python3 tests/test-check-cycles.py -v && python3 tests/test-ci-scripts.py`
Expected: All PASS

- [ ] **Step 5: Commit**

```bash
git add scripts/check-cycles.py tests/test-check-cycles.py
git commit -m "feat(check-cycles): detect and skip colliding artifacts

When the same artifactId (within the target groupId) appears in multiple
repos, warn on stderr and exclude from dependency analysis. Prevents
false cross-repo dependency reports from naming collisions.

Refs #75

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

---

## References

- [2026-12-01-pom-scan-false-positives-design.md] — design spec this plan implements
- [scripts/check-cycles.py:26-30] — SKIP_PARTS definition
- [scripts/check-cycles.py:95-108] — scan_artifacts function
- [scripts/check-cycles.py:278-281] — art_to_repo construction
- [GitHub #75] — POM scan false positives from worktrees and naming collisions
