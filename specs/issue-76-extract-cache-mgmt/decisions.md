## D1: Cache policy is a reference document, not a code abstraction

**Choice:** Define cache rules once in `docs/cache-policy.md`; each layer references the policy but implements it in its own way
**Alternatives:**
- Separate cache scripts per layer — duplicates rules, drifts over time
- No formal policy — implicit rules scattered across implementations
- Shared code abstraction — the layers operate at different granularities (L1: batch directory caching, L2: per-HTTP-request caching, L3: persistent filesystem), so a code-level abstraction would be a leaky fit
**Rationale:** The rules (no SNAPSHOTs, no metadata, verify after resolve, strip own artifacts) apply conceptually across all layers, but each layer enforces them differently. A reference doc keeps the rules aligned without forcing a shared interface on fundamentally different mechanisms.
**Trade-offs:** No compile-time enforcement — drift is caught by review, not by code
**Sources:** Issue #76 body, issue #80 cache rules, review R1-06
**Exploration:** quick
**Status:** revised (was: "shared abstraction")

## D2: No separate reusable workflow for L1

**Choice:** reactor.yml handles single-repo builds directly — no maven-build.yml
**Alternatives:**
- New reusable workflow (maven-build.yml) — duplicates reactor.yml's cache logic
- Thin reactor-single.yml sharing build scripts — avoids 1150-line complexity for single-repo consumers but adds a second workflow to maintain pre-release
- Composite action — can't cross repos (GitHub limitation)
**Rationale:** Pre-release, avoid duplication. A single-repo build is a degenerate case of reactor.yml's multi-repo topology. One build infrastructure for everything. The 1150-line complexity concern is real but can be addressed by documentation, not by splitting the workflow.
**Trade-offs:** reactor.yml must handle the single-repo case cleanly; single-repo consumers see machinery they don't need
**Sources:** Existing reactor.yml warm-cache job, CLAUDE.md architecture notes, review R1-07
**Exploration:** quick
**Status:** captured

## D3: L2 (org Maven proxy) lives in overunity repo as infrastructure

**Choice:** At `infrastructure/maven-proxy/` — shared org-wide infrastructure, not a backend extension point
**Alternatives:**
- `scripts/backends/maven-proxy/` — category error: backends are shell scripts exporting functions sourced by the orchestration layer. The proxy is a standalone HTTP service consumed directly by Maven via settings.xml
- Separate repo — own lifecycle but fragments the project
**Rationale:** The proxy is deployed once per org and shared by all repos (unlike backends which are configured per consumer). It doesn't implement any INTERFACE.md contract. `infrastructure/` correctly signals "shared service" rather than "pluggable extension."
**Trade-offs:** Overunity repo gets another Worker to maintain; `infrastructure/` is a new top-level directory
**Sources:** Existing backend structure analysis, review R1-08
**Exploration:** quick
**Status:** revised (was: scripts/backends/)

## D4: L3 reuses provider functions for build flags, not cache management

**Choice:** build-all.sh sources the provider for build commands and flags. Cache management on local dev is passive — ~/.m2 persists naturally.
**Alternatives:**
- Full provider cache function reuse — but CI cache functions (warm_cache_init, warm_cache_repo) solve a CI-specific problem (ephemeral runners). Local machines don't need cache warming.
- No provider sourcing — but then local builds don't share build flags with CI
**Rationale:** The provider interface has build functions and cache functions. Local dev benefits from build functions (consistent flags, build commands). Cache functions are CI-specific — local builds don't restore/save cache between runs because the filesystem persists.
**Trade-offs:** build-all.sh still depends on the provider interface, but only the build subset
**Sources:** scripts/providers/INTERFACE.md (8 cache-related functions, most CI-specific), review R1-09
**Exploration:** quick
**Status:** revised (was: "reuses cache functions")

## D5: Two L1 caches with different eviction strategies

