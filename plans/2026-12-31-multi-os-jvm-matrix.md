# Multi-OS and Multi-JVM Matrix per Level — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Spec:** `/Users/mdproctor/claude/overunity/docs/specs/issue-142-multi-os-and-jvm-matrix/2026-12-31-multi-os-jvm-matrix-design.md`
**Focal issue:** #142 — feat: multi-OS and multi-JVM matrix per level in pipeline.yaml

**Goal:** Allow `mode: test` levels in pipeline.yaml to declare `os-matrix`, `java-matrix`, `matrix-when`, and `run-when` fields; compute-matrices.py expands them into cross-product matrix entries; build-level.yml overrides runs-on and java-version per entry.

**Architecture:** Compile-once + test-matrix. New helpers `level_runs_in_mode()` and `matrix_expanded()` in compute-matrices.py replace hard-coded build_mode checks. When a test level's matrix is active, `build_matrix()` emits a cross-product of `slice_labels × os_matrix × java_matrix` (or `stacks × os_matrix × java_matrix` for non-sliced levels), suppressing `depends_on_runners` on expanded entries so they stay within the 8-slot DAG limit. `build-level.yml` reads `matrix.os` and `matrix.java_version` to override `runs-on` and `java-version`.

**Tech Stack:** Python 3, GitHub Actions YAML, PyYAML, pytest

## Global Constraints

- `mode: test` only — `os-matrix` and `java-matrix` are silently ignored on compile levels (emit warning)
- Matrix expansion suppresses `depends_on_runners` on each entry (D4)
- Entry name format: `{base_name}-{os_short}-java{java_version}` where `os_short` strips `-latest` suffix
- `matrix-when` omitted → always expand when os-matrix or java-matrix declared
- `run-when` defaults: `mode: test` levels → `['full', 'test']`; compile → `['compile', 'full', 'test']`
- All existing `compile`/`full`/`test`/`dry` mode behaviour unchanged (regression requirement)

---

## Batch 1: Level inclusion — run-when replaces hard-coded mode gate

### Task 1: `level_runs_in_mode()` and run-when support in compute-matrices.py

**Files:**
- Modify: `scripts/compute-matrices.py` (add helper, replace 2 gating locations)
- Modify: `tests/test-ci-scripts.py` (new test section)
- Create: `tests/fixtures/sample-run-when.yaml`

**Interfaces:**
- Produces: `level_runs_in_mode(level: dict, build_mode: str) -> bool`
- Discovery: not applicable — module-level function called internally

**Test cases:**
1. `mode: test` level with no `run-when` runs on `full` and `test`, not `compile` — correctness
2. `mode: test` level with no `run-when` does not run on `dry` — correctness
3. `mode: test` level with `run-when: [full, nightly]` runs on `nightly`, not `compile` or `test` — correctness
4. Compile level with no `run-when` runs on `compile`, `full`, `test` — correctness (regression)
5. Compile level with no `run-when` does not run on `dry` — correctness (regression)
6. End-to-end: fixture with `run-when: [nightly]` test level — level absent on `full`, present on `nightly`

- [ ] **Step 1: Create test fixture `tests/fixtures/sample-run-when.yaml`**

```yaml
# Pipeline with a test level using custom run-when
levels:
  - id: L1
    stacks:
      - name: base
        repos: [repo-a]

  - id: L2
    mode: test
    run-when: [nightly]
    stacks:
      - name: tests
        repos: [repo-a]
      - name: other
        repos: [repo-b]
```

- [ ] **Step 2: Write failing tests for cases 1-5 (unit) and 6 (end-to-end)**

Add to `tests/test-ci-scripts.py` after the last `runner-dag` section, before `compute-cascade-graph`:

