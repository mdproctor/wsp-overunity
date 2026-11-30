# Maven metadata snapshotVersions Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Focal issue:** #61 — Maven metadata: missing snapshotVersions in maven-metadata.xml

**Goal:** Move publish logic from the orchestration layer into provider
functions, and add the missing `<snapshotVersions>` block to Maven
metadata generation.

**Architecture:** Add two new provider interface functions
(`provider_publish_artifacts`, `provider_publish_metadata`). Implement
them in the Maven provider (porting and enhancing the inline Python
currently in `publish-packages.sh`). Add no-op stubs to all other
providers. Simplify `publish-packages.sh` to source the provider and
delegate. Remove the now-redundant `OVERUNITY_PUBLISH_FORMAT` config key.

**Tech Stack:** Bash (provider functions), Python (inline metadata
generation), Python (test suite)

## Global Constraints

- All provider functions follow the existing pattern: shell functions in
  `provider.sh`, sourced by the orchestration layer
- Python blocks are inline within shell functions (consistent with
  existing `provider_validate_artifacts`, `provider_parse_stats`)
- Tests use the existing `test-ci-scripts.py` test harness (decorator
  pattern, `tempfile.TemporaryDirectory`, subprocess for bash)
- Process substitution (`< <(...)`) for reading function output, never
  pipe-to-while

---

## Batch 1: Provider publish functions and Maven implementation

### Task 1: Add provider_publish_artifacts to Maven provider and test

**Files:**
- Modify: `scripts/providers/maven/provider.sh` — add function
- Modify: `tests/test-ci-scripts.py` — add test

**Interfaces:**
- Produces: `provider_publish_artifacts(artifact_dir, artifact_group)` →
  stdout lines of `key|path` format, one per publishable file

- [ ] **Step 1: Write the failing test**

Add to `tests/test-ci-scripts.py` before the `# ── Summary` section:

```python
@test('maven: provider_publish_artifacts lists jars and poms with maven/ prefix')
def _():
    with tempfile.TemporaryDirectory() as tmpdir:
        # Create mock artifact tree: artifact_group/artifact_name/version/files
        version_dir = os.path.join(tmpdir, 'myartifact', '1.0-SNAPSHOT')
        os.makedirs(version_dir)
        for name in ['myartifact-1.0-SNAPSHOT.jar', 'myartifact-1.0-SNAPSHOT.pom',
                      'myartifact-1.0-SNAPSHOT-sources.jar', '_remote.repositories']:
            open(os.path.join(version_dir, name), 'w').close()
        result = subprocess.run(
            ['bash', '-c',
             f'source scripts/providers/maven/provider.sh && provider_publish_artifacts "{tmpdir}" "io/myorg"'],
            capture_output=True, text=True, timeout=10, cwd=REPO_ROOT)
        assert result.returncode == 0, f'provider_publish_artifacts failed: {result.stderr}'
        lines = [l for l in result.stdout.strip().split('\n') if l]
        # Should list .jar, .pom, .xml, .module files — NOT _remote.repositories
        assert len(lines) == 3, f'expected 3 files (jar, pom, sources jar), got {len(lines)}: {lines}'
        keys = [l.split('|')[0] for l in lines]
        assert all(k.startswith('maven/') for k in keys), f'all keys should start with maven/: {keys}'
        paths = [l.split('|')[1] for l in lines]
        assert all(os.path.isfile(p) for p in paths), f'all paths should be valid files'
```

