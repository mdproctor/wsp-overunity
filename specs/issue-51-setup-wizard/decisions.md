## D1: Framework

**Choice:** Casehub pages (Lit web components)
**Alternatives:**
- Vanilla JS — consistent with existing dashboard/website, but wizard state management and DnD too complex without a framework
- Preact + HTM — lightweight but doesn't leverage the existing pages ecosystem already used by the dashboard
- Solid — needs a build step, doesn't integrate with existing pages components
**Rationale:** The dashboard already uses pages-viz (dashboard-bundle.js). Pages provides step wizard, gravity-based DnD grid, diagram palette, property palette, and UI tokens — all the building blocks needed.
**Trade-offs:** Pulls in pages dependencies (Lit, pages-primitives). Requires webpack build step (not inline-able like the static website).
**Sources:** casehub pages repo, existing dashboard-bundle.js / overunity-pipeline.js
**Exploration:** quick
**Status:** captured

## D2: Pipeline builder mechanism

**Choice:** Gravity-based grid DnD from pages-component/renderer
**Alternatives:**
- React Flow canvas — overkill; pipeline topology is leveled rows, not a free-form graph
- Custom Lit-only drop zones — reinvents what the grid already does
**Rationale:** The gravity grid maps directly: levels=rows, repos=cells, stacks=columns. Supports cross-grid drag (palette→pipeline), individual cell move, dividers for levels. Already battle-tested in casehub.
**Trade-offs:** Doesn't support group reorder (moving a whole level up/down) — deferred to later. Needs spacer enhancement (currently only dividers/new lines).
**Sources:** pages-component/src/renderer/grid-compaction.ts, grid-edit-controller.ts, grid-drag.ts
**Exploration:** quick
**Status:** captured

## D3: App location

**Choice:** `wizard/` top-level directory
**Alternatives:**
- `website/wizard/` — mixes built app with static site
- `tools/wizard/` — less discoverable
**Rationale:** Separate app with its own build (webpack), not a page within the static site. Deployed to GitHub Pages at /wizard/ path.
**Trade-offs:** None significant.
**Sources:** overunity repo structure
**Exploration:** quick
**Status:** captured

## D4: Auto-layout strategy

**Choice:** Full auto-suggest via dependency analysis (bin-packing)
**Alternatives:**
- Manual only — users drag repos into levels themselves
- Basic validation — manual with cycle detection warnings
**Rationale:** POM files contain the dependency graph. Topological sort → bin-pack into levels is the natural flow. The drag-and-drop is for adjustments, not initial creation.
**Trade-offs:** Provider-specific dependency extraction needed (POM, package.json, Cargo.toml). More complex first implementation.
**Sources:** overunity pipeline-format.md, compute-matrices.py
**Exploration:** quick
**Status:** captured

## D5: App type

**Choice:** Management console with first-run wizard flow
**Alternatives:**
- Pure setup wizard (one-shot) — doesn't support editing existing installs
- Pure editor (no guided flow) — poor onboarding experience
**Rationale:** Users need to both create new configurations and edit existing ones. First-run detects no config and enters wizard mode; returning users land on the pipeline topology view.
**Trade-offs:** More complex than a one-shot wizard. Need state management for detecting existing vs new installs.
**Sources:** Issue #45, #51
**Exploration:** quick
**Status:** captured

## D6: Primary view

**Choice:** Pipeline topology as centerpiece with sidebar navigation
**Alternatives:**
- Dashboard overview — read-heavy, less interactive
- Tabbed editor — power-user oriented, loses visual focus on topology
**Rationale:** The topology is what users interact with most. Sidebar nav to other config sections (backends, build, etc). Config panels as drawers/overlays alongside topology.
**Trade-offs:** None — other sections accessible via sidebar.
**Sources:** Issue #45
**Exploration:** quick
**Status:** captured

## D7: Splice representation

**Choice:** Ghost clones — visually linked cells at multiple levels
**Alternatives:**
- Multi-level badge — compact but topology unclear at a glance
- Explicit duplicate — simple but loses the "same repo" semantic
**Rationale:** Ghost clones make it visually clear that one repo participates at multiple pipeline stages. Each clone is independently configurable (extra-args, build-file) via property palette. Linked by color and optional connector.
**Trade-offs:** More complex grid data model (linked cells). UI needs to show the relationship clearly.
**Sources:** casehub-all pipeline.yaml (qhorus at L1 and L2)
**Exploration:** quick
**Status:** captured

## D8: Slice representation

**Choice:** Slice indicator on compile cell + auto-generated test cells at next level
**Alternatives:**
- Manual cell duplication — user creates N cells manually
- Slice config only in property palette — no visual feedback in grid
**Rationale:** Slicing is a property of a repo's test phase. The compile cell shows a "3 slices" badge, and the builder auto-generates the test slice entries at the next level. Matches how compute-matrices.py produces matrix entries.
**Trade-offs:** Auto-generation needs to stay in sync when slice count changes. Need to handle manual vs auto-distributed slices.
**Sources:** casehub-all pipeline.yaml (engine test_slices: 3), generate-slices.py
**Exploration:** quick
**Status:** captured

## D9: Console scope — three-layer model

**Choice:** Management console with three layers: Topologies (1..N CI pipelines), Infrastructure (deployed backends), Dashboards (custom views from data sources)
**Alternatives:**
- Single-topology wizard — doesn't support multi-project management
- CI-only console — misses infrastructure deployment and dashboard management
**Rationale:** Users need to manage multiple projects' CI pipelines, deploy and configure shared backend infrastructure (Workers, Turso, R2), and create custom dashboard deployments that aggregate data across projects. The console owns the full lifecycle.
**Trade-offs:** Larger surface area. #45 delivers the shell and topology layer; infrastructure (#47) and dashboard management (new issue?) come later.
**Depends on:** D5 (management console), D6 (topology as primary view)
**Sources:** Existing federated dashboard feature (#101), multi-topology dashboard (#95), casehub-all production deployment
**Exploration:** quick
**Status:** captured

## D10: Extension awareness — build-time manifest

**Choice:** Generate `extensions-manifest.json` at webpack build time by scanning `scripts/providers/` and `scripts/backends/`
**Alternatives:**
- Hardcoded lists — breaks when new providers/backends are added
- Runtime filesystem scan only — doesn't work in browser mode
**Rationale:** Overunity's extension architecture is pluggable: providers and backends are drop-in folders with INTERFACE.md contracts. The wizard must discover and present available extensions dynamically. A build-time manifest works in all runtime modes (browser, Electron, download).
**Trade-offs:** Manifest is stale until rebuild. Electron mode can supplement with live scan.
**Depends on:** D1 (framework), D9 (console scope)
**Sources:** scripts/providers/INTERFACE.md, scripts/backends/dashboard/INTERFACE.md
**Exploration:** quick
**Status:** captured
