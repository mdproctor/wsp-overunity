## POM parsing utilities — ruling

**Deviation:** vitest runs in Node.js (no browser globals). `DOMParser` is undefined, causing all 12 pom-utils tests to fail with `ReferenceError: DOMParser is not defined`.
**Ruling:** Installed `jsdom` as devDependency and added `// @vitest-environment jsdom` to `pom-utils.test.ts`. Production code uses DOMParser (correct — wizard runs in a real browser). Tests use jsdom to simulate the browser environment.
**Rationale:** DOMParser is the right API for browser-side XML parsing. jsdom is the standard vitest mechanism for enabling browser APIs in Node.js test environments. No change to production code required.
**Issue:** None filed — this is a test infrastructure gap, not a code defect. The plan did not specify vitest environment configuration.
