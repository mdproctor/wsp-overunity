# Decisions — #118 Dashboard compile/test timing

## D1: No separate tabs — pills control the view

**Choice:** Pills (Both | Compile | Test) control what timing is displayed; the pipeline tree remains a single view  
**Alternatives:**
- Three-tab model (Combined | Compile | Test) — heavier UI, requires switching context to compare  
**Rationale:** Pills are lighter and keep the full pipeline visible at all times; the split bar conveys the same information inline  
**Trade-offs:** No dedicated "clean compile-only" view, but the bar + Compile pill serves the same purpose  
**Exploration:** quick  
**Status:** captured

## D2: Vertical split bar on each stage card and level label

**Choice:** A vertical bar on the side of each phase card and each level label, proportionally split (compile top, test bottom), with the timing numbers centered in each portion  
**Alternatives:**
- Text annotation only — simpler but doesn't convey the proportion visually  
- Horizontal bar — less natural for a top/bottom compile/test mental model  
**Rationale:** Visual proportion communicates the compile-vs-test balance at a glance across the whole pipeline tree; numbers provide precision  
**Trade-offs:** Adds visual complexity to each card  
**Exploration:** quick  
**Status:** captured

## D3: Uniform model for single-job and two-job builds

**Choice:** Same visual model regardless of whether compile and test run in one GitHub Actions job or two separate jobs  
**Alternatives:**
- Different treatment per job structure — unnecessary complexity; Maven always reports both durations  
**Rationale:** Maven always reports compile and test phases separately; the UI should present this consistently regardless of job structure  
**Trade-offs:** Data source differs (parsed TIMING_BREAKDOWN vs separate job timing), but that is a data-layer concern, not a UI concern  
**Exploration:** quick  
**Status:** captured

## D4: Fixed bar height, proportional split

**Choice:** Cards and level labels maintain fixed height; the bar fills that height with a proportional split at compile% / (compile + test)%  
**Alternatives:**
- Variable height scaled to level max — adds information density but creates uneven layouts  
- Variable height scaled to build max — fastest repos would have tiny bars  
**Rationale:** Numbers in each half already convey absolute times; the bar only needs to convey proportion. Fixed height keeps the grid clean.  
**Trade-offs:** Cannot visually compare absolute durations between repos  
**Exploration:** quick  
**Status:** captured

## D5: Header duration unchanged

**Choice:** The build header duration (overall wall-clock) is not changed by pill selection  
**Rationale:** The header duration is a property of the run, not the view; changing it per pill would confuse users who expect the headline number to be stable  
**Trade-offs:** None significant  
**Exploration:** quick  
**Status:** captured