```python
# ── run-when: level inclusion tests ──────────────────────────────

@test('run-when: mode:test level without run-when runs on full')
def _():
    level = {'mode': 'test'}
    assert _cm.level_runs_in_mode(level, 'full') is True

@test('run-when: mode:test level without run-when runs on test')
def _():
    level = {'mode': 'test'}
    assert _cm.level_runs_in_mode(level, 'test') is True

@test('run-when: mode:test level without run-when does not run on compile')
def _():
    level = {'mode': 'test'}
    assert _cm.level_runs_in_mode(level, 'compile') is False

@test('run-when: mode:test level without run-when does not run on dry')
def _():
    level = {'mode': 'test'}
    assert _cm.level_runs_in_mode(level, 'dry') is False

@test('run-when: mode:test level with run-when=[full,nightly] runs on nightly')
def _():
    level = {'mode': 'test', 'run-when': ['full', 'nightly']}
    assert _cm.level_runs_in_mode(level, 'nightly') is True

@test('run-when: mode:test level with run-when=[full,nightly] does not run on test')
def _():
    level = {'mode': 'test', 'run-when': ['full', 'nightly']}
    assert _cm.level_runs_in_mode(level, 'test') is False

@test('run-when: compile level without run-when runs on compile')
def _():
    level = {}
    assert _cm.level_runs_in_mode(level, 'compile') is True

@test('run-when: compile level without run-when runs on full')
def _():
    level = {}
    assert _cm.level_runs_in_mode(level, 'full') is True

@test('run-when: compile level without run-when does not run on dry')
def _():
    level = {}
    assert _cm.level_runs_in_mode(level, 'dry') is False

RUN_WHEN_PIPELINE_PATH = os.path.join(SCRIPT_DIR, 'fixtures', 'sample-run-when.yaml')

@test('run-when: fixture level absent when build_mode=full and run-when=[nightly]')
def _():
    result = subprocess.run(
        [sys.executable, COMPUTE_MATRICES, '--pipeline', RUN_WHEN_PIPELINE_PATH,
         '--build-mode', 'full'],
        capture_output=True, text=True, timeout=10)
    assert result.returncode == 0, f'exit {result.returncode}: {result.stderr}'
    # L2 has run-when: [nightly] so must be absent (None) on full
    for line in result.stdout.strip().split('\n'):
        if line.startswith('matrix_l2='):
            assert line == 'matrix_l2=null', f'L2 should be null on full, got: {line}'
            return
    # If line not found at all, that's also fine — absent means skipped

@test('run-when: fixture level present when build_mode=nightly and run-when=[nightly]')
def _():
    result = subprocess.run(
        [sys.executable, COMPUTE_MATRICES, '--pipeline', RUN_WHEN_PIPELINE_PATH,
         '--build-mode', 'nightly'],
        capture_output=True, text=True, timeout=10)
    assert result.returncode == 0, f'exit {result.returncode}: {result.stderr}'
    found = any(line.startswith('matrix_l2=') and 'include' in line
                for line in result.stdout.strip().split('\n'))
    assert found, f'L2 matrix should be present on nightly:\n{result.stdout}'
```

- [ ] **Step 3: Run tests to verify they fail**

```bash
python3 tests/test-ci-scripts.py 2>&1 | grep -E "FAIL|PASS|run-when"
```
Expected: all `run-when` tests FAIL (function not defined yet)

- [ ] **Step 4: Implement `level_runs_in_mode()` in `compute-matrices.py`**

Add after the `SLICE_LABELS` constant (line ~18):

```python
def level_runs_in_mode(level, build_mode):
    """Return True if this level should run for the given build_mode.

    Checks the level's run-when list (defaults to mode-appropriate values).
    Compile levels: compile, full, test. Test levels: full, test.
    dry is excluded from all defaults.
    """
    if level.get('mode') == 'test':
        default = ['full', 'test']
    else:
        default = ['compile', 'full', 'test']
    run_when = level.get('run-when', default)
    return build_mode in run_when
```

- [ ] **Step 5: Replace the hard-coded gate in the main loop**

In the main loop (around line 629), replace:

```python
        if level.get('mode') == 'test' and args.build_mode == 'compile':
            matrices[key] = None
            timeouts[key] = level.get('timeout', 60)
            continue
```

With:

```python
        if not level_runs_in_mode(level, args.build_mode):
            matrices[key] = None
            timeouts[key] = level.get('timeout', 60)
            continue
```

- [ ] **Step 6: Run tests to verify they pass**

```bash
python3 tests/test-ci-scripts.py 2>&1 | grep -E "FAIL|PASS|run-when|All tests"
```
Expected: all `run-when` tests PASS, all prior tests PASS