**Choice:** Distinguish dependency cache and snapshot cache. Each has its own eviction approach.
- **Dependency cache** (key: `deps-os-project-hash`): GitHub-managed 7-day LRU. Tolerable because warm-cache job re-downloads on miss.
- **Snapshot cache** (key: `project-os-sha`): Custom eviction already exists in finalize (`gh cache delete` before `cache/save`). Issue #76's partial-save and regression guard patterns protect this cache.
**Alternatives:**
- Treat both caches the same — loses the distinction between third-party deps (cheap to re-download) and project artifacts (expensive to rebuild)
**Rationale:** The snapshot cache already has active management. Acknowledging this correctly scopes where #76's patterns (partial-save, regression guard) apply. The 10GB per-repo cache limit is the dominant eviction force for large projects.
**Trade-offs:** Two eviction strategies to document and maintain
**Sources:** reactor.yml finalize job lines 1302-1314, review R1-10
**Exploration:** quick
**Status:** revised (was: "acknowledged, not controlled")

## D6: L2 auth via bearer token

**Choice:** Worker checks Authorization header; token stored as GitHub org secret
**Alternatives:**
- IP allowlist — breaks for local dev and self-hosted runners
- No auth with Cloudflare WAF rate limiting — the proxy only serves publicly available Maven Central artifacts, so the risk is abuse not data exposure. Rate limiting mitigates without token management. Worth considering but token is more robust.
**Rationale:** Simple, works from any runner. For L3 (local dev), build-all.sh generates a local settings.xml with the token from an env var or dotfile — no manual ~/.m2/settings.xml editing.
**Trade-offs:** Token management across repos (org secret simplifies CI; local dev needs an env var like `MAVEN_PROXY_TOKEN`)
**Sources:** Issue #80 security section, review R1-11
**Exploration:** quick
**Status:** revised (added L3 token distribution, rate-limit alternative)

## D7: Topology-aware dispatch replaces crude cascade

**Choice:** Overunity-orchestrated cross-repo triggering via coordinator
**Alternatives:**
- Keep crude cascade — explosive fan-out, duplicate builds
- Direct reactor trigger from each repo — same coupling as cascade
**Rationale:** Overunity already knows the topology. Repos emit events, coordinator dispatches. No repo needs to know its downstreams.
**Trade-offs:** New coordinator component; requires cross-repo event visibility (see D8 revised)
**Sources:** casehub individual repo publish.yml analysis (repository_dispatch cascade), review R1-12
**Exploration:** quick
**Status:** captured

## D8: Coordinator is a Cloudflare Worker in overunity

**Choice:** A Cloudflare Worker at `infrastructure/dispatch-coordinator/` with KV for state
**Alternatives:**
- GitHub Actions workflow in casehub-all — dependency inversion (platform capability in a consumer repo), no persistent state for deduplication, polling burns runner minutes, requires broad PAT for cross-repo dispatch
- Cloudflare Worker in a separate repo — fragments the project
**Rationale:** The coordinator needs persistent state (for deduplication), event-driven triggering (no polling), and cross-repo visibility. A Cloudflare Worker provides all three. KV stores dispatch state with TTL for automatic cleanup. Webhook-driven — repos POST on publish, the Worker dispatches. Fits overunity's existing Cloudflare infrastructure pattern. Topology is provided by configuration (the consumer uploads their pipeline.yaml or dependency graph), not hardcoded.
**Trade-offs:** Another Worker to maintain; topology must be uploaded/synced when pipeline.yaml changes
**Sources:** review R1-13, R1-15 (deduplication requires persistent state)
**Exploration:** quick
**Status:** revised (was: casehub-all workflow)

## D9: Individual reactor runs per downstream repo

**Choice:** Each affected downstream repo runs its own reactor.yml
**Alternatives:**
- Single casehub-all run for affected subset — more efficient but couples repos
- Tiered (individual for small, monorepo for large) — adaptive but complex
**Rationale:** Matches existing runner-per-repo model. Independent failure handling — if engine fails, scaffold still runs.
**Trade-offs:** Concurrent job count: 6 repos × 5 jobs = 30 concurrent jobs exceeds GitHub free tier (20). Mitigations: coordinator throttles dispatch rate (stagger by 30s per repo); GitHub concurrency groups prevent duplicate runs per repo; most single-repo reactor runs skip unused levels (fewer than 5 jobs).
**Sources:** Current cascade pattern analysis, review R1-16
**Exploration:** quick
**Status:** revised (added concurrent job constraint)

