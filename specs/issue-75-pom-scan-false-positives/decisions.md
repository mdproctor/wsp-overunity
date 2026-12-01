# Decisions — POM Scan False Positives (#75)

## D1: Expand SKIP_PARTS to cover tool/IDE directories

**Choice:** Add `.idea`, `.vscode`, `.gradle`, `.settings`, `out`, `.project` to `SKIP_PARTS`
**Alternatives:**
- Allowlist-only approach (only scan declared modules, ignore SKIP_PARTS) — fragile when root POM has no `<modules>` section
**Rationale:** Defense in depth — SKIP_PARTS catches tool directories regardless of whether the parent POM declares modules. Many directories (`.idea`, `.vscode`) can contain cached POM fragments that cause false matches.
**Trade-offs:** Minimal — these are universally non-source directories. A repo with a legitimate module named `.idea` would be filtered, but that's not a real scenario.
**Sources:** `scripts/check-cycles.py:26-30` (current SKIP_PARTS), issue #75
**Exploration:** quick
**Status:** captured

## D2: GroupId-qualified artifact collection

**Choice:** `scan_artifacts` reads the effective groupId (own `<groupId>` or inherited from `<parent><groupId>`) and only collects artifacts matching the target group (`--group` / `MAVEN_GROUP`)
**Alternatives:**
- Key `art_to_repo` on `groupId:artifactId` tuple — same effect but carries the groupId through the data model unnecessarily when the scanner is already scoped to a single group
- Keep artifactId-only but deduplicate later — defers the problem, harder to reason about
**Rationale:** Maven artifact identity is `groupId:artifactId`. The scanner already filters dependencies by groupId (`scan_deps` line 139: `if g == group`), but `scan_artifacts` collects all artifactIds regardless of groupId. This asymmetry is the root cause of naming collisions between different-groupId modules.
**Trade-offs:** Modules that inherit groupId from a parent POM outside the scanned tree won't have a resolvable groupId — these should be skipped with a warning rather than silently included.
**Sources:** `scripts/check-cycles.py:95-108` (scan_artifacts), `scripts/check-cycles.py:139` (groupId filter in scan_deps)
**Exploration:** quick
**Depends on:** D1 (SKIP_PARTS filtering runs before groupId check)
**Status:** captured

## D3: Collision detection and skip

**Choice:** When building `art_to_repo`, if the same artifact (same groupId, matching target group) is found in two repos, warn to stderr and exclude the artifact from dependency analysis
**Alternatives:**
- Fail the scan on collision — too aggressive for a diagnostic tool
- First-wins silently (current behavior) — produces false positives without any signal
- Last-wins — same problem, different wrong answer
**Rationale:** Same groupId + same artifactId in two repos is a real conflict worth surfacing, but the scanner shouldn't attribute the artifact to either repo since it can't determine ownership. Skipping it removes the false positive; the warning tells the user to investigate.
**Trade-offs:** A genuine cross-repo dependency through a colliding artifact won't be detected. The warning makes this visible.
**Sources:** `scripts/check-cycles.py:278-281` (art_to_repo construction), issue #75
**Exploration:** quick
**Depends on:** D2 (groupId qualification runs before collision detection)
**Status:** captured
