## D1: Publish abstraction — two new provider functions

**Choice:** Add `provider_publish_artifacts` and `provider_publish_metadata` to the provider interface. Move all Maven-specific logic out of `publish-packages.sh` into `providers/maven/provider.sh`. The orchestrator becomes format-agnostic: source provider, call both functions, pipe each `key|path` line to `publish_upload`.

**Alternatives:**
- Single combined `provider_publish_entries` function — simpler interface but mixes read-only artifact listing with side-effect metadata generation; harder to test metadata in isolation; no-op providers less clear
- Keep orchestrator structure, extract metadata only — less refactoring but artifact walking still has Maven assumptions (hardcoded extensions, `maven/` key prefix); npm would need a parallel code path in the orchestrator

**Rationale:** The provider interface already abstracts build-tool-specific logic. Publishing is build-tool-specific: Maven has JARs/POMs with maven-metadata.xml, npm has tarballs with package metadata, others may have nothing. Two functions give clean separation — artifact listing is read-only, metadata generation has write side effects — and each is independently testable.

**Trade-offs:** Every existing provider needs stub implementations (empty functions that output nothing). The provider interface grows by two functions.

**Sources:** `scripts/publish-packages.sh` (current inline Maven logic), `scripts/providers/INTERFACE.md` (existing provider contract), casehub-all `docs/publish-packages.sh` (snapshotVersions reference implementation)

**Exploration:** quick

**Status:** captured