- [ ] **Step 7: Commit**

```bash
git add scripts/compute-matrices.py tests/test-ci-scripts.py tests/fixtures/sample-run-when.yaml
git commit -m "feat(run-when): level_runs_in_mode() replaces hard-coded build_mode gate

Refs #142

Co-Authored-By: Claude Sonnet 4.6 (1M context) <noreply@anthropic.com>"
```

---

## Batch 2: Matrix expansion — os-matrix/java-matrix/matrix-when in build_matrix()

### Task 2: `matrix_expanded()` and cross-product for sliced test levels

**Files:**
- Modify: `scripts/compute-matrices.py` (add `matrix_expanded()`, extend `build_matrix()`)
- Modify: `tests/test-ci-scripts.py`
- Create: `tests/fixtures/sample-os-matrix.yaml`

**Interfaces:**
- Produces: `matrix_expanded(level: dict, build_mode: str) -> bool`
- Discovery: not applicable — module-level function

**Test cases:**
1. `matrix_expanded()` returns True when `matrix-when` omitted — correctness
2. `matrix_expanded()` returns True when build_mode in `matrix-when` — correctness
3. `matrix_expanded()` returns False when build_mode not in `matrix-when` — correctness
4. Sliced test level + os-matrix + java-matrix + matrix active → 3×3×slices entries each with `os` and `java_version` — correctness
5. Entry names follow `{base}-{os_short}-java{java_version}` format — naming
6. No `depends_on_runners` on expanded entries (even when declared on level) — D4
7. Sliced test level + matrix NOT active → original single-combo entries, `depends_on_runners` propagates — regression
8. Compile level with `os-matrix` declared → warning to stderr, single-combo entries unchanged — guard

- [ ] **Step 1: Create test fixture `tests/fixtures/sample-os-matrix.yaml`**

```yaml
levels:
  - id: L1
    stacks:
      - name: base
        repos: [repo-a]

  - id: L2
    mode: test
    slices: 2
    os-matrix: [ubuntu-latest, macos-latest]
    java-matrix: ['17', '21']
    matrix-when: [nightly]
    depends-on-runners: [base]
    stacks: []
```

- [ ] **Step 2: Write failing tests for cases 1-8**

Add after the `run-when` section in `tests/test-ci-scripts.py`:

