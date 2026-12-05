# Reactor Expression Consolidation Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Focal issue:** #96 — reactor.yml startup_failure when called via workflow_call

**Goal:** Fix the startup_failure by extracting level execution into a reusable inner workflow (`build-level.yml`), reducing reactor.yml's expression count from 627 to ~317.

**Architecture:** Split reactor.yml into orchestrator (job ordering, config passing) and execution template (build-level.yml — setup, build, artifacts). Each level call passes 10 inputs (the workflow_call limit), with read-config outputs packed into a single JSON blob. The inner workflow unpacks config in a resolve step and executes the existing build lifecycle unchanged.

**Tech Stack:** GitHub Actions YAML, Python (tests), Bash (config unpacking)

## Global Constraints

- No changes to consumer-facing APIs (overunity.yaml, pipeline.yaml, workflow call interface)
- No changes to build execution (build-level.sh, providers, run-with-progress.sh)
- reactor.yml expression count must stay under 450 (50-expression buffer from ~500 limit)
- All existing tests must pass
- actionlint must pass on both reactor.yml and build-level.yml

---

## Batch 1: TDD foundation — regression tests before refactoring

### Task 1: Add expression count and actionlint regression tests

**Files:**
- Modify: `tests/test-ci-scripts.py` — add expression count and linting tests
- Test: `tests/test-ci-scripts.py`

**Interfaces:**
- Consumes: `.github/workflows/reactor.yml` (expression counting)
- Produces: Tests that gate the refactor — if expression count exceeds 450, tests fail

- [ ] **Step 1: Write expression count test**

Add to `tests/test-ci-scripts.py` after the single-repo tests:

```python
# ── Expression count regression tests ────────────────────────────

@test('expressions: reactor.yml stays under 450 expressions')
def _():
    """GitHub Actions has an undocumented ~500 expression limit for
    reusable workflows. 450 gives a 50-expression buffer."""
    import re
    reactor_path = os.path.join(REPO_ROOT, '.github', 'workflows', 'reactor.yml')
    with open(reactor_path) as f:
        content = f.read()
    exprs = re.findall(r'\$\{\{(.+?)\}\}', content, re.DOTALL)
    count = len(exprs)
    assert count <= 450, \
        f'reactor.yml has {count} expressions (limit: 450). ' \
        f'Extract repeated expressions into scripts or build-level.yml.'
```

- [ ] **Step 2: Run test to verify it FAILS (current count is 627)**

Run: `python3 tests/test-ci-scripts.py -k 'stays under 450'`
Expected: FAIL — `reactor.yml has 627 expressions (limit: 450)`

This test is our TDD "red" — it will turn green only after the refactor.

- [ ] **Step 3: Write actionlint validation test**

```python
@test('expressions: actionlint passes on reactor.yml')
def _():
    """Validate workflow YAML structure and expressions."""
    result = subprocess.run(
        ['actionlint', os.path.join(REPO_ROOT, '.github', 'workflows', 'reactor.yml')],
        capture_output=True, text=True, timeout=30)
    # Filter out shellcheck info-level and known false positives
    errors = [line for line in result.stdout.splitlines()
              if line.strip() and 'shellcheck reported' not in line
              and 'SC2086' not in line and 'SC2129' not in line
              and 'SC2155' not in line and 'SC1090' not in line]
    # Allow empty string warning (line 85, resume_from choice) and
    # missing output property warnings (actionlint can't trace cross-job)
    errors = [e for e in errors if 'string should not be empty' not in e
              and 'is not defined in object type' not in e]
    assert not errors, f'actionlint errors:\n' + '\n'.join(errors)
```

- [ ] **Step 4: Run test to verify it passes**

Run: `python3 tests/test-ci-scripts.py -k 'actionlint passes'`
Expected: PASS (actionlint found only shellcheck and false-positive warnings)

- [ ] **Step 5: Commit**

```bash
git add tests/test-ci-scripts.py
git commit -m "test: expression count and actionlint regression tests for reactor.yml

Red test: reactor.yml has 627 expressions, limit is 450.
Will turn green after extracting level jobs into build-level.yml.

Refs #96"
```

## Batch 2: Create build-level.yml — the execution template

### Task 2: Create the inner reusable workflow

**Files:**
- Create: `.github/workflows/build-level.yml` — inner workflow with 10 inputs, config unpacking, full build lifecycle
- Test: `tests/test-ci-scripts.py`

**Interfaces:**
- Consumes: 10 `workflow_call` inputs (level, matrix_json, timeout, config_json, build_mode, build_args, resume_from, source_run_id, build_flags, single_repo)
- Produces: A complete build job that replaces the inline level1-7 blocks

