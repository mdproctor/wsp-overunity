## D1: TCK architecture — Python test files with subprocess.run, one per backend type

**Choice:** One Python test file per backend type in `tests/tck/`. Each test calls backend functions directly via `subprocess.run(['bash', '-c', f'source {backend} && func args'])`. No separate bash runner scripts.
**Alternatives:**
- Bash runner + JSON protocol per type — over-engineered; subprocess.run already provides exit code, stdout, stderr natively. Introduces stdout collision between protocol and function output (caught by decision review R1-02, R1-03)
- Single generic test file — unwieldy as a schema registry across 6 types
- Extend test-ci-scripts.py — wrong conceptual home; that file tests CI script behavior, not interface conformance. TCK is a contract validation suite.
**Rationale:** subprocess.run IS the hybrid blend — Python orchestrates, bash sources-and-calls. Each type file is self-contained. Can run one type at a time.
**Trade-offs:** One subprocess spawn per function call (acceptable — backends have 2-6 functions each)
**Sources:** tests/test-ci-scripts.py lines 2849-2940 (existing subprocess.run pattern), scripts/backends/*/INTERFACE.md
**Exploration:** quick → revised after decision review (R1-02, R1-03, R1-09)
**Status:** captured

## D2: Conformance levels

**Choice:** Three explicit levels, all tested where possible:
- **Level 1 (existence):** Backend sources without error. All required functions are callable (invoke with `type` to check they're declared as functions).
- **Level 2 (shape):** Query functions return valid JSON matching expected structure — correct top-level type (array vs object), required keys present, value types correct. Runs against all backends including `none`.
- **Level 3 (semantics):** Flush/write known data, then verify queries return it. Only possible for backends with state and reachable infrastructure.
**Alternatives:**
- Single flat level — doesn't distinguish what's testable offline from what needs infra
- Five levels (add "arg acceptance" and "error handling") — over-granular for the current interface set
**Rationale:** Three levels map to the natural testing boundary: can it load, does it return the right shape, does it round-trip data. Level 1-2 always run. Level 3 is gated on infrastructure.
**Trade-offs:** Level taxonomy is baked into test structure — adding a level means changing multiple files
**Sources:** scripts/backends/storage/none/backend.sh, scripts/backends/storage/turso/backend.sh, decision review R1-07
**Exploration:** quick → revised after decision review (R1-07)
**Status:** captured

## D3: Infrastructure-dependent backend handling

**Choice:** Skip with reason — probe reachability first (check env vars like OVERUNITY_STORAGE_URL, or call backend's check function if it has one). Level 1-2 always run. Level 3 skips with a message like `SKIP: turso level 3 — OVERUNITY_STORAGE_URL not set`.
**Alternatives:**
- Mock HTTP layer — testing the mock not the backend, mock maintenance burden
- Local infrastructure — Docker/wrangler dev overkill for conformance suite
**Rationale:** Primary TCK value is signature drift and return shape validation, which work against all backends. Semantic tests run when infra happens to be available (e.g., CI with secrets configured).
**Trade-offs:** Level 3 coverage is opportunistic, not guaranteed in every run
**Sources:** scripts/backends/storage/turso/backend.sh (curl patterns), scripts/backends/cache/INTERFACE.md (cache_check pattern)
**Exploration:** quick
**Status:** captured

## D4: Invocation UX

**Choice:** Python entry point with backend arg — `python3 tests/tck/test_storage.py [backend]`. No arg runs all implementations for that type. `python3 -m pytest tests/tck/` runs the full suite.
**Alternatives:**
- Wrapper script — extra indirection for no benefit
- Top-level runner with flags — more flags to remember
**Rationale:** Each test file independently runnable. Per-type isolation means you can validate just storage or just events without loading other schemas.
**Trade-offs:** Different invocation pattern from monolithic test-ci-scripts.py (but conceptually different scope — conformance vs CI script testing)
**Sources:** tests/test-ci-scripts.py, tests/test-auto-retry.py
**Exploration:** quick → clarified after decision review (R1-08)
**Status:** captured

## D5: Schema definition location

**Choice:** Inline in Python test files — expected schemas as Python dicts/type checks next to assertions. Drift mitigated by CI: TCK runs against `none` backends in CI, so schema changes surface immediately.
**Alternatives:**
- JSON Schema files — extra dependency, would need maintaining alongside INTERFACE.md
- Parse INTERFACE.md JSON examples — examples show one valid instance, not shape constraints (optionality, type unions). Fragile for anything beyond trivial shapes.
**Rationale:** TCK test file is the executable specification. Schema errors caught when `none` backend tests fail in CI. Keeps validation logic co-located with test assertions.
**Trade-offs:** Schema updates require editing Python when INTERFACE.md evolves. Acceptable because interface changes are infrequent and the CI gate catches drift.
**Sources:** scripts/backends/*/INTERFACE.md (JSON examples), decision review R1-04
**Exploration:** quick → rationale strengthened after decision review (R1-04)
**Status:** captured

## D6: Scope — all 6 backend types

**Choice:** TCK covers all 6 backend types: storage, dashboard, events, publish, cache, counter. Implementation order: storage first (template), then remaining types.
**Alternatives:**
- Original 4 only (storage, dashboard, events, publish) — leaves cache and counter unvalidated despite having full INTERFACE.md contracts
**Rationale:** Cache and counter have interface contracts, `none` implementations, and real implementations (r2-mirror, upstash). No reason to exclude them.
**Trade-offs:** More test files to maintain (6 vs 4), but each is small and focused
**Sources:** scripts/backends/cache/INTERFACE.md, scripts/backends/counter/INTERFACE.md, decision review R1-05
**Exploration:** quick
**Status:** captured