```python
# ── matrix-expanded: os-matrix/java-matrix expansion tests ───────

OS_MATRIX_PIPELINE_PATH = os.path.join(SCRIPT_DIR, 'fixtures', 'sample-os-matrix.yaml')

@test('matrix-expanded: returns True when matrix-when omitted')
def _():
    level = {'mode': 'test', 'os-matrix': ['ubuntu-latest']}
    assert _cm.matrix_expanded(level, 'full') is True

@test('matrix-expanded: returns True when build_mode in matrix-when')
def _():
    level = {'mode': 'test', 'matrix-when': ['nightly'], 'os-matrix': ['ubuntu-latest']}
    assert _cm.matrix_expanded(level, 'nightly') is True

@test('matrix-expanded: returns False when build_mode not in matrix-when')
def _():
    level = {'mode': 'test', 'matrix-when': ['nightly'], 'os-matrix': ['ubuntu-latest']}
    assert _cm.matrix_expanded(level, 'full') is False

@test('matrix-expanded: sliced test level produces os*java*slices entries when active')
def _():
    level = {
        'id': 'L2', 'mode': 'test', 'slices': 2,
        'os-matrix': ['ubuntu-latest', 'macos-latest'],
        'java-matrix': ['17', '21'],
    }
    matrix = _cm.build_matrix(level, build_mode='full')
    includes = matrix.get('include', [])
    # 2 os × 2 java × 2 slices = 8 entries
    assert len(includes) == 8, f'expected 8 entries, got {len(includes)}: {includes}'

@test('matrix-expanded: entry names follow base-os_short-javaVER format')
def _():
    level = {
        'id': 'L2', 'mode': 'test', 'slices': 1,
        'os-matrix': ['ubuntu-latest'],
        'java-matrix': ['17'],
    }
    matrix = _cm.build_matrix(level, build_mode='full')
    name = matrix['include'][0]['name']
    assert 'ubuntu' in name, f'expected os_short in name: {name}'
    assert 'java17' in name, f'expected javaVER in name: {name}'
    assert 'latest' not in name, f'-latest should be stripped: {name}'

@test('matrix-expanded: expanded entries have os and java_version fields')
def _():
    level = {
        'id': 'L2', 'mode': 'test', 'slices': 1,
        'os-matrix': ['macos-latest'],
        'java-matrix': ['21'],
    }
    matrix = _cm.build_matrix(level, build_mode='full')
    entry = matrix['include'][0]
    assert entry.get('os') == 'macos-latest', f'os missing: {entry}'
    assert entry.get('java_version') == '21', f'java_version missing: {entry}'

@test('matrix-expanded: depends_on_runners suppressed on expanded entries')
def _():
    level = {
        'id': 'L2', 'mode': 'test', 'slices': 1,
        'os-matrix': ['ubuntu-latest'],
        'java-matrix': ['17'],
        'depends-on-runners': ['base'],
    }
    matrix = _cm.build_matrix(level, build_mode='full')
    for entry in matrix.get('include', []):
        assert 'depends_on_runners' not in entry, \
            f'depends_on_runners must not appear on expanded entry: {entry}'

@test('matrix-expanded: single-combo when matrix-when not matched (regression)')
def _():
    level = {
        'id': 'L2', 'mode': 'test', 'slices': 2,
        'os-matrix': ['ubuntu-latest', 'macos-latest'],
        'java-matrix': ['17', '21'],
        'matrix-when': ['nightly'],
        'depends-on-runners': ['base'],
    }
    matrix = _cm.build_matrix(level, build_mode='full')
    includes = matrix.get('include', [])
    # matrix-when=[nightly] on full → NOT expanded → 2 slices only
    assert len(includes) == 2, f'expected 2 (not expanded), got {len(includes)}'
    # depends_on_runners must still propagate on non-expanded
    for entry in includes:
        assert 'depends_on_runners' in entry, \
            f'depends_on_runners must propagate on non-expanded: {entry}'

@test('matrix-expanded: compile level with os-matrix emits warning, unchanged matrix')
def _():
    level = {
        'id': 'L1',
        'os-matrix': ['ubuntu-latest', 'macos-latest'],
        'stacks': [{'name': 'base', 'repos': ['repo-a']}],
    }
    import io, contextlib
    buf = io.StringIO()
    with contextlib.redirect_stderr(buf):
        matrix = _cm.build_matrix(level, build_mode='full')
    warn = buf.getvalue()
    assert 'warn' in warn.lower() or 'ignored' in warn.lower(), \
        f'expected warning for os-matrix on compile level: {warn!r}'
    # Matrix should still be a normal single-combo matrix
    includes = matrix.get('include', [])
    assert len(includes) == 1, f'expected 1 entry (not expanded): {includes}'
    assert 'os' not in includes[0], f'os field must not appear: {includes[0]}'
```

- [ ] **Step 3: Run tests to verify they fail**

```bash
python3 tests/test-ci-scripts.py 2>&1 | grep -E "FAIL|matrix-expanded"
```
Expected: all `matrix-expanded` tests FAIL

- [ ] **Step 4: Add `matrix_expanded()` helper and update `build_matrix()` signature**

Add after `level_runs_in_mode()`:

```python
def matrix_expanded(level, build_mode):
    """Return True if os-matrix/java-matrix should be expanded for this build_mode."""
    matrix_when = level.get('matrix-when')
    if matrix_when is None:
        return True  # always expand if matrix fields declared and no when guard
    return build_mode in matrix_when
```

Update `build_matrix` signature to accept `build_mode`:

```python
def build_matrix(level, repo_name='', build_mode='compile'):
```

- [ ] **Step 5: Add cross-product expansion to the sliced-level branch of `build_matrix()`**

After the existing `includes` list is built (before `return {'include': includes}`), add:

