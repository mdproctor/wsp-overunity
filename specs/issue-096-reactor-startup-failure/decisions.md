## D1: Root cause — undocumented expression limit

**Choice:** The startup_failure is caused by exceeding an undocumented ~500 expression limit for GitHub Actions reusable workflows.
**Alternatives:**
- Specific expression syntax error — actionlint found no expression errors
- File size limit — 87KB, well under 512KB
- Job count limit — 13 jobs, under 20
**Rationale:** Expression count went from 495 (working) to 524 (broken) on the first commit after the last successful call. All subsequent versions also fail. YAML is valid. No specific expression is malformed. The only variable that changed between working and broken is the expression count crossing ~500.
**Trade-offs:** We can't be 100% certain this is the limit without testing on GitHub, since the limit is undocumented.
**Sources:** reactor.yml expression count analysis, GitHub Actions docs (no documented expression limit for reusable workflows)
**Exploration:** deep-analysis
**Status:** captured

## D2: Fix approach — extract level execution into inner reusable workflow

**Choice:** Extract the 7 identical level jobs into a single reusable workflow (`build-level.yml`). Reactor.yml becomes the orchestrator, calling build-level.yml 7 times with level-specific parameters.
**Alternatives:**
- Consolidate expressions into resolve steps — reduces count but doesn't fix the 7× multiplier; next feature could cross the limit again
- Minimal reduction — remove expressions to get under 500; fragile, temporary
- Generate reactor.yml from topology — dynamic, but requires a CLI tool and changes the product model
**Rationale:** Eliminates the 7× multiplier at its root. Each file gets its own expression budget. New features go in build-level.yml once. The interface between orchestration and execution becomes explicit.
**Trade-offs:** 10-input limit on workflow_call requires packing config values into JSON. All config must be explicitly passed through the `with:` block. Adds one more file to the product.
**Depends on:** D1 (root cause confirms expression count is the issue)
**Sources:** GitHub Actions docs (nested reusable workflow depth limit: 10, input limit: 10), reactor.yml expression analysis
**Exploration:** deep-analysis
**Status:** captured

## D3: Config value packing — JSON blob for the 16 read-config outputs

**Choice:** Pack all read-config outputs into a single JSON input (`config_json`). The inner workflow unpacks them in a resolve step.
**Alternatives:**
- Pass each config value as a separate input — exceeds the 10-input limit
- Use environment variables — env vars from caller don't propagate to reusable workflows
- Split into 2-3 JSON blobs — more inputs but cleaner separation; not needed since we fit in 10
**Rationale:** `toJSON(needs.read-config.outputs)` serializes all outputs in one expression. The inner workflow's resolve step parses them. Fits within the 10-input limit.
**Trade-offs:** The inner workflow needs a parse step to unpack config. If read-config adds a new output, the inner workflow must also know about it.
**Depends on:** D2 (inner workflow approach requires passing config)
**Sources:** GitHub Actions docs (10-input limit per workflow_call)
**Exploration:** quick
**Status:** captured