The inner workflow must be functionally identical to the current level1
job. To ensure this, we extract build-level.yml from the CURRENT level1
job content, replacing `needs.read-config.outputs.*` with
`steps.config.outputs.*` and `inputs.build_mode` etc.

- [ ] **Step 1: Snapshot the current level1 job for reference**

Read `.github/workflows/reactor.yml` lines 648-751 (the full level1 job).
This is the reference implementation — build-level.yml must produce
identical behavior.

- [ ] **Step 2: Create build-level.yml**

Create `.github/workflows/build-level.yml` with:

1. `workflow_call` trigger with 10 inputs
2. Single `build` job with matrix strategy from `inputs.matrix_json`
3. Config unpacking step that parses `inputs.config_json` into step outputs
4. All remaining steps from level1, with references rewritten:
   - `needs.read-config.outputs.X` → `steps.config.outputs.X`
   - `needs.config.outputs.build-flags` → `inputs.build_flags`
   - `needs.config.outputs.single-repo` → `inputs.single_repo`
   - `inputs.build_mode` (unchanged — same name in inner workflow)
   - `secrets.X` → `secrets.X` (passed via `secrets: inherit`)
   - `matrix.X` → `matrix.X` (unchanged — same matrix context)
5. Level-specific values use `inputs.level` instead of hardcoded `L1`

The config unpacking step:

```yaml
      - name: Unpack config
        id: config
        run: |
          python3 -c "
          import json, os
          config = json.loads('''${{ inputs.config_json }}''')
          with open(os.environ['GITHUB_OUTPUT'], 'a') as f:
              for key, value in config.items():
                  if '\n' in str(value):
                      import hashlib
                      delim = hashlib.md5(key.encode()).hexdigest()[:8]
                      f.write(f'{key}<<{delim}\n{value}\n{delim}\n')
                  else:
                      f.write(f'{key}={value}\n')
          "
```

The artifact upload step uses `inputs.level` for the name:

```yaml
      - name: Upload artifacts
        if: inputs.build_mode != 'dry' && inputs.build_mode != 'test'
        uses: actions/upload-artifact@v4
        with:
          name: "m2-${{ inputs.level }}-${{ matrix.name }}"
          path: /tmp/m2-upload
          retention-days: 1
          compression-level: 1
          if-no-files-found: warn
```

- [ ] **Step 3: Write actionlint test for build-level.yml**

```python
@test('expressions: actionlint passes on build-level.yml')
def _():
    bl_path = os.path.join(REPO_ROOT, '.github', 'workflows', 'build-level.yml')
    if not os.path.exists(bl_path):
        return  # skip if not yet created
    result = subprocess.run(
        ['actionlint', bl_path],
        capture_output=True, text=True, timeout=30)
    errors = [line for line in result.stdout.splitlines()
              if line.strip() and 'shellcheck reported' not in line
              and 'SC2086' not in line and 'SC2129' not in line
              and 'SC2155' not in line and 'SC1090' not in line]
    errors = [e for e in errors if 'is not defined in object type' not in e]
    assert not errors, f'actionlint errors in build-level.yml:\n' + '\n'.join(errors)
```

- [ ] **Step 4: Run actionlint on build-level.yml**

Run: `actionlint .github/workflows/build-level.yml`
Expected: No errors (shellcheck warnings are OK)

- [ ] **Step 5: Verify YAML is valid**

Run: `python3 -c "import yaml; yaml.safe_load(open('.github/workflows/build-level.yml')); print('valid')"`
Expected: `valid`

- [ ] **Step 6: Run all tests**

