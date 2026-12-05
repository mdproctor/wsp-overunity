## D1: Internal representation of single-repo builds

**Choice:** Keep `.` as the repo path identifier in the synthetic pipeline. Fix the three bugs (L0→L1, artifact download, artifact collection) and add display name mapping.
**Alternatives:**
- Replace `.` with actual repo name — breaks build-level.sh path resolution (`repo/BUILD_FILE` becomes `real-name/pom.xml` which doesn't exist at root)
- Introduce `single_repo: true` config flag — adds config surface area that the docs already promise isn't needed
**Rationale:** `.` is semantically correct (current directory), and 90% of the system already handles it. The three bugs are localized fixes, not redesigns. Minimal change surface.
**Trade-offs:** `.` as a repo name is a sentinel value that code must special-case. Future scripts that iterate repos must know about it.
**Sources:** compute-matrices.py:128, build-level.sh:157, build-level.sh:184, reactor.yml:477-483
**Exploration:** quick
**Status:** captured

## D2: Synthetic pipeline level ID

**Choice:** Change from `L0` to `L1` in all three synthetic pipeline generation sites.
**Alternatives:**
- Add an `l0` consumer job — would require a new job in reactor.yml, more complex
- Remap L0 to L1 in compute-matrices.py — hidden transformation, confusing
**Rationale:** `L0` was never a valid build level — it's always been handled by the `prepare` job through `base-modules` config. `L1` is the first level that has a corresponding build job (`level1`). The fallback should use `L1` to match the existing job structure.
**Trade-offs:** None — this is a pure bug fix.
**Sources:** reactor.yml:481, reactor.yml:315, compute-matrices.py:129, reactor.yml:648-656
**Exploration:** quick
**Status:** captured

## D3: Artifact download resilience

**Choice:** Output a `single-repo` flag from the config job. Level jobs use it to set `continue-on-error: true` on artifact downloads.
**Alternatives:**
- Always `continue-on-error: true` — loses clear error messages in multi-repo when artifact download genuinely fails
- Conditional `if:` on download step — skips download entirely, but some single-repo setups might eventually need prior artifacts (e.g., test mode with source_run_id)
**Rationale:** The flag approach preserves multi-repo error handling while making single-repo work. It's explicit and debuggable.
**Trade-offs:** Adds one job output to the config job. Minimal complexity.
**Sources:** reactor.yml:706-709
**Exploration:** quick
**Status:** captured

## D4: Artifact collection for repo `.`

**Choice:** When repo is `.`, skip prefix-matching entirely and rely on the snapshot sweep.
**Alternatives:**
- Use artifact-group as sole prefix — requires user to set artifact-group, which isn't required in minimal config
- Skip artifact collection entirely for single-repo — might break publish workflows
**Rationale:** The snapshot sweep (find files newer than marker within `$ARTIFACT_PATH`) is semantically correct for root builds and already exists as a fallback path. It captures exactly what was produced during the build.
**Trade-offs:** Snapshot sweep is slightly broader than prefix matching — may include non-project artifacts if artifact-group is empty and the cache path encompasses downloaded dependencies. In practice, this is harmless because single-repo artifact uploads are unused (no next level).
**Sources:** build-level.sh:180-201
**Exploration:** quick
**Status:** captured

## D5: Display names for single-repo builds

**Choice:** Add `--repo-name` argument to compute-matrices.py. Reactor.yml passes `github.event.repository.name`. Matrix entry `name` uses repo-name instead of `.`.
**Alternatives:**
- Map `.` to display name in build-level.sh — fixes logs but not GitHub Actions job names
- Use fixed label "build" — generic, loses identity
**Rationale:** Matrix entry `name` flows to the GitHub Actions job display name (`L1: casehub-parent`), dashboard phase name, and log notices. Fixing it at the source (compute-matrices) cascades through all consumers. `build-level.sh` line 164 already handles `NAME != repo` → `PHASE_NAME = NAME`.
**Trade-offs:** Adds one CLI argument. Requires reactor.yml to pass it. Fallback: if not provided, name stays `.`.
**Sources:** compute-matrices.py:174-177, build-level.sh:163-166, reactor.yml:649
**Exploration:** quick
**Status:** captured
