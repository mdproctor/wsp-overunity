## D1: Cache policy is the shared abstraction

**Choice:** Define cache policy once in overunity; each layer implements it
**Alternatives:**
- Separate cache scripts per layer — duplicates rules, drifts over time
- No formal policy — implicit rules scattered across implementations
**Rationale:** Five rules apply identically across L1 (CI), L2 (proxy), L3 (local). The abstraction is the policy, not the storage.
**Trade-offs:** Policy doc needs maintaining as rules evolve
**Sources:** Issue #76 body, user feedback on subsumption
**Exploration:** quick
**Status:** captured

## D2: No separate reusable workflow for L1

**Choice:** reactor.yml handles single-repo builds directly — no maven-build.yml
**Alternatives:**
- New reusable workflow (maven-build.yml) — duplicates reactor.yml's cache logic
- Composite action — can't cross repos (GitHub limitation)
**Rationale:** Pre-release, avoid duplication. A single-repo build is a degenerate case of reactor.yml's multi-repo topology. One build infrastructure for everything.
**Trade-offs:** reactor.yml must handle the single-repo case cleanly
**Sources:** Existing reactor.yml warm-cache job, CLAUDE.md architecture notes
**Exploration:** quick
**Status:** captured

## D3: L2 (org Maven proxy) lives in overunity repo

**Choice:** Alongside existing Workers at scripts/backends/
**Alternatives:**
- Separate repo — own lifecycle but fragments the project
**Rationale:** Consistent with dashboard and R2 publish Workers. One repo to deploy.
**Trade-offs:** Overunity repo gets another Worker to maintain
**Sources:** Existing backend structure in scripts/backends/
**Exploration:** quick
**Status:** captured

## D4: L3 reuses provider functions for cache management

**Choice:** build-all.sh sources the provider and calls the same cache functions
**Alternatives:**
- Simpler local-only logic — just persist ~/.m2 naturally
**Rationale:** Policy enforcement is identical to CI. Provider-agnostic from day one.
**Trade-offs:** build-all.sh has a dependency on the provider interface
**Sources:** scripts/providers/INTERFACE.md (7 cache-related functions)
**Exploration:** quick
**Status:** captured

## D5: L1 eviction is acknowledged, not controlled

**Choice:** Document that L1 eviction is GitHub-managed (7-day LRU)
**Alternatives:**
- Add pruning to finalize via gh cache delete
**Rationale:** warm-cache job already handles misses correctly. Custom eviction adds complexity for no benefit.
**Trade-offs:** No control over GitHub's eviction policy
**Sources:** GitHub Actions cache documentation, existing finalize job
**Exploration:** quick
**Status:** captured

## D6: L2 auth via bearer token

**Choice:** Worker checks Authorization header; token stored as GitHub org secret
**Alternatives:**
- IP allowlist — breaks for local dev and self-hosted runners
- No auth initially — risk of abuse as open proxy
**Rationale:** Simple, works from any runner, works from local dev (L3). Token injected into settings.xml by reactor.yml.
**Trade-offs:** Token management across repos (org secret simplifies this)
**Sources:** Issue #80 security section
**Exploration:** quick
**Status:** captured

## D7: Topology-aware dispatch replaces crude cascade

**Choice:** Overunity-orchestrated cross-repo triggering via events + coordinator
**Alternatives:**
- Keep crude cascade — explosive fan-out, duplicate builds
- Direct reactor trigger from each repo — same coupling as cascade
**Rationale:** Overunity already knows the topology. Repos emit events, coordinator dispatches. No repo needs to know its downstreams.
**Trade-offs:** New coordinator component, dependency on events backend
**Sources:** casehub individual repo publish.yml analysis (repository_dispatch cascade)
**Exploration:** quick
**Status:** captured

## D8: Coordinator lives in casehub-all

**Choice:** A watch-and-dispatch workflow in casehub-all
**Alternatives:**
- Cloudflare Worker — faster but separate infra
- Overunity repo — harder to generalise without consumer topology
**Rationale:** casehub-all already has the pipeline.yaml topology. Zero new infra — just GitHub Actions.
**Trade-offs:** Ties the coordinator to casehub-all rather than being a generic overunity feature
**Sources:** casehub-all pipeline.yaml topology, watch-events.sh
**Exploration:** quick
**Status:** captured

## D11: Coordinator triggers parallel children, recursive via events

**Choice:** Coordinator dispatches all direct children of a published repo in parallel; each child emits its own event on completion, driving the next generation recursively until leaf repos complete
**Alternatives:**
- Sequential dispatch — simpler but slower, no parallelism benefit
- Full-graph pre-computation — dispatch all transitively affected repos at once with delays, but hard to handle failures
**Rationale:** Matches the natural topology propagation. Each generation is independent. Deduplication at the coordinator prevents duplicate triggers when multiple parents publish in a window.
**Trade-offs:** Multiple coordinator invocations per push (one per generation), but each is lightweight
**Sources:** casehub cascade analysis, pipeline.yaml topology
**Exploration:** quick
**Status:** captured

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

## D10: Dependency graph derived from pipeline.yaml, not execution topology

**Choice:** Flatten casehub-all's pipeline.yaml — strip slices, keep level dependency edges
**Alternatives:**
- Per-repo overunity.yaml declarations — decentralised but drifts
- Auto-discovered from Maven POMs — always accurate but needs parsing infra
**Rationale:** pipeline.yaml already encodes the dependency order. The coordinator only needs "which repos are in which level" to know that level N+1 repos depend on level N repos. Slices are an execution detail, not a dependency detail.
**Trade-offs:** Coordinator depends on casehub-all's pipeline.yaml being up to date
**Sources:** casehub-all pipeline.yaml topology analysis, user clarification on slice/split distinction
**Exploration:** quick
**Status:** captured

## D9: Individual reactor runs per downstream repo

**Choice:** Each affected downstream repo runs its own reactor.yml
**Alternatives:**
- Single casehub-all run for affected subset — more efficient but couples repos
- Tiered (individual for small, monorepo for large) — adaptive but complex
**Rationale:** Matches existing runner-per-repo model. Independent failure handling — if engine fails, scaffold still runs. Topology-aware deduplication prevents the explosive fan-out.
**Trade-offs:** More workflow runs than a single consolidated run, but each is fast (warm cache)
**Sources:** Current cascade pattern analysis
**Exploration:** quick
**Status:** captured
