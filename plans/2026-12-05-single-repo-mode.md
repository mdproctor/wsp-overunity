# Single-Repo Mode Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Focal issue:** #94 — Single-repo mode: build without pipeline.yaml or submodules

**Goal:** Make overunity work for single repos with no pipeline.yaml — fix three critical bugs in the existing synthetic pipeline path, add display name mapping, and add test coverage.

**Architecture:** The system already has partial support for missing pipeline files via synthetic pipeline generation in three places (compute-matrices.py, reactor.yml config job, reactor.yml warm-cache job). Three bugs prevent this from working: wrong level ID (L0 vs L1), artifact download failure, and artifact collection glob corruption. Fixes are localized to four files. No new config surface area.

**Tech Stack:** Bash (reactor.yml workflow, build-level.sh), Python (compute-matrices.py, test-ci-scripts.py), GitHub Actions YAML

## Global Constraints

- No new config keys in overunity.yaml — single-repo mode is signaled by the absence of a `pipeline` key
- The `.` repo identifier stays as the internal path representation
- All changes must be backward-compatible with existing multi-repo pipelines
- Tests run via `python3 tests/test-ci-scripts.py`

---

## Batch 1: Fix critical bugs (L0→L1, artifact download, artifact collection)

### Task 1: Fix synthetic pipeline level ID and artifact collection

**Files:**
- Modify: `scripts/compute-matrices.py:129` — change `L0` to `L1` in `load_pipeline()` fallback
- Modify: `.github/workflows/reactor.yml:481` — change L0 to L1 in config job synthetic pipeline
- Modify: `.github/workflows/reactor.yml:315` — change L0 to L1 in warm-cache synthetic pipeline
- Modify: `.github/workflows/reactor.yml:477-483` — add step ID and single-repo output
- Modify: `scripts/build-level.sh:183-191` — skip prefix matching when repo is `.`
- Test: `tests/test-ci-scripts.py`

- [ ] **Step 1: Write failing test for L1 default pipeline**

Add to `tests/test-ci-scripts.py` in the single-repo section:

```python
@test('single-repo: default pipeline uses L1 not L0')
def _():
    """When no pipeline file exists, the fallback should use L1
    so level1 job picks up the matrix entry."""
    import importlib.util
    spec = importlib.util.spec_from_file_location('cm', COMPUTE_MATRICES)
    cm = importlib.util.module_from_spec(spec)
    spec.loader.exec_module(cm)
    pipeline = cm.load_pipeline('/nonexistent/path/pipeline.yaml')
    assert len(pipeline['levels']) == 1
    assert pipeline['levels'][0]['id'] == 'L1', \
        f"expected L1, got {pipeline['levels'][0]['id']} — L0 is never consumed by any build job"
    assert pipeline['levels'][0]['stacks'] == [['.']]
```

- [ ] **Step 2: Run test to verify it fails**

Run: `python3 tests/test-ci-scripts.py -k 'default pipeline uses L1'`
Expected: FAIL — currently returns `L0`

- [ ] **Step 3: Fix compute-matrices.py load_pipeline fallback**

In `scripts/compute-matrices.py` line 129, change `L0` to `L1`:

```python
def load_pipeline(path='pipeline.yaml'):
    if not os.path.isfile(path):
        return {'levels': [{'id': 'L1', 'stacks': [['.']], 'timeout': 30}]}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `python3 tests/test-ci-scripts.py -k 'default pipeline uses L1'`
Expected: PASS

- [ ] **Step 5: Fix reactor.yml config job synthetic pipeline**

In `.github/workflows/reactor.yml`, find the "Generate default pipeline for single-repo mode" step (around line 477). Replace:

```yaml
      - name: Generate default pipeline for single-repo mode
        run: |
          PIPELINE="${{ needs.read-config.outputs.pipeline-path }}"
          if [ ! -f "$PIPELINE" ]; then
            echo '{"levels": [{"id": "L0", "stacks": [["."]], "timeout": 30}]}' > "$PIPELINE"
            echo "::notice::No pipeline file found — using single-repo mode"
          fi
```

With:

```yaml
      - name: Generate default pipeline for single-repo mode
        id: single-repo-check
        run: |
          PIPELINE="${{ needs.read-config.outputs.pipeline-path }}"
          if [ ! -f "$PIPELINE" ]; then
            echo '{"levels": [{"id": "L1", "stacks": [["."]], "timeout": 30}]}' > "$PIPELINE"
            echo "::notice::No pipeline file found — using single-repo mode"
            echo "single_repo=true" >> "$GITHUB_OUTPUT"
          fi
```

- [ ] **Step 6: Fix reactor.yml warm-cache synthetic pipeline**

In `.github/workflows/reactor.yml`, find the warm-cache synthetic pipeline (around line 314). Change `L0` to `L1`:

```bash
            echo '{"levels": [{"id": "L1", "stacks": [["."]], "timeout": 30}]}' > "$PIPELINE"
