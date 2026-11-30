# Documentation Revision Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.

**Focal issue:** #65 — Documentation revision: single-source docs, website build, landing page redesign

**Goal:** Fix all factual errors across docs, README, and website; establish docs/ as the single source of truth; add a build script to auto-generate website docs from markdown; redesign the landing page.

**Architecture:** docs/*.md files are the single source of truth. The README links to them without duplicating content. A Python build script (`scripts/build-docs.py`) converts docs/*.md to website/docs/ HTML using the existing style.css. The deploy-pages workflow runs the build script before deploying.

**Tech Stack:** Markdown, HTML/CSS, Python 3 (build script), GitHub Actions YAML

**Note on tooling:** This is a documentation-only issue. All files are non-code (markdown, HTML, CSS, Python scripts). IntelliJ MCP is not applicable — all edits use the Edit tool or Write tool directly.

## Global Constraints

- docs/ is the single source of truth — no content duplication elsewhere
- `publish.format` has been removed from the codebase — remove all references
- Provider interface has 18 required + 2 optional = 20 functions (not 12 or 13)
- Events are embedded in `current.events[]` within the progress KV — there is no separate `event-log` KV key
- Phase merge is server-side write-time (not client-side read-time)
- `provider_heal()` has shipped — it is not planned/TODO
- Daily KV write budget is ~76/build (not ~1000)
- All workflow references use `@main` (not `@v1`)

---

## Batch 1: Fix docs/ — establish single source of truth

After this batch, all 7 existing docs are factually correct and a new events.md exists. The docs/ directory is the authoritative reference.

### Task 1: Fix backends.md — events, phase merge, daily budget

**Files:**
- Modify: `docs/backends.md`

**Interfaces:**
- Produces: corrected backends documentation that other tasks reference

- [ ] **Step 1: Rewrite the events/KV section (backends.md lines 177-189)**

The "Event log in a single KV key" section describes a fictional implementation — a separate `event-log` KV key with a standalone `emitEvent()` function. The actual implementation embeds events in `current.events[]` within the progress object.

Replace the section "6. Event log in a single KV key" with:

```markdown
**6. Embedded event log**

Events are embedded directly in the `current` progress object as
`current.events[]` — not stored in a separate KV key. When a phase
transition is written, the Worker appends an event to the array in the
same KV write:

```javascript
// Write-time merge: phase update + event in one KV PUT
if (phase.status && phase.status !== prevStatus) {
    if (!current.events) current.events = [];
    let eventType = null;
    if (phase.status === 'in_progress') eventType = 'phase.started';
    else if (phase.status === 'success') eventType = 'phase.success';
    else if (phase.status === 'failure') eventType = 'phase.failure';
    if (eventType) {
      current.events.push({ type: eventType, phase: phase.name, run_id: current.run_id, ts: Date.now() });
      if (current.events.length > 200) current.events = current.events.slice(-200);
    }
}
```

Zero extra KV writes for events. The `/events` endpoint reads from
`current.events` with filter matching. Capped at 200 entries.
```

- [ ] **Step 2: Fix the phase merge description (backends.md lines 109-124)**

The "Parallel-safe phase files" section describes client-side read-time merge. The actual implementation is server-side write-time merge. Replace the code block and surrounding text:

Old description: "The Worker merges them on GET" with read-time merge code.

New description: Phase updates merge directly into `current` on PUT. Each `phase-*` PUT reads `current`, finds the matching phase, applies the update, and writes back — a single KV operation per phase transition.

```javascript
// Write-time merge: phase updates merge into current immediately.
if (key.startsWith('phase-') && body) {
    const phase = JSON.parse(body);
    if (phase.name) {
        const raw = await env.KV.get('current');
        if (raw) {
            const current = JSON.parse(raw);
            const match = current.phases.find(
              pp => pp.name.toLowerCase() === phase.name.toLowerCase()
            );
            if (match) {
                Object.assign(match, { ...phase, name: match.name });
                await env.KV.put('current', JSON.stringify(current));
            }
        }
    }
}
```

Explain that this eliminated the separate phase KV keys entirely — no phase files to merge on read, no phase files to expire.

- [ ] **Step 3: Fix the daily budget table (backends.md lines 194-201)**

Replace the current budget table (which shows ~1000 writes for 10 builds/day) with the corrected budget:

```markdown
#### Daily Budget

| Operation | Per build | Builds/day | Daily total |
|-----------|-----------|------------|-------------|
| Init PUT (current + history) | 2 | 10 | 20 writes |
| Phase updates (merged into current) | ~72 | 10 | 720 writes |
| Finalize (build completion event) | 2 | 10 | 20 writes |
| **Total writes** | **~76** | | **~760 (76% of limit)** |
| Cache-hit GETs | — | — | ~0 KV reads |
| Cache-miss GETs | ~76 | 10 | ~760 reads |
| **Total reads** | | | **~760 (0.76% of limit)** |
| **Deletes** | | | **0** |
```

Note: The event emissions row is removed because events are now part of the phase merge writes (zero extra writes).

- [ ] **Step 4: Remove `publish.format` references in backends.md**

Remove `format: maven` from the two config examples in the Publish section (around lines 257 and 290). Publishing is now delegated to the provider — no `format` key exists.

Also update the Publish section description to reflect that the orchestrator sources the provider and calls `provider_publish_artifacts` and `provider_publish_metadata` — no format-specific logic in publish-packages.sh.

- [ ] **Step 5: Commit**

```bash
git add docs/backends.md
git commit -m "docs: fix backends.md — events, phase merge, budget, publish.format

Refs #65"
```

### Task 2: Fix providers.md and self-healing.md

**Files:**
- Modify: `docs/providers.md`
- Modify: `docs/self-healing.md`

**Interfaces:**
- Produces: corrected provider function list and self-healing documentation

- [ ] **Step 1: Update provider function count and table in providers.md**

The current table in providers.md lists 13 functions. The actual INTERFACE.md has 18 required + 2 optional = 20.

Replace the "Provider Interface" table with the full list from INTERFACE.md. The missing functions are:
- `provider_check_base_installed` — check if base module artifacts are installed
- `provider_check_test_ready` — check if compiled artifacts exist for test phase
- `provider_clear_resolution_cache` — clear cached resolution failures
- `provider_publish_artifacts` — list publishable files with format-appropriate keys
- `provider_publish_metadata` — generate and list format-specific metadata files
- `provider_heal` (optional) — provider-specific self-healing
- `provider_parse_stats` (optional) — parse build log for provider-specific stats

Update the "Writing a New Provider" section (line 179) to say "implement all 18 required functions" (not "13"). Add a note about the 2 optional functions.

- [ ] **Step 2: Add a "Publish Functions" section to providers.md**

After the existing "Provider Lifecycle" section, add a section explaining the publish functions:

```markdown
## Publish Functions

Providers enumerate their own publishable artifacts. The orchestration
layer (`publish-packages.sh`) sources the provider and calls:

1. `provider_publish_artifacts` — lists files to upload with format-
   appropriate keys (e.g., Maven paths like `io/myorg/engine/1.0/engine-1.0.jar`)
2. `provider_publish_metadata` — generates format-specific index files
   (e.g., `maven-metadata.xml` with SNAPSHOT version entries)

Each function outputs `key|path` lines. The orchestrator pipes each line
to `publish_upload` from the publish backend. No `PUBLISH_FORMAT` config
key — the provider already knows its format.
```

- [ ] **Step 3: Fix self-healing.md — remove "planned" language, document provider_heal()**

Replace the last paragraph of self-healing.md (lines 229-233):

Old: "Provider-specific healing rules are currently inlined in `run-with-progress.sh`... A `provider_healing_rules` hook is planned for a future release..."

New:
```markdown
## Provider-Specific Healing

Providers contribute healing rules via the `provider_heal()` function.
The orchestration layer calls it after universal healing classification:

```bash
if type -t provider_heal >/dev/null 2>&1; then
    EXTRA=$(provider_heal "$HEAL_CLASSES" "$LOGFILE" "$CACHE_PATH" "$ARTIFACT_GROUP")
fi
```

`provider_heal` receives the universal heal classes and the build log,
and returns extra classes on stdout. Diagnostic messages go to stderr.

The Maven provider uses this to handle Jandex index corruption and
`.lastUpdated` marker cleanup. See `scripts/providers/maven/provider.sh`.
```

Also update the existing "Provider-Specific Healing" subsection (lines 158-167) to reference `provider_heal()` instead of describing it as inline in `run-with-progress.sh`.

- [ ] **Step 4: Commit**

```bash
git add docs/providers.md docs/self-healing.md
git commit -m "docs: fix providers.md function count and self-healing.md provider_heal

Refs #65"
```

### Task 3: Fix getting-started.md, configuration.md, architecture.md

**Files:**
- Modify: `docs/getting-started.md`
- Modify: `docs/configuration.md`
- Modify: `docs/architecture.md`

**Interfaces:**
- Produces: corrected getting-started, configuration, and architecture docs

- [ ] **Step 1: Remove publish.format from getting-started.md**

Remove `format: maven` from the publish config example (around line 253). The example should show:

```yaml
publish:
  target: github-pages
  repo: myorg/packages
```

- [ ] **Step 2: Verify configuration.md has no publish.format**

Check that the configuration reference does not list `format` under the `publish` section. The current version already omits it from the section reference table — verify the complete example at the top also omits it. If it appears, remove it.

- [ ] **Step 3: Fix architecture.md — @v1 → @main, add KV details**

Fix the consumer example (line 120) from `@v1` to `@main`:

```yaml
uses: mdproctor/overunity/.github/workflows/reactor.yml@main
```

Add a subsection under the Cloudflare dashboard description explaining:
- KV split: `current` and `history` as separate KV keys (not one `progress` key)
- Write-time phase merge (phase updates merge into `current` on PUT)
- Embedded events (in `current.events[]`, not separate KV key)
- Run-ID ownership enforcement

- [ ] **Step 4: Commit**

```bash
git add docs/getting-started.md docs/configuration.md docs/architecture.md
git commit -m "docs: fix getting-started, configuration, architecture

Refs #65"
```

### Task 4: Create events.md

**Files:**
- Create: `docs/events.md`

**Interfaces:**
- Produces: new events documentation covering the full event system

- [ ] **Step 1: Write events.md**

Create a comprehensive events reference covering:

1. **Overview** — the event system notifies external consumers of build state changes
2. **Event types table** — all 7 event types (build.started/success/failure/cancelled, phase.started/success/failure) with their data fields
3. **How events are stored** — embedded in `current.events[]`, appended during write-time phase merge, capped at 200 entries
4. **Event filter patterns** — glob-style with optional phase targeting, comma-separated OR
5. **The `/events` endpoint** — reads from `current.events`, filters by `since` timestamp and filter pattern
6. **Backend comparison** — cloudflare-kv (server-side emit, query via `/events`), webhook (POST to URLs), github-artifacts (JSON file)
7. **watch-events.sh** — the CLI watcher that polls until a matching event fires, with the subscription granularity guide table
8. **LLM integration** — running watch-events.sh in background from Claude Code

Source content from the existing events sections in backends.md, but expand and correct it. Cross-reference backends.md for backend-specific setup details.

- [ ] **Step 2: Add events.md to the doc navigation**

No separate nav file exists — just ensure the new file follows the naming convention and will be picked up by the build script (batch 2).

- [ ] **Step 3: Commit**

```bash
git add docs/events.md
git commit -m "docs: add events.md — dedicated event system reference

Refs #65"
```

---

## Batch 2: Public-facing content and build automation

After this batch, the README is an elevator pitch with links, the landing page reflects current capabilities, and the build script auto-generates website docs.

### Task 5: Rewrite README.md

**Files:**
- Modify: `README.md`

**Interfaces:**
- Consumes: corrected docs/ from batch 1
- Produces: concise README linking to docs/

- [ ] **Step 1: Rewrite README.md**

Strip the README to:

1. **Tagline + one-paragraph pitch** — what it is, who it's for, key differentiators
2. **Feature bullets** — 8-10 one-line bullets (not a table)
3. **Quick Start** — the 5-line workflow YAML example, 5-line overunity.yaml example. Use `@main` not `@v1`.
4. **Links section** — link to each doc in docs/ plus the website
5. **Status** — Beta note with provenance (casehub-all)
6. **License** — Apache 2.0

Remove: the Architecture section (link to docs/architecture.md instead), the Configuration section (link to docs/configuration.md), the Backend strategies table, the full "What you get" table, the roadmap checklist, the full Documentation list with descriptions.

Remove all `publish.format: maven` references.

Target length: ~60-80 lines (current is ~167).

- [ ] **Step 2: Commit**

```bash
git add README.md
git commit -m "docs: rewrite README — elevator pitch + quickstart + links

Refs #65"
```

### Task 6: Redesign website/index.html

**Files:**
- Modify: `website/index.html`

**Interfaces:**
- Consumes: corrected feature descriptions from batch 1
- Produces: accurate landing page

- [ ] **Step 1: Fix hero code example**

Change `@v1` to `@main` in the hero code block (line 50).

- [ ] **Step 2: Fix feature descriptions**

Update the "6 Build Providers" feature card (line 129):
- Change "12 shell functions" to "18 shell functions" (required count)
- Or "20 functions (18 required + 2 optional)" for precision

- [ ] **Step 3: Update config example in "How it works"**

Verify the overunity.yaml example in the CONFIGURE step does not include `publish.format`. Currently it doesn't — confirm.

- [ ] **Step 4: Review all feature descriptions for accuracy**

Walk through each feature card and verify descriptions match the corrected docs. Specific checks:
- Self-healing description — should mention `provider_heal()`, not "planned"
- Event system description — should not reference `event-log` KV key
- Dashboard description — should mention write-time merge

- [ ] **Step 5: Commit**

```bash
git add website/index.html
git commit -m "docs: fix landing page — accurate function count, @main ref

Refs #65"
```

### Task 7: Create build-docs.py and update deploy-pages.yml

**Files:**
- Create: `scripts/build-docs.py`
- Modify: `.github/workflows/deploy-pages.yml`

**Interfaces:**
- Consumes: docs/*.md files, website/style.css
- Produces: website/docs/index.html (auto-generated), updated deploy workflow

- [ ] **Step 1: Write scripts/build-docs.py**

A Python 3 script (no external dependencies) that:

1. Reads all `docs/*.md` files (excluding `specs/`, `blog/`)
2. Converts each to HTML using a simple markdown-to-HTML converter
   - Headings: `#` → `<h1 id="slug">`, `##` → `<h2 id="slug">`, etc.
   - Code blocks: ``` → `<pre><code>...</code></pre>`
   - Tables: `|...|` → `<table>...</table>`
   - Lists: `- ` → `<ul><li>`, `1. ` → `<ol><li>`
   - Inline: `\`code\`` → `<code>`, `**bold**` → `<strong>`, `*italic*` → `<em>`
   - Links: `[text](url)` → `<a href="url">text</a>`
   - Cross-doc links: `[text](other.md)` → `<a href="#other-slug">text</a>` (anchors within the single page)
3. Builds a sidebar nav from the doc files and their headings
4. Wraps everything in the existing HTML structure (matching website/docs/index.html layout: nav bar, sidebar, content area)
5. References `../style.css`
6. Writes to `website/docs/index.html`

The script should produce output structurally identical to the current hand-written `website/docs/index.html` but generated from the markdown sources. The existing `style.css` classes (`docs-layout`, `docs-sidebar`, `docs-content`, etc.) are reused.

Usage:
```bash
python3 scripts/build-docs.py
# Writes website/docs/index.html
```

The markdown parser does not need to handle every edge case — just the patterns used in overunity's docs. Use Python's standard library only (no `pip install`).

- [ ] **Step 2: Run build-docs.py and verify output**

```bash
python3 scripts/build-docs.py
# Open website/docs/index.html in browser or diff against current
```

Verify:
- All 8 doc files (including new events.md) appear in the sidebar
- Code blocks render correctly
- Tables render correctly
- Cross-doc links work as anchors
- The page looks correct with style.css

- [ ] **Step 3: Update deploy-pages.yml**

Add a build step before the upload step:

```yaml
steps:
  - uses: actions/checkout@v4
  - uses: actions/configure-pages@v4
  - name: Build docs
    run: python3 scripts/build-docs.py
  - uses: actions/upload-pages-artifact@v4
    with:
      path: website
  - id: deployment
    uses: actions/deploy-pages@v4
```

Also add `docs/**` to the paths trigger so doc changes trigger a rebuild:

```yaml
on:
  workflow_dispatch:
  push:
    branches: [main]
    paths:
      - 'website/**'
      - 'docs/**'
      - 'scripts/build-docs.py'
      - '.github/workflows/deploy-pages.yml'
```

- [ ] **Step 4: Commit**

```bash
git add scripts/build-docs.py .github/workflows/deploy-pages.yml website/docs/index.html
git commit -m "feat: add build-docs.py, auto-generate website docs from markdown

Refs #65"
```

---

## References

- [#65](https://github.com/mdproctor/overunity/issues/65) — focal issue
- `scripts/providers/INTERFACE.md` — authoritative provider function list (18 required + 2 optional)
- `scripts/backends/dashboard/cloudflare/worker/src/index.js` — actual Worker implementation (write-time merge, embedded events)
- `scripts/publish-packages.sh` — publish orchestrator (delegates to provider, no PUBLISH_FORMAT)
- `docs/specs/issue-061-maven-metadata-snapshot/2026-11-30-maven-metadata-snapshot-versions-design.md` — documents PUBLISH_FORMAT removal
