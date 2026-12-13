# Handover — issue-118-dashboard-compile-test-timing

## This Session

Implemented compile/test timing split bars on the casehub dashboard (#118): proportional volume bars (blue=compile, purple=test) on stage cards (right side) and level labels (left side), with Both/Compile/Test pills. Fixed position:relative + overflow:hidden on .phase to prevent hover-bleed where bars anchored to pipeline container instead of card. Fixed zero-data check (cs>0 not cs!=null).

Also diagnosed and fixed two silent data-flow failures blocking Turso panels (DORA/Health/Flaky):
- `commit` column in `builds` table is a SQLite reserved word — CREATE TABLE failed silently via libSQL pipeline returning HTTP 200 with per-statement errors; `tablesCreated=true` set anyway; every INSERT silently failed
- Dashboard worker had no `/storage/*` proxy; same-account Cloudflare `fetch()` returns error 1042 — fixed with `[[services]]` Service Binding

Flushed 29 historical builds to Turso. Filed #119 (storage proxy), #120 (Turso docs), #121 (setup wizard), #122 (test topology for visual tests).

## Decisions

- Dashboard worker deploy: always `npm run deploy` (predeploy runs 24 tests). Never `npx wrangler deploy`. Documented in `docs/worker/README.md` and overunity `CLAUDE.md`.
- Token rotation: always `bash rotate-token.sh` — checks for in-progress build first. Manual rotation broke 3 builds this session.
- Visual tests (Playwright): separate from predeploy gate — they inject into production KV. #122 tracks adding a test topology to fix this.

## State

- Branch: `issue-118-dashboard-compile-test-timing` on overunity
- #118 feature deployed to casehub.org/casehub-all/ (via casehub-all main)
- Last build on casehub-all: #49059450174 (failure) — phase data lost due to 409 rejections during session. Next build will show real data.
- Turso: 29 builds stored; panels showing in dashboard
- Tokens synced: `casehub-ci-dashboard` WRITE_TOKEN = `CI_DASHBOARD_TOKEN` = `DASHBOARD_TOKEN`

## Blockers

None — #122 is the only pending item (test topology), tracked in wizard sub-epic #51.

## References

| Item | Path |
|------|------|
| Diary | `blog/2026-12-13-turso-data-flow-fix.md` |
| Dashboard worker README | `casehub/all/docs/worker/README.md` |
| Turso storage guide | `overunity/docs/turso-storage.md` |
| Verify storage script | `overunity/scripts/verify-storage.sh` |
| Test files | `casehub/all/docs/worker/test-worker*.mjs` |
