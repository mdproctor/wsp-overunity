# Compile/Test Timing Split Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> subagent-driven-development (recommended) or executing-plans to
> implement this plan task-by-task. Each task follows TDD
> (test-driven-development) and uses ide-tooling for structural
> editing. Steps use checkbox (`- [ ]`) syntax for tracking.
>
> **Note on tooling:** IntelliJ MCP is unavailable for this project — this
> is a pure HTML/JS single-file SPA change. Use the Edit tool directly for
> all code changes. Bash grep/find is acceptable for navigation in this
> context (no cross-file reference tracking needed).

**Spec:** `/Users/mdproctor/claude/overunity/docs/specs/issue-118-dashboard-compile-test-timing/2026-12-12-compile-test-timing-design.md`  
**Focal issue:** #118 — Dashboard: separate compile and test timing into clear views

**Goal:** Add a vertical compile/test split bar to every phase card and level label in the pipeline view, controlled by a pill row (Both | Compile | Test).

**Architecture:** All changes in `scripts/backends/dashboard/cloudflare/index.html` — a 1939-line single-file SPA. The key functions are `phaseBox()` (line 894, renders one phase card) and `renderPipe()` (line 946, renders the full pipeline tree). A new global `_timingPill` state drives what the bar shows. Pills call `setTimingPill()` which triggers a re-render from cached `window._data`.

**Tech Stack:** Vanilla JS, inline CSS, single HTML file. No build step. No external dependencies added.

## Global Constraints

- All changes in `scripts/backends/dashboard/cloudflare/index.html` only — no backend, worker, or shell script changes.
- Colours: compile = `--blue` (`#3b82f6`); test = `--purple` (`#a855f7`). Already defined in `:root`.
- Bar uses `position: absolute` on the right edge of each card — cards already have `position: relative` via `.test-progress`.
- Level label bar uses a mini inline bar separate from the `lvl-tag` text, constrained by `.lvl-tag`'s 22px width.

---

## Batch 1: Foundation — CSS, pill state, pill row

After this batch: the pill row (Both | Compile | Test) renders above the pipeline tree.
Bar CSS is in place. No bar rendering yet.

### Task 1: CSS styles and global pill state

**Files:**
- Modify: `scripts/backends/dashboard/cloudflare/index.html:340` (before `</style>`)
- Modify: `scripts/backends/dashboard/cloudflare/index.html:743` (after `let prevPhaseStates={}`)

**Interfaces:**
- Produces: `.timing-pill-row`, `.timing-pill`, `.timing-pill.active`, `.timing-bar`, `.timing-bar-compile`, `.timing-bar-test` CSS classes; global `let _timingPill = 'both'`

- [ ] **Step 1: Add CSS before `</style>` (line 340)**

Insert the following block immediately before `</style>` at line 340:

```css
.timing-pill-row { display: flex; gap: 4px; margin-bottom: 8px; }
.timing-pill { padding: 2px 8px; border-radius: 10px; font-size: 10px; font-weight: 600; cursor: pointer; border: 1px solid var(--border); color: var(--muted); background: transparent; font-family: inherit; }
.timing-pill.active { background: var(--surface2); color: var(--text); border-color: var(--dim); }
.timing-pill:hover:not(.active) { border-color: var(--dim); }
.timing-bar { position: absolute; top: 0; right: 0; width: 20px; height: 100%; display: flex; flex-direction: column; border-radius: 0 5px 5px 0; overflow: hidden; pointer-events: none; }
.timing-bar-compile { background: rgba(59,130,246,0.55); display: flex; align-items: center; justify-content: center; overflow: hidden; }
.timing-bar-test { background: rgba(168,85,247,0.55); display: flex; align-items: center; justify-content: center; overflow: hidden; }
.timing-bar span { writing-mode: vertical-rl; font-size: 7px; color: rgba(255,255,255,0.9); white-space: nowrap; overflow: hidden; text-overflow: clip; }
.lvl-timing { display: flex; flex-direction: column; width: 4px; height: 24px; border-radius: 2px; overflow: hidden; margin: 2px auto 0; }
.lvl-timing-compile { background: rgba(59,130,246,0.6); }
.lvl-timing-test { background: rgba(168,85,247,0.6); }
```

- [ ] **Step 2: Add global `_timingPill` state (line 743)**

Insert after `let prevPhaseStates={};` at line 743:

```js
let _timingPill = 'both'; // 'both' | 'compile' | 'test'
```

- [ ] **Step 3: Verify the CSS is syntactically correct**