```python
    # OS/JVM matrix expansion — only for mode:test levels when active
    os_list = level.get('os-matrix', [])
    java_list = level.get('java-matrix', [])
    is_test_level = level.get('mode', '') == 'test'
    if not is_test_level and (os_list or java_list):
        print(f'WARN: level {level_id}: os-matrix/java-matrix ignored on non-test levels',
              file=sys.stderr)
        return {'include': includes}
    if is_test_level and (os_list or java_list) and matrix_expanded(level, build_mode):
        expanded = []
        for entry in includes:
            for os_val in (os_list or ['ubuntu-latest']):
                for java_val in (java_list or ['']):
                    new_entry = dict(entry)
                    os_short = os_val.replace('-latest', '')
                    suffix = f'-{os_short}'
                    if java_val:
                        suffix += f'-java{java_val}'
                        new_entry['java_version'] = java_val
                    new_entry['os'] = os_val
                    new_entry['name'] = f"{entry['name']}{suffix}"
                    # D4: suppress depends_on_runners on matrix-expanded entries
                    new_entry.pop('depends_on_runners', None)
                    expanded.append(new_entry)
        return {'include': expanded}
    return {'include': includes}
```

- [ ] **Step 6: Update all `build_matrix()` call sites in compute-matrices.py to pass `build_mode`**

There are several call sites. Update each:

```python
# In the main loop (level.get('slices') branch):
matrices[key] = build_matrix(level, repo_name=args.repo_name, build_mode=args.build_mode)

# In the non-sliced branch:
matrix = build_matrix(level, repo_name=args.repo_name, build_mode=args.build_mode)

# In test_timing per-level branch:
matrix = build_matrix(level, repo_name=args.repo_name, build_mode=args.build_mode)
```

Search for all calls: `grep -n 'build_matrix(level' scripts/compute-matrices.py`

- [ ] **Step 7: Run tests to verify they pass**

```bash
python3 tests/test-ci-scripts.py 2>&1 | grep -E "FAIL|PASS|matrix-expanded|All tests"
```
Expected: all `matrix-expanded` tests PASS, all prior tests PASS

- [ ] **Step 8: Commit**

```bash
git add scripts/compute-matrices.py tests/test-ci-scripts.py tests/fixtures/sample-os-matrix.yaml
git commit -m "feat(matrix-expansion): os-matrix/java-matrix cross-product in build_matrix()

Refs #142

Co-Authored-By: Claude Sonnet 4.6 (1M context) <noreply@anthropic.com>"
```

---

### Task 3: Cross-product for non-sliced test levels (stacks × os × java)

**Files:**
- Modify: `scripts/compute-matrices.py` (non-sliced branch of `build_matrix()`)
- Modify: `tests/test-ci-scripts.py`

**Interfaces:**
- Consumes: `matrix_expanded()` from Task 2

**Test cases:**
1. Non-sliced test level + os-matrix + java-matrix → stacks × os × java entries — correctness
2. Entry names for non-sliced: `{stack_name}-{os_short}-java{java_version}` — naming
3. Non-sliced + matrix NOT active → original entries unchanged — regression

- [ ] **Step 1: Write failing tests**

Add to `tests/test-ci-scripts.py`:

```python
# ── matrix-expanded: non-sliced test level cross-product ──────────

@test('matrix-expanded: non-sliced test level produces stacks*os*java entries')
def _():
    level = {
        'id': 'L2', 'mode': 'test',
        'os-matrix': ['ubuntu-latest', 'windows-latest'],
        'java-matrix': ['17', '21'],
        'stacks': [
            {'name': 'module-a', 'repos': ['repo-a']},
            {'name': 'module-b', 'repos': ['repo-b']},
        ],
    }
    matrix = _cm.build_matrix(level, build_mode='full')
    includes = matrix.get('include', [])
    # 2 stacks × 2 os × 2 java = 8 entries
    assert len(includes) == 8, f'expected 8 entries, got {len(includes)}'

@test('matrix-expanded: non-sliced test level entry names include os_short and javaVER')
def _():
    level = {
        'id': 'L2', 'mode': 'test',
        'os-matrix': ['windows-latest'],
        'java-matrix': ['21'],
        'stacks': [{'name': 'mvel', 'repos': ['mvel']}],
    }
    matrix = _cm.build_matrix(level, build_mode='full')
    name = matrix['include'][0]['name']
    assert 'windows' in name, f'os_short missing: {name}'
    assert 'java21' in name, f'javaVER missing: {name}'

@test('matrix-expanded: non-sliced test level not expanded when matrix-when unmatched')
def _():
    level = {
        'id': 'L2', 'mode': 'test',
        'os-matrix': ['ubuntu-latest', 'windows-latest'],
        'java-matrix': ['17', '21'],
        'matrix-when': ['nightly'],
        'stacks': [{'name': 'module-a', 'repos': ['repo-a']}],
    }
    matrix = _cm.build_matrix(level, build_mode='full')
    includes = matrix.get('include', [])
    # matrix-when=[nightly] on full → NOT expanded → 1 stack entry
    assert len(includes) == 1, f'expected 1 (not expanded), got {len(includes)}'
    assert 'os' not in includes[0], f'os must not appear on non-expanded: {includes[0]}'
```