Run: `python3 tests/test-ci-scripts.py`
Expected: All pass except the expression count test (still red — reactor.yml hasn't been slimmed yet)

- [ ] **Step 7: Commit**

```bash
git add .github/workflows/build-level.yml tests/test-ci-scripts.py
git commit -m "feat: create build-level.yml — reusable workflow for level execution

Extracts the common level job template into a standalone workflow.
Accepts 10 inputs (workflow_call limit), unpacks config JSON in a
resolve step. Functionally identical to the inline level jobs.

reactor.yml will be refactored to call this in the next task.

Refs #96"
```

## Batch 3: Refactor reactor.yml — replace inline levels with workflow calls

### Task 3: Slim reactor.yml by calling build-level.yml

**Files:**
- Modify: `.github/workflows/reactor.yml` — replace 7 inline level jobs with 7 workflow calls
- Test: `tests/test-ci-scripts.py`

**Interfaces:**
- Consumes: build-level.yml from Task 2
- Produces: reactor.yml with ~317 expressions (under 450 limit)

- [ ] **Step 1: Count expressions before refactor**

```bash
python3 -c "import re; content=open('.github/workflows/reactor.yml').read(); print(f'Before: {len(re.findall(chr(36)+chr(123)+chr(123), content))} expressions')"
```

Record the number for comparison.

- [ ] **Step 2: Replace level1 job with workflow call**

Replace the entire `level1:` job block (from `level1:` to just before
`level2:`) with:

```yaml
  level1:
    needs: [read-config, config, prepare]
    if: always() && !cancelled() && (inputs.resume_from == '' || inputs.resume_from == 'L1')
    uses: mdproctor/overunity/.github/workflows/build-level.yml@main
    with:
      level: L1
      matrix_json: ${{ toJSON(fromJSON(needs.config.outputs.matrices).l1) }}
      timeout: ${{ fromJSON(needs.config.outputs.timeouts).l1 }}
      config_json: ${{ toJSON(needs.read-config.outputs) }}
      build_mode: ${{ inputs.build_mode }}
      build_args: ${{ inputs.build_args }}
      resume_from: ${{ inputs.resume_from }}
      source_run_id: ${{ inputs.source_run_id || '' }}
      build_flags: ${{ needs.config.outputs.build-flags }}
      single_repo: ${{ needs.config.outputs.single-repo }}
    secrets: inherit
```

- [ ] **Step 3: Replace level2-7 with workflow calls**

Same pattern as level1, with two differences per level:
- `needs:` includes the previous level (e.g., level2 needs level1)
- `if:` checks the previous level's result
- Matrix/timeout keys use the level number (l2, l3, etc.)

Level2 template:
```yaml
  level2:
    needs: [read-config, config, prepare, level1]
    if: always() && !cancelled() && (needs.level1.result == 'success' || inputs.resume_from == 'L2')
    uses: mdproctor/overunity/.github/workflows/build-level.yml@main
    with:
      level: L2
      matrix_json: ${{ toJSON(fromJSON(needs.config.outputs.matrices).l2) }}
      timeout: ${{ fromJSON(needs.config.outputs.timeouts).l2 }}
      config_json: ${{ toJSON(needs.read-config.outputs) }}
      build_mode: ${{ inputs.build_mode }}
      build_args: ${{ inputs.build_args }}
      resume_from: ${{ inputs.resume_from }}
      source_run_id: ${{ inputs.source_run_id || '' }}
      build_flags: ${{ needs.config.outputs.build-flags }}
      single_repo: ${{ needs.config.outputs.single-repo }}
    secrets: inherit
```

Repeat for level3 (needs level2, checks level2.result, L3/l3), through
level7 (needs level6, checks level6.result, L7/l7). Note: level7 has
no `resume_from` option in the `if:` — it's the last level.

- [ ] **Step 4: Count expressions after refactor**

```bash
python3 -c "import re; content=open('.github/workflows/reactor.yml').read(); print(f'After: {len(re.findall(chr(36)+chr(123)+chr(123), content))} expressions')"
```

Expected: ~300-320 (well under 450)

- [ ] **Step 5: Run expression count test (should turn green)**

Run: `python3 tests/test-ci-scripts.py -k 'stays under 450'`
Expected: PASS — the TDD red test from Task 1 is now green

- [ ] **Step 6: Run actionlint on reactor.yml**

Run: `actionlint .github/workflows/reactor.yml`
Expected: No new errors. Existing shellcheck warnings OK.

- [ ] **Step 7: Run full test suite**

Run: `python3 tests/test-ci-scripts.py`
Expected: All tests pass

- [ ] **Step 8: Verify finalize/publish jobs still reference level results correctly**

Manually inspect the finalize job's `needs:` and result checks. All
7 level jobs are still named `level1`-`level7` in reactor.yml, so
`needs.levelN.result` references are unchanged.

- [ ] **Step 9: Commit**

```bash
git add .github/workflows/reactor.yml
git commit -m "refactor: replace 7 inline level jobs with build-level.yml calls

reactor.yml expression count: 627 → ~310. Well under the ~500
reusable workflow expression limit that caused startup_failure.

Each level call passes 10 inputs to build-level.yml via workflow_call.
Config values packed into JSON blob, unpacked in resolve step.
No change to consumer-facing behavior.

Fixes #96

Refs #96"
```

## References

- [2026-12-05-reactor-expression-consolidation-design.md] — design spec
- [.github/workflows/reactor.yml:648-751] — level1 job template
- [scripts/build-level.sh] — build execution (unchanged)
- [scripts/compute-matrices.py] — matrix generation (unchanged)
- [tests/test-ci-scripts.py] — test suite
- [GitHub #96] — tracking issue