Open the file in a browser (`python3 -m http.server 8080` from the `cloudflare/` directory, then navigate to `http://localhost:8080/index.html?worker=https://casehub-all.casehub.workers.dev`). Browser DevTools should show no CSS parse errors.

- [ ] **Step 4: Commit**

```bash
git -C /Users/mdproctor/claude/overunity add scripts/backends/dashboard/cloudflare/index.html
git -C /Users/mdproctor/claude/overunity commit -m "wip(#118): add timing bar CSS and pill state"
```

---

### Task 2: `setTimingPill()` and pill row in `renderPipe()`

**Files:**
- Modify: `scripts/backends/dashboard/cloudflare/index.html:866` (Pipeline renderer section — add `setTimingPill` before `phaseBox`)
- Modify: `scripts/backends/dashboard/cloudflare/index.html:946` (`renderPipe` function body)

**Interfaces:**
- Consumes: `_timingPill` global (Task 1); `window._data` (existing global with current build data)
- Produces: `setTimingPill(pill)` global function; pill row HTML injected at top of every pipeline container

- [ ] **Step 1: Add `setTimingPill()` before `phaseBox` (around line 866)**

In the `// ── Pipeline renderer` section (line 866), add this function before `function phaseBox`:

```js
function setTimingPill(pill) {
  _timingPill = pill;
  const cur = window._data?.current;
  if (cur) renderPipe(cur.phases, 'cur-pipe', 'showDetail', cur);
  // History entry pipelines re-render on next full refresh automatically.
  // Current build is the primary use case for pill selection.
}
```

- [ ] **Step 2: Add pill row to `renderPipe()` (line 946)**

The function currently starts with:
```js
function renderPipe(phases,id,clickFn,run){
  const el=document.getElementById(id);if(!el||!window._pipeline)return;
  const m={};(phases||[]).forEach(p=>m[p.name]=p);
```

Add the pill row generation immediately after the `const m=...` line:

```js
  const pillRow = `<div class="timing-pill-row">` +
    `<button class="timing-pill${_timingPill==='both'?' active':''}" onclick="setTimingPill('both')">Both</button>` +
    `<button class="timing-pill${_timingPill==='compile'?' active':''}" onclick="setTimingPill('compile')">Compile</button>` +
    `<button class="timing-pill${_timingPill==='test'?' active':''}" onclick="setTimingPill('test')">Test</button>` +
    `</div>`;
```

Then at the end of `renderPipe`, where `el.innerHTML=html+'</div>';` appears (line 976), change it to:

```js
  el.innerHTML = pillRow + html + '</div>';
```

- [ ] **Step 3: Manual verification**

Reload `http://localhost:8080/index.html`. Confirm:
- Pill row (Both · Compile · Test) appears above the pipeline tree
- Clicking each pill highlights it (`.active` class applied)
- No JS console errors

- [ ] **Step 4: Commit**

```bash
git -C /Users/mdproctor/claude/overunity add scripts/backends/dashboard/cloudflare/index.html
git -C /Users/mdproctor/claude/overunity commit -m "wip(#118): add pill row to pipeline view"
```

---

## Batch 2: Bar rendering — phase cards and level labels

After this batch: each phase card shows the split bar; each level label shows a mini aggregate bar; pill selection filters both.

### Task 3: Split bar in `phaseBox()`

**Files:**
- Modify: `scripts/backends/dashboard/cloudflare/index.html:894` (`phaseBox` function)

**Interfaces:**
- Consumes: `_timingPill` global; `p.duration_s`, `p.test_duration_s` (existing phase fields); `fmt()` (existing duration formatter)
- Produces: `.timing-bar` HTML injected into each phase card; body `dur` text suppressed when bar is visible

- [ ] **Step 1: Locate the timing section of `phaseBox` (lines 913–914)**

The current code (lines 913–914) is:
```js
  const dur=displayStatus==='in_progress'?ago(p.started):p.duration_s!=null?fmt(p.duration_s):'';
  if(p.test_status&&displayStatus==='success')displayStatus=p.test_status==='success'?'success':'failure';
```

After the existing `const dur=...` line, add the bar computation block:

```js
  // Timing bar — compile top, test bottom, proportional split
  let timingBar = '';
  const cs = p.duration_s, ts = p.test_duration_s;
  if (cs != null || ts != null) {
    const compileS = cs ?? 0, testS = ts ?? 0, total = compileS + testS;
    const compilePct = total > 0 ? (compileS / total * 100).toFixed(1) : (cs != null ? 100 : 0);
    const testPct = (100 - compilePct).toFixed(1);
    if (_timingPill === 'both') {
      timingBar = `<div class="timing-bar">` +
        (compileS > 0 ? `<div class="timing-bar-compile" style="height:${compilePct}%"><span>${fmt(compileS)}</span></div>` : '') +
        (ts != null && testS > 0 ? `<div class="timing-bar-test" style="height:${testPct}%"><span>${fmt(testS)}</span></div>` : '') +
        `</div>`;
    } else if (_timingPill === 'compile' && cs != null) {
      timingBar = `<div class="timing-bar"><div class="timing-bar-compile" style="height:100%"><span>${fmt(cs)}</span></div></div>`;
    } else if (_timingPill === 'test') {
      timingBar = ts != null
        ? `<div class="timing-bar"><div class="timing-bar-test" style="height:100%"><span>${fmt(ts)}</span></div></div>`
        : `<div class="timing-bar" style="opacity:0.3"><div style="height:100%;background:var(--border)"></div></div>`;
    }
  }
  const showBodyDur = timingBar === '' && displayStatus !== 'in_progress';
```

- [ ] **Step 2: Suppress `dur` in the card body when bar is visible**

Currently the card body info div uses `dur` (line 932):
```js
    `<div class="info">${label||dur||'—'}</div>`+
```

Change it to suppress `dur` when the bar is visible:
```js
    `<div class="info">${label||(timingBar===''?dur:'')||'—'}</div>`+
```

- [ ] **Step 3: Inject `timingBar` into the card HTML**

The card's return string (line 930) starts with:
```js
  return`<div class="phase ${displayStatus}${testingClass}" ${clickFn?`onclick="${clickFn}('${p.name}')"`:''}>`+
```

Change it to:
```js
  return`<div class="phase ${displayStatus}${testingClass}" style="padding-right:${timingBar?'24px':'4px'}" ${clickFn?`onclick="${clickFn}('${p.name}')"`:''}>`+
```

And just before the closing `</div>` of the card (line 943, `\`</div>\``), inject the bar:
```js
    timingBar+
    `</div>`;
```

The full closing sequence should be:
```js
    (healed?`<div class="info" style="color:var(--yellow)">🔧</div>`:'')+
    timingBar+
    `</div>`;
```

- [ ] **Step 4: Manual verification**

Reload the dashboard. With a build that has both `duration_s` and `test_duration_s` populated:
- **Both pill**: each card shows blue (compile) top + purple (test) bottom bar on the right edge, with time text in each half
- **Compile pill**: each card shows full blue bar with compile time
- **Test pill**: each card shows full purple bar with test time (grey placeholder for compile-only phases)
- Card content (name, module count, test count) is not obscured

- [ ] **Step 5: Commit**

```bash
git -C /Users/mdproctor/claude/overunity add scripts/backends/dashboard/cloudflare/index.html
git -C /Users/mdproctor/claude/overunity commit -m "wip(#118): split bar on phase cards"
```

---

### Task 4: Aggregate bar on level labels

**Files:**
- Modify: `scripts/backends/dashboard/cloudflare/index.html:946` (`renderPipe` — the `lvl` helper and level rendering)

**Interfaces:**
- Consumes: `_timingPill` global; `m` (phase map, keyed by phase name); level topology from `window._pipeline.levels`
- Produces: `.lvl-timing` mini bar below each level ID label

- [ ] **Step 1: Replace the `lvl` helper inside `renderPipe` (line 954)**

Current code (line 954):
```js
  const lvl=(label,content,cls='pipe-full')=>`<div class="pipe-level"><span class="lvl-tag">${label}</span><div class="pipe-row ${cls}">${content}</div></div>`;
```

Replace with a version that accepts level phases and renders an aggregate mini bar:

```js
  const lvl=(label,content,levelPhases,cls='pipe-full')=>{
    let lvlBar='';
    if(levelPhases&&levelPhases.length){
      const maxC=Math.max(0,...levelPhases.filter(Boolean).map(p=>p.duration_s??0));
      const maxT=Math.max(0,...levelPhases.filter(Boolean).map(p=>p.test_duration_s??0));
      const total=maxC+maxT;
      if(total>0){
        const compilePct=total>0?(maxC/total*100).toFixed(1):0;
        const testPct=(100-compilePct).toFixed(1);
        if(_timingPill==='both'){
          lvlBar=`<div class="lvl-timing">`+
            (maxC>0?`<div class="lvl-timing-compile" style="height:${compilePct}%"></div>`:'')+
            (maxT>0?`<div class="lvl-timing-test" style="height:${testPct}%"></div>`:'')+
            `</div>`;
        }else if(_timingPill==='compile'&&maxC>0){
          lvlBar=`<div class="lvl-timing"><div class="lvl-timing-compile" style="height:100%"></div></div>`;
        }else if(_timingPill==='test'&&maxT>0){
          lvlBar=`<div class="lvl-timing"><div class="lvl-timing-test" style="height:100%"></div></div>`;
        }
      }
    }
    return`<div class="pipe-level"><span class="lvl-tag">${label}${lvlBar}</span><div class="pipe-row ${cls}">${content}</div></div>`;
  };
```

