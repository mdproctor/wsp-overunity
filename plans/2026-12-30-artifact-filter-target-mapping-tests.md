# Artifact Filter→Target Mapping — Test Coverage Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Spec:** design presented in chat (2026-12-30)
**Focal issue:** #137 — artifact-filter-target-mapping

**Goal:** Add test coverage for the three untested `compute-matrices.py` code paths that propagate `artifact_install`.

**Architecture:** Pure test additions in `tests/test-ci-scripts.py`. No production code changes. The existing `_build_matrix_for` helper and `run_compute_matrices` driver handle test infrastructure. Tests live immediately after the existing sliced `artifact_install` test at line 8183.

**Tech Stack:** Python, pytest-style `@test` decorator, `compute-matrices.py` as the system under test.

## Global Constraints

- Tests use the `@test('...')` decorator pattern already established in the file
- All assertions include an `f'...'` failure message with the actual value
- No imports needed — `json` is already imported at file top

---

## Batch 1: Fill artifact_install matrix coverage

### Task 1: Non-sliced plain stacks inherit level artifact-install

**Files:**
- Modify: `tests/test-ci-scripts.py` — insert after line 8183 (after the sliced test)

**Interfaces:**
- Consumes: `_build_matrix_for(level_data)` — builds matrix for a single L1 level
- Produces: 2 new `@test` cases verifying plain-stack and no-install paths
- Discovery: not applicable (test-only)

**Test cases:**
1. Non-sliced plain stack with level `artifact-install` → all matrix entries carry JSON — happy path propagation
2. Non-sliced plain stack without `artifact-install` → `artifact_install` key absent — absent-means-absent

- [ ] **Step 1: Write failing tests**

Insert immediately after the existing `@test('build_matrix: sliced level propagates artifact_install as JSON')` block (after line 8183):

```python
@test('build_matrix: non-sliced plain stacks inherit level artifact-install')
def _():
    ai = [{'filter': 'org/kie', 'target': 'dist/m2'}]
    level = {'id': 'L1', 'stacks': [['repoA', 'repoB'], ['repoC']], 'artifact-install': ai}
    matrix = _build_matrix_for(level)
    for entry in matrix['include']:
        assert 'artifact_install' in entry, f'missing artifact_install in {entry}'
        parsed = json.loads(entry['artifact_install'])
        assert parsed == ai, f'wrong artifact_install: {parsed}'


@test('build_matrix: non-sliced plain stack with no artifact-install has no artifact_install key')
def _():
    level = {'id': 'L1', 'stacks': [['repoA']]}
    matrix = _build_matrix_for(level)
    for entry in matrix['include']:
        assert 'artifact_install' not in entry, f'unexpected artifact_install in {entry}'
```

- [ ] **Step 2: Run tests to verify they fail**

```bash
cd /Users/mdproctor/claude/overunity && python3 tests/test-ci-scripts.py 2>&1 | grep -E "PASS|FAIL|ERROR|artifact_install" | tail -20
```

Expected: the two new tests fail (KeyError or AssertionError).

- [ ] **Step 3: Verify — these tests should pass with no code change**

The production code at `compute-matrices.py:278-279` already implements this. The tests should immediately pass. If they fail, the production code has a bug — investigate before continuing.

- [ ] **Step 4: Run full test suite to confirm no regressions**

```bash
cd /Users/mdproctor/claude/overunity && python3 tests/test-ci-scripts.py 2>&1 | tail -5
```

Expected: all tests pass (count increases by 2).

- [ ] **Step 5: Commit**

```bash
git -C /Users/mdproctor/claude/overunity add tests/test-ci-scripts.py
git -C /Users/mdproctor/claude/overunity commit -m "test(#137): non-sliced plain stacks inherit level artifact-install

Co-Authored-By: Claude Sonnet 4.6 (1M context) <noreply@anthropic.com>"
```

---

### Task 2: Object-stack inherit and override of level artifact-install

**Files:**
- Modify: `tests/test-ci-scripts.py` — insert after Task 1's tests

**Interfaces:**
- Consumes: `_build_matrix_for(level_data)` with object-stack dicts
- Produces: 2 new `@test` cases covering object-stack inherit and override
- Discovery: not applicable

**Test cases:**
1. Object-stack dict with no `artifact-install` inherits level config — fallback path (`stack.get('artifact-install', artifact_install)`)
2. Object-stack dict with its own `artifact-install` overrides level config — override path

- [ ] **Step 1: Write failing tests**

Insert after Task 1's tests:

```python
@test('build_matrix: object-stack without artifact-install inherits level config')
def _():
    level_ai = [{'filter': 'org/kie', 'target': 'dist/m2'}]
    stack = {'repos': ['repoA', 'repoB'], 'name': 'kie-stack'}
    level = {'id': 'L1', 'stacks': [stack], 'artifact-install': level_ai}
    matrix = _build_matrix_for(level)
    assert len(matrix['include']) == 1, f'expected 1 entry: {matrix}'
    entry = matrix['include'][0]
    assert 'artifact_install' in entry, f'missing artifact_install in {entry}'
    parsed = json.loads(entry['artifact_install'])
    assert parsed == level_ai, f'expected level config, got: {parsed}'


@test('build_matrix: object-stack artifact-install overrides level config')
def _():
    level_ai = [{'filter': 'org/kie', 'target': 'dist/m2'}]
    stack_ai = [{'filter': 'org/drools', 'target': 'custom/path'}]
    stack = {'repos': ['repoA'], 'name': 'drools-stack', 'artifact-install': stack_ai}
    level = {'id': 'L1', 'stacks': [stack], 'artifact-install': level_ai}
    matrix = _build_matrix_for(level)
    entry = matrix['include'][0]
    parsed = json.loads(entry['artifact_install'])
    assert parsed == stack_ai, f'expected stack override, got: {parsed}'
```