```

- [ ] **Step 7: Add single-repo output to config job**

In the config job's outputs section of reactor.yml, add:

```yaml
      single-repo: ${{ steps.single-repo-check.outputs.single_repo || 'false' }}
```

- [ ] **Step 8: Fix artifact download continue-on-error in level jobs**

In each level job (`level1` through `level7`), find the "Download build artifacts" step. Change the `continue-on-error` from:

```yaml
        continue-on-error: ${{ inputs.resume_from != '' }}
```

To:

```yaml
        continue-on-error: ${{ needs.config.outputs.single-repo == 'true' || inputs.resume_from != '' }}
```

This applies to `level1` through `level7` — all level jobs have the same download step pattern.

- [ ] **Step 9: Fix artifact collection in build-level.sh**

In `scripts/build-level.sh`, replace the prefix-matching loop (around line 183):

```bash
  for repo in $REPOS; do
    for prefix in "${ARTIFACT_GROUP##*/}-${repo}" "${repo}"; do
      for dir in "$ARTIFACT_PATH"/${prefix}*/; do
        [ -d "$dir" ] || continue
        rel="${dir#$ARTIFACT_PATH/}"
        cp -r "$dir" "/tmp/m2-upload/$rel"
      done
    done
  done
```

With:

```bash
  for repo in $REPOS; do
    if [ "$repo" = "." ]; then
      continue
    fi
    for prefix in "${ARTIFACT_GROUP##*/}-${repo}" "${repo}"; do
      for dir in "$ARTIFACT_PATH"/${prefix}*/; do
        [ -d "$dir" ] || continue
        rel="${dir#$ARTIFACT_PATH/}"
        cp -r "$dir" "/tmp/m2-upload/$rel"
      done
    done
  done
```

The snapshot sweep (lines 193-201) handles artifact collection for root builds.

- [ ] **Step 10: Write test for compute-matrices L1 output key**

```python
@test('single-repo: compute-matrices default produces l1 matrix key')
def _():
    """The default pipeline should produce an l1 matrix key that
    level1 job can consume, not an l0 key that nothing reads."""
    with tempfile.TemporaryDirectory() as tmpdir:
        result = subprocess.run(
            [sys.executable, COMPUTE_MATRICES,
             '--pipeline', os.path.join(tmpdir, 'nonexistent.yaml'),
             '--preview'],
            capture_output=True, text=True, timeout=10)
        assert result.returncode == 0, f'exit {result.returncode}: {result.stderr}'
        assert '"l1"' in result.stdout or 'l1=' in result.stdout, \
            'default pipeline should produce l1 matrix key'
        assert '"l0"' not in result.stdout and 'l0=' not in result.stdout, \
            'default pipeline should NOT produce l0 matrix key'
```

- [ ] **Step 11: Run test to verify it passes**

Run: `python3 tests/test-ci-scripts.py -k 'l1 matrix key'`
Expected: PASS

- [ ] **Step 12: Run full test suite**

Run: `python3 tests/test-ci-scripts.py`
Expected: All tests pass (existing + new)

- [ ] **Step 13: Commit**

```bash
git add scripts/compute-matrices.py .github/workflows/reactor.yml scripts/build-level.sh tests/test-ci-scripts.py
git commit -m "fix: single-repo mode — L1 pipeline, artifact resilience, collection guard

Three critical bugs prevented single-repo mode from working:
- Synthetic pipeline used L0 which no build job reads (now L1)
- Artifact download failed for single-repo (continue-on-error flag)
- Artifact collection globbed hidden dirs with repo '.' (skip prefix)

Refs #94"
```

## Batch 2: Display names and remaining test coverage

### Task 2: Add --repo-name to compute-matrices.py

**Files:**
- Modify: `scripts/compute-matrices.py:288-303` — add `--repo-name` argument
- Modify: `scripts/compute-matrices.py:173-177` — use repo-name for `.` display
- Modify: `.github/workflows/reactor.yml:495` — pass `--repo-name` flag
- Test: `tests/test-ci-scripts.py`

**Interfaces:**
- Consumes: `load_pipeline()` from Task 1 (now returns L1 with `.` repo)
- Produces: matrix entry with `name` set to `--repo-name` value when repo is `.`

- [ ] **Step 1: Write failing test for repo-name mapping**

```python
@test('single-repo: --repo-name maps . to display name in matrix')
def _():
    with tempfile.TemporaryDirectory() as tmpdir:
        result = subprocess.run(
            [sys.executable, COMPUTE_MATRICES,
             '--pipeline', os.path.join(tmpdir, 'nonexistent.yaml'),
             '--repo-name', 'my-project',
             '--preview'],
            capture_output=True, text=True, timeout=10)
        assert result.returncode == 0, f'exit {result.returncode}: {result.stderr}'
        assert 'my-project' in result.stdout, \
            'matrix entry name should be my-project, not .'
        assert '"name": "."' not in result.stdout, \
            'matrix entry should not use . as display name when --repo-name is set'