- [ ] **Step 2: Run failing tests**

```bash
python3 tests/test-ci-scripts.py 2>&1 | grep -E "FAIL|non-sliced"
```
Expected: 3 FAIL

- [ ] **Step 3: Add cross-product to non-sliced branch of `build_matrix()`**

In the non-sliced return path (after all includes are built), add the same expansion block before `return {'include': includes}`. The logic is identical to Task 2 step 5 — apply it to the non-sliced `includes` list when the level is `mode: test` and matrix is active.

- [ ] **Step 4: Verify tests pass**

```bash
python3 tests/test-ci-scripts.py 2>&1 | grep -E "FAIL|PASS|non-sliced|All tests"
```
Expected: all 3 non-sliced tests PASS, all prior tests PASS

- [ ] **Step 5: Commit**

```bash
git add scripts/compute-matrices.py tests/test-ci-scripts.py
git commit -m "feat(matrix-expansion): non-sliced test level cross-product support

Refs #142

Co-Authored-By: Claude Sonnet 4.6 (1M context) <noreply@anthropic.com>"
```

---

## Batch 3: Reactor wiring and validation

### Task 4: build-level.yml — matrix.os and matrix.java_version overrides

**Files:**
- Modify: `.github/workflows/build-level.yml`

**Interfaces:**
- Consumes: `matrix.os` and `matrix.java_version` fields from expanded matrix entries (Task 2/3)
- Discovery: not applicable — YAML job attribute

**Test cases:** (manual verification — no unit test possible for YAML)
1. Level job with `matrix.os = macos-latest` → runner label is `macos-latest` — integration
2. Level job with `matrix.java_version = 17` → JDK 17 is used — integration
3. Level job without `matrix.os` → falls back to `inputs.runs_on` — regression

- [ ] **Step 1: Update `runs-on` in `build-level.yml`**

The job `runs-on` line (currently `runs-on: ${{ inputs.runs_on || 'ubuntu-latest' }}`):

```yaml
    runs-on: ${{ matrix.os || inputs.runs_on || 'ubuntu-latest' }}
```

- [ ] **Step 2: Update `java-version` in the Set up Java step**

The `java-version` field in the `Set up Java` step (currently `java-version: ${{ steps.config.outputs.java-version }}`):

```yaml
          java-version: ${{ matrix.java_version || steps.config.outputs.java-version }}
```

- [ ] **Step 3: Validate YAML syntax**

```bash
python3 -c "import yaml; yaml.safe_load(open('.github/workflows/build-level.yml'))" && echo "YAML valid"
```
Expected: `YAML valid`

- [ ] **Step 4: Commit**

```bash
git add .github/workflows/build-level.yml
git commit -m "feat(reactor): matrix.os and matrix.java_version override runs-on and java-version

build-level.yml now reads matrix.os for runs-on and matrix.java_version for
JDK setup, falling back to global config when absent.

Refs #142

Co-Authored-By: Claude Sonnet 4.6 (1M context) <noreply@anthropic.com>"
```

---

### Task 5: check-pipeline-consistency.py validation

**Files:**
- Modify: `scripts/check-pipeline-consistency.py`
- Modify: `tests/test-ci-scripts.py`