## D10: Dependency graph from actual Maven dependencies, not level approximation

**Choice:** Parse actual Maven dependency edges from POM files to build the cross-repo dependency graph
**Alternatives:**
- Level-based from pipeline.yaml — over-approximates: "all L1 depends on all L0" triggers everything, same as the crude cascade but in waves. Defeats the purpose of topology-aware dispatch.
- Per-repo overunity.yaml declarations — decentralised but drifts from actual Maven deps
**Rationale:** The whole point of topology-aware dispatch is to eliminate unnecessary builds. Level-based granularity doesn't achieve this. Actual dependency edges are sparser — when `platform` publishes, only repos that actually depend on `platform` rebuild, not every L1 repo. POM parsing is trivial infrastructure compared to the coordinator itself.
**Trade-offs:** Dependency graph must be regenerated when POMs change. Can be automated: a script in overunity parses POMs and outputs the graph; the coordinator consumes it.
**Sources:** pipeline.yaml topology analysis, review R1-14
**Exploration:** quick
**Status:** revised (was: level-based from pipeline.yaml)

## D11: Deduplication via coordinator KV with time-windowed batching

**Choice:** The coordinator Worker batches incoming publish events into time windows (e.g., 30s). Within a window, if multiple parents trigger the same child, the child is dispatched once. KV tracks dispatched repos per window with TTL for automatic cleanup.
**Mechanism:**
1. Repo X publishes → POSTs to coordinator webhook
2. Coordinator writes `{repo: X, timestamp: T}` to KV
3. After the window closes (30s), coordinator reads all events in the window
4. Looks up dependency graph: finds all direct children of all published repos
5. Deduplicates: each child appears at most once
6. Dispatches reactor runs for each unique child
7. When children complete and POST back, the next generation starts (recursive)
**Alternatives:**
- GitHub API check for running workflows — race condition between check and dispatch
- No deduplication, rely on GitHub concurrency groups — groups cancel in-progress runs rather than skipping new triggers, which wastes work
**Rationale:** Time-windowed batching is the simplest correct approach. KV provides the persistent state that GitHub Actions can't. The 30s window adds minimal latency while catching the common case (multiple L1 repos completing within seconds of each other).
**Trade-offs:** 30s latency per generation. Tunable — shorter window means less batching, longer means more latency. For a CI cascade that takes minutes per level, 30s is negligible.
**Sources:** review R1-15
**Exploration:** quick
**Status:** revised (was: unspecified deduplication)

## D12: Cascade is opt-in with path-based intelligence

**Choice:** Default no cascade. Intelligence layer classifies changes and suggests/auto-triggers cascade based on what changed.
**Rules:**
- **Never cascade:** `.md`, `docs/`, `.github/`, test files (`src/test/`) — these can't affect downstream builds
- **Auto-cascade:** `pom.xml` / build config changes — dependency or version changes directly affect downstream compilation
- **Suggest cascade:** `src/main/java` changes — subjective depending on the change type. Public API changes (interface signatures, public method contracts) likely need cascade; internal implementation changes likely don't. Reactor could report "Java source changed — add `[cascade]` if this affects downstream consumers"
- **Override:** `[cascade]` in commit message forces cascade. `[no-cascade]` suppresses even when auto-cascade would trigger.
**Alternatives:**
- Always cascade (current behavior) — wasteful, most pushes don't affect downstreams
- Always opt-in with no intelligence — safe but relies entirely on developer memory
**Rationale:** Most changes to a repo don't affect its published API. Defaulting off with smart hints gives the developer control without requiring them to think about it on every push.
**Trade-offs:** The "suggest" tier for Java changes is advisory, not enforced — a missed `[cascade]` means downstreams don't rebuild until the next full casehub-all run catches it. This is acceptable because casehub-all runs regularly.
**Sources:** User insight on cascade selectivity
**Exploration:** quick
**Status:** captured