- [ ] **Step 2: Pass level phases to each `lvl()` call in the render loop (line 957)**

The existing level rendering loop (lines 957–975) calls `lvl(level.id, ...)`. It needs to pass the actual phase objects for the level.

Add a helper to collect phase objects for a level, then thread it through:

```js
  window._pipeline.levels.forEach((level,i)=>{
    if(i>0) html+=conn;
    const nameMap=level.names||{};
    const stacks=level.stacks.map(s=>Array.isArray(s)?s.map(n=>m[nameMap[n]||n]):[m[s.name]||m[s.repos?.[0]]].filter(Boolean));
    const sorted=stacks.length>1?tall(stacks):stacks;
    // Collect all phases in this level for aggregate bar (including base and convergence)
    const levelPhases=[
      level.base?m[level.base]:null,
      ...stacks.flat(2),
      level.convergence?m[level.convergence]:null
    ].filter(Boolean);
    if(level.base){
      html+=lvl(level.id,phaseBox(m[level.base],clickFn,run),levelPhases);
      html+=fan;
      html+=row(sorted.map(s=>s.length>1?grp(s):phaseBox(s[0],clickFn,run)).join(''),'pipe-parallel');
      html+=fan;
      if(level.convergence){html+=row(phaseBox(m[level.convergence],clickFn,run));}
    }else if(stacks.length>=3){
      html+=lvl(level.id,sorted.map(s=>grp(s)).join(''),levelPhases,'pipe-parallel');
    }else if(stacks.length===2){
      html+=lvl(level.id,sorted.map(s=>grp(s)).join(''),levelPhases,'pipe-parallel');
    }else{
      html+=lvl(level.id,grp(sorted[0]),levelPhases);
    }
  });
```

- [ ] **Step 3: Manual verification**

Reload the dashboard. Check:
- Each level label (L0, L1 …) shows a small split-colour mini bar below the level ID text
- Bar reflects max compile / max test across phases in that level
- Pills filter the level bar consistently with the phase card bars
- Level ID text is still readable

- [ ] **Step 4: Commit**

```bash
git -C /Users/mdproctor/claude/overunity add scripts/backends/dashboard/cloudflare/index.html
git -C /Users/mdproctor/claude/overunity commit -m "feat(#118): compile/test split bar on phase cards and level labels"
```

---

## Testing

No automated test suite exists for the dashboard HTML/JS. All verification is manual via browser.

**Local server:**
```bash
cd /Users/mdproctor/claude/overunity/scripts/backends/dashboard/cloudflare
python3 -m http.server 8080
# Open: http://localhost:8080/index.html?worker=https://casehub-all.casehub.workers.dev
```

**Verification checklist:**
- [ ] Both pill (default): split bar visible on all phase cards that have `test_duration_s`
- [ ] Compile pill: full blue bar on all cards; level labels show full blue mini bar
- [ ] Test pill: full purple bar on all cards; grey placeholder on compile-only phases
- [ ] Level labels: aggregate bar reflects level max, not individual phase
- [ ] Clicking between pills re-renders the pipeline without full page reload
- [ ] Cards with no `test_duration_s` (compile-only): test pill shows grey placeholder
- [ ] `build_mode=compile` history entries: compile-only bar behaviour correct
- [ ] No JS errors in DevTools console

---

## References

- `/Users/mdproctor/claude/overunity/docs/specs/issue-118-dashboard-compile-test-timing/2026-12-12-compile-test-timing-design.md` — design spec
- `scripts/backends/dashboard/cloudflare/index.html:894` — `phaseBox` function
- `scripts/backends/dashboard/cloudflare/index.html:946` — `renderPipe` function
- `scripts/backends/dashboard/cloudflare/index.html:340` — CSS end
- `scripts/backends/dashboard/cloudflare/worker/src/index.js:143` — `test_duration_s`, `test_started`, `test_ended` per phase
- `scripts/update-progress.sh:130` — TIMING_BREAKDOWN parsing
- GitHub #118 — issue