```

- [ ] **Step 2: Run test to verify it fails**

Run: `python3 tests/test-ci-scripts.py -k 'repo-name maps'`
Expected: FAIL — `--repo-name` argument not recognized

- [ ] **Step 3: Add --repo-name argument to compute-matrices.py**

In `scripts/compute-matrices.py`, in the `main()` function's argument parser section (around line 303), add:

```python
    parser.add_argument('--repo-name', default='',
                        help='Display name for single-repo mode (replaces . in matrix name)')
```

- [ ] **Step 4: Thread repo-name into build_matrix**

In `scripts/compute-matrices.py`, modify the `build_matrix()` function signature to accept `repo_name`:

```python
def build_matrix(level, repo_name=''):
```

In the matrix entry name generation (around line 175), after computing `display_parts`:

```python
            display_parts = [name_overrides.get(r, r) for r in stack]
            if repo_name:
                display_parts = [repo_name if r == '.' else r for r in display_parts]
            name = ', '.join(display_parts)
```

In `main()`, pass `repo_name` to `build_matrix()`:

```python
            matrix = build_matrix(level, repo_name=args.repo_name)
```

And for the sliced case too:

```python
            matrices[key] = build_matrix(level, repo_name=args.repo_name)
```

- [ ] **Step 5: Run test to verify it passes**

Run: `python3 tests/test-ci-scripts.py -k 'repo-name maps'`
Expected: PASS

- [ ] **Step 6: Write test for --repo-name with no effect on named repos**

```python
@test('single-repo: --repo-name does not affect named repos in pipeline')
def _():
    result = subprocess.run(
        [sys.executable, COMPUTE_MATRICES,
         '--pipeline', PIPELINE,
         '--repo-name', 'should-not-appear',
         '--preview'],
        capture_output=True, text=True, timeout=10)
    assert result.returncode == 0, f'exit {result.returncode}: {result.stderr}'
    assert 'should-not-appear' not in result.stdout, \
        '--repo-name should only affect . repos, not named repos'
    assert 'platform' in result.stdout, 'named repos should keep their names'
```

- [ ] **Step 7: Run test to verify it passes**

Run: `python3 tests/test-ci-scripts.py -k 'does not affect named'`
Expected: PASS

- [ ] **Step 8: Pass --repo-name in reactor.yml**

In `.github/workflows/reactor.yml`, find the compute-matrices invocation (around line 495). Add `--repo-name` to the command:

```bash
          python3 .overunity/scripts/compute-matrices.py --pipeline="${{ needs.read-config.outputs.pipeline-path }}" --resume-from="${{ inputs.resume_from }}" --resume-repos="$RESUME_REPOS" --build-mode="${{ inputs.build_mode }}" --build-file="$BUILD_FILE" --repo-name="${{ github.event.repository.name }}" $TIMING_ARG >> "$GITHUB_OUTPUT"
```

- [ ] **Step 9: Write test for minimal config (no pipeline key)**

```python
@test('single-repo: read-config with minimal config produces valid output')
def _():
    with tempfile.NamedTemporaryFile(mode='w', suffix='.yaml', delete=False) as f:
        f.write('build:\n  provider: maven\n  java-version: "22"\n')
        f.flush()
        result = subprocess.run(
            [sys.executable, READ_CONFIG, '--config', f.name, '--json'],
            capture_output=True, text=True, timeout=10)
        os.unlink(f.name)
    assert result.returncode == 0, f'exit {result.returncode}: {result.stderr}'
    config = json.loads(result.stdout)
    assert config['OVERUNITY_BUILD_PROVIDER'] == 'maven'
    assert config['OVERUNITY_JAVA_VERSION'] == '22'
    assert config['OVERUNITY_PIPELINE'] == 'pipeline.yaml'
```

- [ ] **Step 10: Run test**

Run: `python3 tests/test-ci-scripts.py -k 'minimal config'`
Expected: PASS (read-config already handles this)

- [ ] **Step 11: Run full test suite**

Run: `python3 tests/test-ci-scripts.py`
Expected: All tests pass

- [ ] **Step 12: Commit**

```bash
git add scripts/compute-matrices.py .github/workflows/reactor.yml tests/test-ci-scripts.py
git commit -m "feat: display names for single-repo builds via --repo-name

compute-matrices.py accepts --repo-name to replace '.' with the actual
repo name in matrix entry names. reactor.yml passes github.event.repository.name.
Cascades through GH Actions job names, dashboard phases, and log notices.

Refs #94"
```

## References

- [2026-12-05-single-repo-mode-design.md] — design spec this plan implements
- [scripts/compute-matrices.py:127-129] — load_pipeline fallback
- [.github/workflows/reactor.yml:477-483] — config job synthetic pipeline
- [.github/workflows/reactor.yml:314-316] — warm-cache synthetic pipeline
- [.github/workflows/reactor.yml:648-748] — level1 job structure
- [scripts/build-level.sh:156-210] — build loop and artifact collection
- [tests/test-ci-scripts.py:4336-4365] — existing single-repo tests
- [GitHub #94] — tracking issue