- [ ] **Step 2: Run test to verify it fails**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep -A1 'provider_publish_artifacts'`
Expected: FAIL — function not defined

- [ ] **Step 3: Implement provider_publish_artifacts in Maven provider**

Add to `scripts/providers/maven/provider.sh`, before the direct
invocation section (`if [ "${BASH_SOURCE[0]}" = "$0" ]`):

```bash
provider_publish_artifacts() {
  local artifact_dir="$1"
  local artifact_group="$2"
  python3 -c "
import os
artifact_dir = '$artifact_dir'
artifact_group = '$artifact_group'
for root, dirs, files in os.walk(artifact_dir):
    for f in files:
        if f.endswith(('.jar', '.pom', '.xml', '.module')):
            full = os.path.join(root, f)
            rel = os.path.relpath(full, os.path.dirname(artifact_dir))
            print(f'maven/{rel}|{full}')
" 2>/dev/null
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep -A1 'provider_publish_artifacts'`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add scripts/providers/maven/provider.sh tests/test-ci-scripts.py
git commit -m "feat(maven): add provider_publish_artifacts function

Moves artifact enumeration from publish-packages.sh orchestrator into
the Maven provider. Returns key|path lines for all publishable files.

Refs #61

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

### Task 2: Add provider_publish_metadata to Maven provider with snapshotVersions and test

**Files:**
- Modify: `scripts/providers/maven/provider.sh` — add function
- Modify: `tests/test-ci-scripts.py` — add test

**Interfaces:**
- Produces: `provider_publish_metadata(artifact_dir, artifact_group)` →
  stdout lines of `key|path` format for generated metadata files

- [ ] **Step 1: Write the failing test**

Add to `tests/test-ci-scripts.py` before the `# ── Summary` section:

```python
@test('maven: provider_publish_metadata generates snapshotVersions in metadata XML')
def _():
    with tempfile.TemporaryDirectory() as tmpdir:
        version_dir = os.path.join(tmpdir, 'myartifact', '1.0-SNAPSHOT')
        os.makedirs(version_dir)
        # Create artifact files that the metadata generator will enumerate
        for name in ['myartifact-1.0-SNAPSHOT.jar', 'myartifact-1.0-SNAPSHOT.pom',
                      'myartifact-1.0-SNAPSHOT-sources.jar']:
            open(os.path.join(version_dir, name), 'w').close()
        result = subprocess.run(
            ['bash', '-c',
             f'source scripts/providers/maven/provider.sh && provider_publish_metadata "{tmpdir}" "io/myorg"'],
            capture_output=True, text=True, timeout=10, cwd=REPO_ROOT)
        assert result.returncode == 0, f'provider_publish_metadata failed: {result.stderr}'
        lines = [l for l in result.stdout.strip().split('\n') if l]
        assert len(lines) >= 1, f'expected at least 1 metadata file, got {len(lines)}'
        # Check the version-level metadata was generated
        version_meta = os.path.join(version_dir, 'maven-metadata.xml')
        assert os.path.exists(version_meta), 'maven-metadata.xml not generated in version dir'
        import xml.etree.ElementTree as ET
        tree = ET.parse(version_meta)
        root = tree.getroot()
        # Verify snapshotVersions block exists
        versioning = root.find('versioning')
        assert versioning is not None, 'missing <versioning>'
        sv = versioning.find('snapshotVersions')
        assert sv is not None, 'missing <snapshotVersions> block'
        entries = sv.findall('snapshotVersion')
        assert len(entries) == 3, f'expected 3 snapshotVersion entries (jar, pom, sources jar), got {len(entries)}'
        # Verify classifier detection
        extensions = {(e.findtext('extension'), e.findtext('classifier') or '') for e in entries}
        assert ('jar', '') in extensions, 'missing jar entry without classifier'
        assert ('pom', '') in extensions, 'missing pom entry'
        assert ('jar', 'sources') in extensions, 'missing sources jar entry'
        # All entries should have <value> and <updated>
        for e in entries:
            assert e.findtext('value'), 'snapshotVersion missing <value>'
            assert e.findtext('updated'), 'snapshotVersion missing <updated>'
```

- [ ] **Step 2: Run test to verify it fails**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep -A1 'provider_publish_metadata'`
Expected: FAIL — function not defined

- [ ] **Step 3: Implement provider_publish_metadata in Maven provider**

Add to `scripts/providers/maven/provider.sh`, after
`provider_publish_artifacts`:

```bash
provider_publish_metadata() {
  local artifact_dir="$1"
  local artifact_group="$2"
  python3 -c "
import os, re
from datetime import datetime, timezone

artifact_dir = '$artifact_dir'
artifact_group = '$artifact_group'
group_id = artifact_group.replace('/', '.') if artifact_group else ''
group_last = artifact_group.rsplit('/', 1)[-1] if artifact_group else ''
now = datetime.now(timezone.utc)
ts = now.strftime('%Y%m%d.%H%M%S')
updated = now.strftime('%Y%m%d%H%M%S')

for artifact_name in os.listdir(artifact_dir):
    artifact_path = os.path.join(artifact_dir, artifact_name)
    if not os.path.isdir(artifact_path):
        continue
    for version in os.listdir(artifact_path):
        version_path = os.path.join(artifact_path, version)
        if not os.path.isdir(version_path) or 'SNAPSHOT' not in version:
            continue
        base_version = version
        jars = [f for f in os.listdir(version_path)
                if f.endswith('.jar')
                and not f.endswith('-sources.jar')
                and not f.endswith('-javadoc.jar')]
        if not jars:
            continue
        build_num = 1
        for j in jars:
            m = re.search(r'-(\d+)\.jar$', j)
            if m:
                build_num = max(build_num, int(m.group(1)))
        snapshot_version = base_version.replace('-SNAPSHOT', '') + '-' + ts + '-' + str(build_num)

        # Build snapshotVersions entries
        sv_entries = ''
        for f_name in sorted(os.listdir(version_path)):
            if not f_name.startswith(artifact_name):
                continue
            ext_match = re.search(r'\.(jar|pom|module)$', f_name)
            if not ext_match:
                continue
            ext = ext_match.group(1)
            classifier = ''
            # Pattern: {artifact}-{version-or-snapshot}-{classifier}.{ext}
            # Strip artifact name prefix, then look for classifier after version
            remainder = f_name[len(artifact_name):]
            cm = re.search(r'-([a-zA-Z][\w-]*)\.{}$'.format(re.escape(ext)), remainder)
            if cm:
                classifier = cm.group(1)
            classifier_xml = f'<classifier>{classifier}</classifier>' if classifier else ''
            sv_entries += f'''
      <snapshotVersion>
        {classifier_xml}<extension>{ext}</extension>
        <value>{snapshot_version}</value>
        <updated>{updated}</updated>
      </snapshotVersion>'''

        metadata = f'''<?xml version=\"1.0\" encoding=\"UTF-8\"?>
<metadata modelVersion=\"1.1.0\">
  <groupId>{group_id}</groupId>
  <artifactId>{artifact_name}</artifactId>
  <version>{base_version}</version>
  <versioning>
    <snapshot>
      <timestamp>{ts}</timestamp>
      <buildNumber>{build_num}</buildNumber>
    </snapshot>
    <lastUpdated>{updated}</lastUpdated>
    <snapshotVersions>{sv_entries}
    </snapshotVersions>
  </versioning>
</metadata>
'''
        meta_path = os.path.join(version_path, 'maven-metadata.xml')
        with open(meta_path, 'w') as mf:
            mf.write(metadata)
        print(f'maven/{group_last}/{artifact_name}/{version}/maven-metadata.xml|{meta_path}')
" 2>/dev/null
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep -A1 'provider_publish_metadata'`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add scripts/providers/maven/provider.sh tests/test-ci-scripts.py
git commit -m "feat(maven): add provider_publish_metadata with snapshotVersions

Generates maven-metadata.xml including <snapshotVersions> entries for
each artifact file — extension, classifier, and snapshot version. Ports
and enhances the metadata generation from casehub-all.

Refs #61

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

## Batch 2: Stubs, orchestrator, config cleanup, and interface doc

### Task 3: Add no-op stubs to all other providers and update INTERFACE.md

**Files:**
- Modify: `scripts/providers/npm/provider.sh` — add stubs
- Modify: `scripts/providers/gradle/provider.sh` — add stubs
- Modify: `scripts/providers/rust/provider.sh` — add stubs
- Modify: `scripts/providers/dotnet/provider.sh` — add stubs
- Modify: `scripts/providers/custom/provider.sh` — add stubs
- Modify: `scripts/providers/INTERFACE.md` — add new functions
- Modify: `tests/test-ci-scripts.py` — add interface compliance test

**Interfaces:**
- Consumes: same function signatures as Task 1 and Task 2
- Produces: all providers export `provider_publish_artifacts` and
  `provider_publish_metadata` (stubs output nothing)

- [ ] **Step 1: Write the failing test**

Add to `tests/test-ci-scripts.py` before the `# ── Summary` section:

```python
@test('providers: all providers export provider_publish_artifacts and provider_publish_metadata')
def _():
    providers_dir = os.path.join(REPO_ROOT, 'scripts', 'providers')
    for provider in ['maven', 'npm', 'gradle', 'rust', 'dotnet', 'custom']:
        provider_sh = os.path.join(providers_dir, provider, 'provider.sh')
        if not os.path.exists(provider_sh):
            continue
        for func in ['provider_publish_artifacts', 'provider_publish_metadata']:
            result = subprocess.run(
                ['bash', '-c', f'source {provider_sh} && type {func}'],
                capture_output=True, text=True, timeout=10, cwd=REPO_ROOT)
            assert result.returncode == 0, \
                f'{provider}/provider.sh missing {func}'
```

- [ ] **Step 2: Run test to verify it fails**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep -A1 'all providers export'`
Expected: FAIL — npm/gradle/rust/dotnet/custom missing functions

- [ ] **Step 3: Add stubs to each provider**

Add these two functions to each of `npm/provider.sh`,
`gradle/provider.sh`, `rust/provider.sh`, `dotnet/provider.sh`, and
`custom/provider.sh`, before the last function in each file:

```bash
provider_publish_artifacts() {
  :
}

provider_publish_metadata() {
  :
}
```

- [ ] **Step 4: Update INTERFACE.md**

Add to the Required Functions table in `scripts/providers/INTERFACE.md`:

```
| `provider_publish_artifacts` | `artifact_dir artifact_group` | `key\|path` lines (stdout) | List publishable files with format-appropriate keys |
| `provider_publish_metadata` | `artifact_dir artifact_group` | `key\|path` lines (stdout) | Generate and list format-specific metadata files |
```

- [ ] **Step 5: Run test to verify it passes**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep -A1 'all providers export'`
Expected: PASS

- [ ] **Step 6: Commit**

```bash
git add scripts/providers/
git add tests/test-ci-scripts.py
git commit -m "feat(providers): add publish function stubs and update interface

All providers now export provider_publish_artifacts and
provider_publish_metadata. Non-Maven providers have no-op stubs.
INTERFACE.md documents the new contract.

Refs #61

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

### Task 4: Simplify publish-packages.sh and remove PUBLISH_FORMAT

**Files:**
- Modify: `scripts/publish-packages.sh` — replace inline Python with
  provider calls, source provider, remove PUBLISH_FORMAT
- Modify: `scripts/read-config.py:72` — remove PUBLISH_FORMAT line
- Modify: `docs/configuration.md` — remove `format` from publish section
- Modify: `tests/fixtures/sample-overunity.yaml:20` — remove `format: maven`
- Modify: `tests/test-ci-scripts.py` — add orchestrator test

**Interfaces:**
- Consumes: `provider_publish_artifacts` and `provider_publish_metadata`
  from Tasks 1 and 2

- [ ] **Step 1: Write the failing test**

Add to `tests/test-ci-scripts.py` before the `# ── Summary` section:

```python
@test('publish: publish-packages.sh sources provider and has no inline artifact logic')
def _():
    publish_path = os.path.join(REPO_ROOT, 'scripts', 'publish-packages.sh')
    with open(publish_path) as f:
        content = f.read()
    # Must source the provider
    assert 'source' in content and 'provider.sh' in content, \
        'publish-packages.sh must source the build provider'
    # Must call provider functions
    assert 'provider_publish_artifacts' in content, \
        'publish-packages.sh must call provider_publish_artifacts'
    assert 'provider_publish_metadata' in content, \
        'publish-packages.sh must call provider_publish_metadata'
    # Must NOT contain inline Python artifact walking
    assert "os.walk(artifact_dir)" not in content, \
        'publish-packages.sh should not contain inline Python artifact walking'
    # Must NOT reference PUBLISH_FORMAT
    assert 'PUBLISH_FORMAT' not in content, \
        'publish-packages.sh should not reference PUBLISH_FORMAT'


@test('config: OVERUNITY_PUBLISH_FORMAT removed from read-config.py')
def _():
    config_path = os.path.join(REPO_ROOT, 'scripts', 'read-config.py')
    with open(config_path) as f:
        content = f.read()
    assert 'OVERUNITY_PUBLISH_FORMAT' not in content, \
        'read-config.py should not export OVERUNITY_PUBLISH_FORMAT'
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `python3 tests/test-ci-scripts.py 2>&1 | grep -E -A1 'sources provider|PUBLISH_FORMAT removed'`
Expected: FAIL — both tests fail

- [ ] **Step 3: Rewrite publish-packages.sh**

Replace the entire file with:

```bash
#!/usr/bin/env bash
# publish-packages.sh — publish verified-green artifacts via the configured backend.
#
# Delegates artifact enumeration and metadata generation to the build
# provider. Delegates the actual upload to the publish backend.
#
# Usage:
#   bash scripts/publish-packages.sh [--dry-run]
#
# Required env:
#   OVERUNITY_PUBLISH_TARGET — backend name (github-pages, r2, none)
#   OVERUNITY_BUILD_PROVIDER — provider name (maven, npm, gradle, etc.)
#   OVERUNITY_ARTIFACT_GROUP, OVERUNITY_CACHE_PATH from config

set -euo pipefail

SCRIPTS_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
DRY_RUN=false
if [ "${1:-}" = "--dry-run" ]; then DRY_RUN=true; fi

PUBLISH_TARGET="${OVERUNITY_PUBLISH_TARGET:-none}"
BUILD_PROVIDER="${OVERUNITY_BUILD_PROVIDER:-maven}"
CACHE_PATH="${OVERUNITY_CACHE_PATH:-$HOME/.m2/repository}"
ARTIFACT_GROUP="${OVERUNITY_ARTIFACT_GROUP:-}"
ARTIFACT_DIR="$CACHE_PATH${ARTIFACT_GROUP:+/$ARTIFACT_GROUP}"

# Source the publish backend
BACKEND_SH="$SCRIPTS_DIR/backends/publish/$PUBLISH_TARGET/backend.sh"
if [ ! -f "$BACKEND_SH" ]; then
  echo "ERROR: Unknown publish target '$PUBLISH_TARGET' — no backend at $BACKEND_SH"
  exit 1
fi
source "$BACKEND_SH"

# Source the build provider
PROVIDER_SH="$SCRIPTS_DIR/providers/$BUILD_PROVIDER/provider.sh"
if [ ! -f "$PROVIDER_SH" ]; then
  echo "ERROR: Unknown build provider '$BUILD_PROVIDER' — no provider at $PROVIDER_SH"
  exit 1
fi
source "$PROVIDER_SH"

# Check backend is configured
if ! publish_check; then
  exit 1
fi

if [ ! -d "$ARTIFACT_DIR" ]; then
  echo "ERROR: $ARTIFACT_DIR not found — build must populate cache first"
  exit 1
fi

echo "==> Publishing artifacts (provider=$BUILD_PROVIDER target=$PUBLISH_TARGET)"

UPLOADED=0

# Upload artifacts
while IFS='|' read -r key local_path; do
  if [ -f "$local_path" ]; then
    publish_upload "$key" "$local_path"
    UPLOADED=$((UPLOADED + 1))
  fi
done < <(provider_publish_artifacts "$ARTIFACT_DIR" "$ARTIFACT_GROUP")

# Generate and upload metadata
while IFS='|' read -r key local_path; do
  publish_upload "$key" "$local_path"
  UPLOADED=$((UPLOADED + 1))
done < <(provider_publish_metadata "$ARTIFACT_DIR" "$ARTIFACT_GROUP")

echo "==> Uploaded $UPLOADED files"

publish_finalize

echo "==> Publish complete"
```

- [ ] **Step 4: Remove PUBLISH_FORMAT from read-config.py**

In `scripts/read-config.py`, remove the line:
```python
        'OVERUNITY_PUBLISH_FORMAT': publish.get('format', 'maven'),
```

Also remove the docstring line:
```
  OVERUNITY_PUBLISH_FORMAT      — maven | npm | generic
```

- [ ] **Step 5: Remove format from docs/configuration.md**

In `docs/configuration.md`, remove the `format` row from the publish
table (line 147):
```
| `format` | string | `maven` | Artifact layout: `maven`, `npm`, `generic` |
```

Remove the `format: maven` line from the complete example (line 65):
```yaml
  format: maven
```

Remove the `OVERUNITY_PUBLISH_FORMAT` row from the Environment Variables
table (line 195):
```
| `OVERUNITY_PUBLISH_FORMAT` | `publish.format` |
```

- [ ] **Step 6: Remove format from test fixture**

In `tests/fixtures/sample-overunity.yaml`, remove line 20:
```yaml
  format: maven
```

- [ ] **Step 7: Run all tests**

Run: `python3 tests/test-ci-scripts.py`
Expected: All tests pass (including existing publish tests and new ones)

- [ ] **Step 8: Commit**

```bash
git add scripts/publish-packages.sh scripts/read-config.py docs/configuration.md tests/
git commit -m "feat: delegate publish to provider, remove PUBLISH_FORMAT

publish-packages.sh now sources the build provider and calls
provider_publish_artifacts/provider_publish_metadata instead of
containing inline Maven-specific Python. PUBLISH_FORMAT config key
removed — the provider determines its own format.

Refs #61

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>"
```

## References

- [2026-11-30-maven-metadata-snapshot-versions-design.md] — design spec
- `scripts/publish-packages.sh` — current orchestrator with inline Maven logic
- `scripts/providers/maven/provider.sh` — Maven provider
- `scripts/providers/INTERFACE.md` — provider contract
- casehub-all `docs/publish-packages.sh:88-122` — snapshotVersions reference
- `scripts/read-config.py:72` — PUBLISH_FORMAT config
- `docs/configuration.md:147` — PUBLISH_FORMAT documentation
- GitHub #61 — focal issue
