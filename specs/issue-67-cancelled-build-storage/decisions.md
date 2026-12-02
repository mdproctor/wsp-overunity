## D1: Scope and approach — fix all three finalize steps, not just storage

**Choice:** Remove cancellation guards from finalize job and all three flush steps (storage, dashboard, counter). Pass cancellation state to assemble-storage-payload.py via --cancelled flag.
**Alternatives:**
- Storage only — minimal change but leaves dashboard stuck "in progress" and counters lost
- Event-driven persistence — real-time but adds complexity disproportionate to the problem
**Rationale:** All three data sinks suffer the same gap. Fixing one but not the others leaves inconsistency. The fix is a condition change + one new flag — low risk.
**Trade-offs:** Finalize job now runs on cancellation, adding ~30s to cancelled workflow duration. Partial data is persisted (only completed phases), which is correct but could confuse dashboards that assume all phases are present.
**Sources:** reactor.yml:1183-1289, assemble-storage-payload.py, update-progress.sh, INTERFACE.md
**Exploration:** quick
**Status:** captured