**Test cases:**
1. `run-when` as list of strings passes validation — correctness
2. `run-when` as a string (not list) → warning — validation
3. `matrix-when` as list of strings passes — correctness
4. `os-matrix` on a compile level → warning — guard
5. `java-matrix` on a compile level → warning — guard
6. `os-matrix` on `mode: test` level → passes — correctness

- [ ] **Step 1: Write failing tests**

Add to `tests/test-ci-scripts.py` after `compute-cascade-graph` section:

```python
# ── check-pipeline-consistency: run-when/matrix fields ───────────

CHECK_CONSISTENCY = os.path.join(SCRIPT_DIR, '..', 'scripts', 'check-pipeline-consistency.py')

@test('pipeline-consistency: run-when as list passes validation')
def _():
    import tempfile, yaml as _yaml
    pipeline = {'levels': [
        {'id': 'L1', 'stacks': [{'name': 'a', 'repos': ['r']}]},
        {'id': 'L2', 'mode': 'test', 'run-when': ['full', 'nightly'],
         'stacks': [{'name': 'b', 'repos': ['r']}]},
    ]}
    with tempfile.NamedTemporaryFile('w', suffix='.yaml', delete=False) as f:
        _yaml.dump(pipeline, f); path = f.name
    result = subprocess.run([sys.executable, CHECK_CONSISTENCY, '--pipeline', path],
                            capture_output=True, text=True, timeout=10)
    assert 'run-when' not in result.stderr.lower() or 'warn' not in result.stderr.lower(), \
        f'unexpected warning: {result.stderr}'

@test('pipeline-consistency: os-matrix on compile level emits warning')
def _():
    import tempfile, yaml as _yaml
    pipeline = {'levels': [
        {'id': 'L1', 'os-matrix': ['ubuntu-latest', 'macos-latest'],
         'stacks': [{'name': 'a', 'repos': ['r']}]},
    ]}
    with tempfile.NamedTemporaryFile('w', suffix='.yaml', delete=False) as f:
        _yaml.dump(pipeline, f); path = f.name
    result = subprocess.run([sys.executable, CHECK_CONSISTENCY, '--pipeline', path],
                            capture_output=True, text=True, timeout=10)
    assert 'os-matrix' in result.stdout.lower() or 'os-matrix' in result.stderr.lower(), \
        f'expected os-matrix warning on compile level: stdout={result.stdout} stderr={result.stderr}'

@test('pipeline-consistency: os-matrix on mode:test level passes')
def _():
    import tempfile, yaml as _yaml
    pipeline = {'levels': [
        {'id': 'L1', 'stacks': [{'name': 'a', 'repos': ['r']}]},
        {'id': 'L2', 'mode': 'test', 'os-matrix': ['ubuntu-latest'],
         'stacks': [{'name': 'b', 'repos': ['r']}]},
    ]}
    with tempfile.NamedTemporaryFile('w', suffix='.yaml', delete=False) as f:
        _yaml.dump(pipeline, f); path = f.name
    result = subprocess.run([sys.executable, CHECK_CONSISTENCY, '--pipeline', path],
                            capture_output=True, text=True, timeout=10)
    assert result.returncode == 0, f'exit {result.returncode}: {result.stderr}'
```

- [ ] **Step 2: Run failing tests**

```bash
python3 tests/test-ci-scripts.py 2>&1 | grep -E "FAIL|pipeline-consistency"
```
Expected: 2-3 FAIL (warning tests fail because warnings not emitted yet)

- [ ] **Step 3: Add validation to `check-pipeline-consistency.py`**

Find the section where the script validates level structure and add:

```python
def check_matrix_fields(pipeline):
    """Warn if os-matrix/java-matrix declared on compile levels."""
    warnings = []
    for level in pipeline.get('levels', []):
        level_id = level.get('id', '?')
        is_test = level.get('mode', '') == 'test'
        for field in ('os-matrix', 'java-matrix'):
            if field in level and not is_test:
                warnings.append(
                    f"WARNING: level {level_id}: {field} is ignored on non-test levels "
                    f"(add 'mode: test' to enable)"
                )
        for field in ('run-when', 'matrix-when'):
            val = level.get(field)
            if val is not None and not isinstance(val, list):
                warnings.append(
                    f"WARNING: level {level_id}: {field} must be a list of strings, got {type(val).__name__}"
                )
    return warnings
```

