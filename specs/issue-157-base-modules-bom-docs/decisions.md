# Decisions — issue-157-base-modules-bom-docs

## D1: Documentation scope and placement

**Choice:** Update three files — `docs/reference/configuration.md` (expanded comment + prose section), `docs/getting-started.md` (callout), `docs/reference/pipeline-format.md` (cross-reference at SNAPSHOT BOM note)
**Alternatives:**
- Single new guide doc — isolated but not discovered by users who go to configuration reference first
- README only — too shallow, no place for the race explanation
**Rationale:** Users encountering the BOM race will land in the configuration reference first; that's where the fix needs to be explained. Getting-started catches new adopters before they misconfigure. Pipeline-format cross-reference closes the loop for users who reach that doc via the SNAPSHOT BOM workaround.
**Trade-offs:** Three files to maintain instead of one, but each serves a different discovery path.
**Sources:** `docs/reference/configuration.md:103-107`, `docs/getting-started.md`, `docs/reference/pipeline-format.md:183`
**Exploration:** quick
**Status:** captured

## D2: Wizard BOM detection approach

**Choice:** Structural XML detection using DOMParser + confirm step — parse root POM's `<modules>` entries, fetch each module's `pom.xml`, check for `<packaging>pom</packaging>` AND `<dependencyManagement>` presence. Pre-populate `base-modules` with matches; surface note in Build Config sub-step for user to review.
**Alternatives:**
- Name heuristic (regex on `<modules>` for "bom/parent/platform/build") — fast (no extra API calls) but misses atypically named BOM modules and is fragile against XML variations
- Manual question only — no detection, user types paths themselves; flexible but requires deep project knowledge
**Rationale:** Existing Python scripts (`detect-cross-level-deps.py`, `check-cycles.py`) use proper `xml.etree.ElementTree` parsing rather than text search. The structural check (`<packaging>pom</packaging>` + `<dependencyManagement>`) is the actual Maven definition of a BOM module — not an inference from naming. DOMParser is available in browser context. The API cost (one fetch per root-level module) is acceptable for a one-time setup wizard; cap at 50 module entries to guard against very large repos.
**Trade-offs:** N extra GitHub API calls per Maven repo (one per root-level `<module>` entry). Soft cap at 50 modules. Only checks direct children of root POM — nested BOMs (e.g. `kogito-build/kogito-build-parent`) must be a direct `<module>` entry of the root to be detected.
**Sources:** `wizard/src/topology/auto-suggest.ts:81-105`, `wizard/src/github/org-scanner.ts:52-82`, `wizard/src/shared/types.ts:128`, `scripts/detect-cross-level-deps.py:30-60`, `scripts/check-cycles.py:66-115`
**Exploration:** quick
**Status:** captured

## D3: provider_check_base_cached tightening

**Choice:** Replace "any .pom exists" check with "pom-only directory exists" check using embedded Python — a directory with `.pom` and no `.jar` indicates a BOM/parent module
**Alternatives:**
- GAV manifest approach — prepare job writes BOM GAVs to artifact, level jobs validate against list; precise but adds workflow complexity
- POM count threshold — check that N or more POMs exist; avoids false positives from incidental POMs but doesn't distinguish BOM vs JAR module POMs
**Rationale:** The pom-only heuristic is accurate for Maven BOMs (which never produce JARs), requires no workflow changes, and closes the false-positive gap where JAR module POMs could pass the existing check.
**Trade-offs:** Heuristic could fail if the artifact group path contains aggregator POMs with JARs from non-base builds (unlikely given warm-cache artifact stripping). Does not validate specific module identity.
**Sources:** `scripts/providers/maven/provider.sh:166-185`
**Exploration:** quick
**Status:** captured
