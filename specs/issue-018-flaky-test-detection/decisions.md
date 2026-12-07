# Decisions — #18 Flaky test detection

## D1: Rerun location

**Choice:** Inline in run_with_healing() inside run-with-progress.sh
**Alternatives:**
- Separate GitHub Actions job/step — clean environment but adds per-job overhead and complicates artifact passing
- Provider-native rerun only — delegates to Surefire/Jest/etc. but fragments telemetry and loses orchestration-level consistency
**Rationale:** Mirrors the existing infrastructure retry pattern. Same JVM context, same cache, no artifact transfer overhead. The test failure path already has a natural insertion point between detection and exit.
**Trade-offs:** Rerun shares the same process state as the original build — if a test fails due to leaked state, the rerun runs in the same contaminated environment.
**Sources:** scripts/run-with-progress.sh:391-469 (run_with_healing), scripts/providers/INTERFACE.md
**Exploration:** quick
**Status:** captured

## D2: Failed test extraction

**Choice:** Reuse provider_parse_stats() to extract failed test names from the log
**Alternatives:**
- New provider_extract_failed_tests function — simpler contract but duplicates parsing logic
- Parse JUnit XML reports from filesystem — more reliable but requires knowing report locations per provider
**Rationale:** provider_parse_stats already implemented for Maven and npm with structured test_results including test names, classes, and status. Avoids new parser duplication.
**Trade-offs:** parse_stats is heavier than a targeted extractor — it parses all stats, not just failures. Acceptable for a one-time call after failure.
**Sources:** scripts/providers/maven/provider.sh:199-306, scripts/providers/npm/provider.sh:83-129
**Exploration:** quick
**Status:** captured

## D3: Rerun command API

**Choice:** New provider function: provider_rerun_failed_tests_cmd(repo, build_file, failed_tests_file)
**Alternatives:**
- Pass test names as comma-separated string — simpler but risks shell quoting issues with long lists or special characters
**Rationale:** File-based input avoids shell escaping issues. Consistent with existing provider_build_cmd / provider_test_cmd pattern (returns a command string). The failed_tests_file contains one test identifier per line.
**Trade-offs:** Requires a temp file, slightly more complex than string passing.
**Sources:** scripts/providers/INTERFACE.md (existing cmd patterns)
**Exploration:** quick
**Status:** captured

## D4: Exit code on successful rerun

**Choice:** Exit 0 — treat flaky test rerun success as build success
**Alternatives:**
- Exit non-zero with flaky_test class — build still fails, requires manual intervention
- Configurable mode (ignore/warn/fail) — more flexible but adds config surface area
**Rationale:** Matches industry standard (BuildPulse, Surefire rerun). Flaky tests are logged for telemetry but don't block CI. The whole point of flaky detection is to stop false failures from blocking development.
**Trade-offs:** A genuinely broken test that happens to pass on retry once will be classified as flaky. Mitigated by cross-build correlation in the flaky test tracker (#26).
**Sources:** GitHub issue #18 requirements
**Exploration:** quick
**Status:** captured

## D5: Integration approach

**Choice:** Single rerun attempt after test failure detection (Approach A)
**Alternatives:**
- Multi-pass with configurable retry count — catches tests that fail 2/3 times but adds complexity
- Provider-native + orchestration hybrid — uses Surefire natively for Maven, inconsistent telemetry
**Rationale:** A test that fails twice in a row is broken, not flaky. Single rerun is sufficient for detecting genuine intermittent failures. Mirrors the existing infrastructure retry pattern (one retry).
**Trade-offs:** Won't catch tests that have a >50% failure rate but are still flaky. Acceptable — those are effectively broken.
**Sources:** scripts/run-with-progress.sh:448-449 (infrastructure retry pattern)
**Exploration:** quick
**Status:** captured

## D6: Context passing to run_with_healing

**Choice:** Environment variables (OVERUNITY_REPO, OVERUNITY_BUILD_FILE)
**Alternatives:**
- New CLI args (--repo, --build-file) — more explicit but changes call signature
- Parse from build command args — fragile, arg positions vary by provider
**Rationale:** build-level.sh already sets OVERUNITY_* vars for other purposes. Consistent pattern, no API change needed.
**Trade-offs:** Less explicit than positional args — depends on caller exporting the right vars.
**Sources:** scripts/build-level.sh:66-70 (existing OVERUNITY_* exports)
**Exploration:** quick
**Status:** captured

## D7: Provider scope

**Choice:** All 5 providers (Maven, npm, Gradle, Rust, dotnet) in this issue
**Alternatives:**
- Maven + npm only — these already have parse_stats; defer others
- Maven only — narrowest scope
**Rationale:** Complete coverage across all providers. Gradle, Rust, and dotnet will need provider_parse_stats implemented (at minimum for test_results extraction) alongside provider_rerun_failed_tests_cmd.
**Trade-offs:** Larger scope — Gradle/Rust/dotnet provider_parse_stats must be implemented. Mitigated by the fact that all three have well-defined test output formats (JUnit XML for Gradle, cargo test output, dotnet trx).
**Depends on:** D3 (rerun command API)
**Sources:** scripts/providers/INTERFACE.md, scripts/providers/*/provider.sh
**Exploration:** quick
**Status:** captured