- [ ] **Step 2: Run tests to verify they fail**

```bash
cd /Users/mdproctor/claude/overunity && python3 tests/test-ci-scripts.py 2>&1 | grep -E "PASS|FAIL|ERROR|artifact_install" | tail -20
```

Expected: 2 new tests fail.

- [ ] **Step 3: Verify — tests should pass with no code change**

Production code at `compute-matrices.py:244-246` implements both paths. Tests should pass immediately.

- [ ] **Step 4: Run full suite**

```bash
cd /Users/mdproctor/claude/overunity && python3 tests/test-ci-scripts.py 2>&1 | tail -5
```

Expected: all pass (count +2 vs previous run).

- [ ] **Step 5: Commit**

```bash
git -C /Users/mdproctor/claude/overunity add tests/test-ci-scripts.py
git -C /Users/mdproctor/claude/overunity commit -m "test(#137): object-stack artifact-install inherit and override

Co-Authored-By: Claude Sonnet 4.6 (1M context) <noreply@anthropic.com>"
```

---

### Task 3: Extra-stack with artifact-install

**Files:**
- Modify: `tests/test-ci-scripts.py` — insert after Task 2's tests

**Interfaces:**
- Consumes: `_build_matrix_for(level_data)` with `extra-stacks`
- Produces: 1 new `@test` case for extra-stacks path
- Discovery: not applicable

**Test cases:**
1. Extra-stack entry with `artifact-install` → its matrix entry carries that JSON (not the level's)

- [ ] **Step 1: Write failing test**

Insert after Task 2's tests:

```python
@test('build_matrix: extra-stack artifact-install is propagated independently')
def _():
    level_ai = [{'filter': 'org/kie', 'target': 'dist/m2'}]
    extra_ai = [{'filter': 'org/drools', 'target': 'extra/path'}]
    level = {
        'id': 'L1',
        'repos': ['main-repo'],
        'slices': 2,
        'stacks': [],
        'artifact-install': level_ai,
        'extra-stacks': [
            {'repos': ['extra-repo'], 'name': 'extra', 'artifact-install': extra_ai}
        ],
    }
    matrix = _build_matrix_for(level)
    includes = matrix['include']
    # Sliced entries use level_ai
    sliced = [e for e in includes if 'slice_label' in e]
    for e in sliced:
        assert json.loads(e['artifact_install']) == level_ai, \
            f'sliced entry should use level ai: {e}'
    # Extra-stack entry uses its own ai
    extra_entries = [e for e in includes if e.get('name') == 'extra']
    assert len(extra_entries) == 1, f'expected 1 extra entry: {includes}'
    parsed = json.loads(extra_entries[0]['artifact_install'])
    assert parsed == extra_ai, f'extra-stack should use its own ai, got: {parsed}'
```

- [ ] **Step 2: Run test to verify it fails**

```bash
cd /Users/mdproctor/claude/overunity && python3 tests/test-ci-scripts.py 2>&1 | grep -E "PASS|FAIL|ERROR|artifact_install" | tail -20
```

Expected: 1 new test fails.

- [ ] **Step 3: Verify — test should pass with no code change**

Production code at `compute-matrices.py:197-198` handles extra-stacks. Test should pass immediately.

- [ ] **Step 4: Run full suite**

```bash
cd /Users/mdproctor/claude/overunity && python3 tests/test-ci-scripts.py 2>&1 | tail -5
```

Expected: all pass (count +1 vs previous run, +5 total vs session start).

- [ ] **Step 5: Close issue and commit**

```bash
gh issue close 137 --repo mdproctor/overunity --comment "All artifact-install code paths now covered by tests. Feature was implemented in a9d904b2 + 2236be93 + aa028e9f."
git -C /Users/mdproctor/claude/overunity add tests/test-ci-scripts.py
git -C /Users/mdproctor/claude/overunity commit -m "test(#137): extra-stack artifact-install propagation

Closes #137

Co-Authored-By: Claude Sonnet 4.6 (1M context) <noreply@anthropic.com>"
```

---

## References

- `tests/test-ci-scripts.py:8175-8183` — existing sliced artifact_install test (pattern to follow)
- `scripts/compute-matrices.py:164-282` — three code paths under test
- `scripts/compute-matrices.py:244` — object-stack inherit/override logic
- `scripts/compute-matrices.py:278` — plain-stack propagation
- `scripts/compute-matrices.py:197` — extra-stacks propagation
- `.github/workflows/build-level.yml:280-288` — wiring: matrix → /tmp JSON file
- `scripts/build-level.sh:106-137` — consumer: copies artifacts from /tmp config
- `docs/reference/pipeline-format.md:195-218` — feature documentation
- GitHub #137 — focal issue (implemented; this plan closes it with test coverage)
