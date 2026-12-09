# Decisions — #47 Backend Configuration & Deployment

## D1: Config and deploy scope

**Choice:** Both config forms and deployment workflows
**Alternatives:**
- Config forms only — simpler scope, deploy comes later
- Config + deploy stubs — forms work, deploy shows commands but doesn't automate
**Rationale:** The wizard should drive the full end-to-end: fill form, deploy infrastructure, verify. Half-automated setup creates friction.
**Trade-offs:** Larger scope; deploy providers need per-backend TypeScript
**Sources:** Issue #47 requirements (Cloudflare path, Electron path, browser path)
**Exploration:** quick
**Status:** captured

## D2: Deploy provider model

**Choice:** Code with metadata — each backend ships a `deploy.ts` implementing a typed `DeployProvider` interface
**Alternatives:**
- Declarative step manifest — steps as JSON data, wizard interprets. Simpler for simple backends, constraining for complex ones (API calls, conditional logic)
- Hybrid schema + escape hatch — JSON for common cases, TypeScript for complex. Two paradigms to understand
**Rationale:** Deployment actions vary wildly between backends (create KV namespace vs create database vs nothing). Code is the natural fit for imperative multi-step workflows. The typed interface keeps it structured.
**Trade-offs:** Each backend with infrastructure needs TypeScript, not just JSON
**Sources:** Dashboard INTERFACE.md (6 functions + Worker), storage INTERFACE.md (Turso Worker), publish INTERFACE.md (R2 Worker)
**Exploration:** quick
**Status:** captured

## D3: Provider scope

**Choice:** Both backends and providers get schema-driven config forms
**Alternatives:**
- Backends only — providers stay as hard-coded `build-config-editor.ts`
- Backends now, providers in follow-up issue — same architecture, bounded scope
**Rationale:** Full extensibility across all extension points. The existing `build-config-editor.ts` hard-codes 6 of 17 build fields and doesn't adapt to provider selection. Schema-driven providers mean maven shows mirror/proxy fields, npm doesn't.
**Trade-offs:** More schemas to write (6 providers + 6 backend categories); replaces existing working component
**Sources:** `build-config-editor.ts` (6 fields), `docs/configuration.md` (17 build fields), `scripts/providers/INTERFACE.md`
**Exploration:** quick
**Status:** captured

## D4: Extension file architecture

**Choice:** Schema files alongside shell scripts — `config-schema.json` and optionally `deploy.ts` in each extension folder
**Alternatives:**
- TypeScript extension modules — single `extension.ts` per extension exporting schema + deploy. Stronger typing but forces TypeScript into shell-only extensions
**Rationale:** JSON schemas are data, not code. They're declarative, easy to validate, and don't force TypeScript into shell-oriented folders. Aligns with existing drop-in folder convention (backend.sh + INTERFACE.md). Deploy providers are TypeScript because they execute logic.
**Trade-offs:** Mixed paradigms (JSON + TypeScript) in one folder
**Sources:** Existing extension folder structure, INTERFACE.md convention
**Exploration:** quick
**Status:** captured

## D5: Schema composition strategy

**Choice:** Build-time `oneOf` composition — webpack plugin reads per-implementation `config-schema.json` files and composes category-level schemas with `const` discriminators
**Alternatives:**
- Runtime switching — wizard swaps schemas when dropdown changes. Simpler schemas but switching logic in wizard code
- Inline page YAML — forms declared as `.page.yaml`. Full pages ecosystem but schemas in YAML not JSON
**Rationale:** Pages `schema-form` already handles `oneOf` with `const` discriminators natively — select "cloudflare" and the right fields appear. Build-time composition means the wizard gets one schema per category, no switching logic. Third-party extensions auto-appear after rebuild.
**Trade-offs:** Build step is more complex; schemas must be valid JSON Schema with `oneOf` compatibility
**Sources:** Pages examples — `Schema Form.page.yaml` (oneOf with const), `Contact Manager.page.yaml` (nested schema), `pages-property-palette` resolver.ts
**Exploration:** quick
**Status:** captured

## D6: Deploy UX

**Choice:** Step-by-step progress — each `DeployProvider` step renders as a progress item with status (pending/running/done/error)
**Alternatives:**
- Single deploy action — one button, progress bar. Less visibility into failures
- Declarative step list — user clicks each step manually. Full control but less automated
**Rationale:** Multi-step deployment needs visibility. Users need to see which step failed and retry/skip. Browser mode shows shell commands with copy buttons for steps requiring shell access.
**Trade-offs:** More complex UI than a single button; step status management
**Sources:** Issue #47 (Cloudflare path: check auth, create KV, deploy Worker, verify)
**Exploration:** quick
**Status:** captured