Call this function in the main validation flow and print warnings to stdout.

- [ ] **Step 4: Verify tests pass**

```bash
python3 tests/test-ci-scripts.py 2>&1 | grep -E "FAIL|PASS|pipeline-consistency|All tests"
```
Expected: all tests PASS

- [ ] **Step 5: Commit**

```bash
git add scripts/check-pipeline-consistency.py tests/test-ci-scripts.py
git commit -m "feat(validation): warn on os-matrix/java-matrix misuse and run-when type errors

Refs #142

Co-Authored-By: Claude Sonnet 4.6 (1M context) <noreply@anthropic.com>"
```

---

### Task 6: Documentation and system verification

**Files:**
- Modify: `docs/configuration.md` (document new fields)
- Modify: `kie-all/pipeline.yaml` (add `run-when: [full, nightly]` and `matrix-when: [nightly]` to L3/L4 levels for verification)

**Test cases:** Manual

- [ ] **Step 1: Document new fields in `docs/configuration.md`**

Add a new section `### Per-level matrix fields` near the pipeline.yaml reference:

```markdown
### Per-level matrix fields (mode: test only)

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `run-when` | list[string] | `[full, test]` for test levels; `[compile, full, test]` for compile | Which `build_mode` values include this level |
| `os-matrix` | list[string] | — | Runner OS values (e.g. `[ubuntu-latest, macos-latest, windows-latest]`) |
| `java-matrix` | list[string] | — | Java version values (e.g. `['17', '21', '25']`) |
| `matrix-when` | list[string] | always | Which build_modes expand the full os × java cross-product |

**When matrix is expanded:** os × java × slices runner entries are created. `depends-on-runners`
is suppressed (DAG optimization forfeited for wider coverage — acceptable for nightly builds).

**When matrix is not expanded:** level runs as a single-combo job on the project's default
`runs-on` and `java-version`. Existing behaviour, zero config change required.

**Example — KIE nightly:**
```yaml
levels:
  - id: L3
    mode: test
    run-when: [full, nightly]
    os-matrix: [ubuntu-latest, macos-latest, windows-latest]
    java-matrix: ['17', '21', '25']
    matrix-when: [nightly]
    slices: 4
```
Nightly trigger: `gh workflow run reactor.yml -f build_mode=nightly`
```

- [ ] **Step 2: Run full regression suite**

```bash
python3 tests/test-ci-scripts.py 2>&1 | tail -5
```
Expected: `All tests passed`

- [ ] **Step 3: Validate actionlint (if installed)**

```bash
which actionlint && actionlint .github/workflows/build-level.yml .github/workflows/reactor.yml || echo "actionlint not installed — skip"
```

- [ ] **Step 4: Commit docs**

```bash
git add docs/configuration.md
git commit -m "docs: document run-when, os-matrix, java-matrix, matrix-when fields

Refs #142

Co-Authored-By: Claude Sonnet 4.6 (1M context) <noreply@anthropic.com>"
```

- [ ] **Step 5: Push branch**

```bash
git push origin issue-142-multi-os-and-jvm-matrix
```

---

## References

- `/Users/mdproctor/claude/overunity/docs/specs/issue-142-multi-os-and-jvm-matrix/2026-12-31-multi-os-jvm-matrix-design.md` — design spec
- `/Users/mdproctor/claude/overunity/scripts/compute-matrices.py:142-415` — `build_matrix()`, `build_runner_dag()`
- `/Users/mdproctor/claude/overunity/.github/workflows/build-level.yml:73-134` — `runs-on`, Java setup
- `/Users/mdproctor/claude/overunity/.github/workflows/reactor.yml:1310-1600` — runner-slot jobs
- `/Users/mdproctor/claude/overunity/scripts/check-pipeline-consistency.py` — validation structure
- mdproctor/overunity#142 — focal issue
- mdproctor/overunity#171 — deferred: pipeline visualisation in dashboard
- D1–D4 in workspace decisions.md — design decisions with rationale
