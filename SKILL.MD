---
name: data-flow-diagram
description: Build an animated, step-through data-flow diagram for any system (one self-contained HTML file, no build step) showing how a request moves between services, queues, caches and databases, then export it as a GIF. Use when the user wants to visualize, present or explain a request lifecycle, data flow, or architecture interaction.
---

# Animated data-flow diagram

This skill is fully self-contained. It produces:

1. `data-flow.html`: one file with inline CSS and JS. Dots travel along edges between services and data stores one step at a time. It has a caption, a clickable step list, per-store read/write highlighting, speed control, and optional scenario toggles.
2. A GIF recorded from it with a headless browser.

You only fill in a `CONFIG` block (nodes, stores, edges, steps). The engine below stays unchanged.

## Workflow

1. **Understand the real system first.** Read the docs and code. For the single scenario to animate, establish:
   - the actors (UI, API, workers, orchestrators, LLMs, gateways, third parties),
   - the stores (databases, caches, queues, object storage) and the specific tables/keys/queues each step touches,
   - **who initiates each hop.** A connection is not a call direction. Write down "A calls B" for every hop.
   - If the user's description conflicts with the code or docs, say so and ask.
2. **Design the layout** (rules below), then write `data-flow.html` from the template, replacing only the `CONFIG` block (and `<title>`).
3. **Preview**: open it in a browser. Space plays or pauses, arrow keys step, `R` restarts. Fix overlapping boxes, clipped labels, or arrows through boxes.
4. **Record the GIF** (section below) if requested, then inspect a mid-run frame.
5. Report the output paths. If the user asks for a changed version, save a new file (`-v2`) instead of overwriting.

## Layout rules (these prevent misleading diagrams)

- **Positions must match real call direction.** Do not put B between A and C in a row unless A really calls B, which calls C. If two services only talk through a queue, show them connected through the queue and not by a direct line. Put a gateway or tool layer next to the component that uses it.
- Every hop used in a step needs an edge between those two nodes. Edges are direction-agnostic; a transfer may run either way along one.
- Label edges with the protocol or command (`HTTP`, `SQL`, `BRPOP`), kept short so they fit between boxes. Make sure labels don't overlap boxes.
- Route paths so they don't pass through boxes. Use `M x y L x y ...` with right angles when needed.
- `op` is the literal call (`LPUSH jobs:pending`, `INSERT orders`); `detail` explains why in one or two sentences.
- One scenario per diagram. Put variants (cache hit, failure, retry) behind `OPTIONS` toggles instead of adding unrelated steps.
- Canvas is 1200x720. Put stores on the left and right edges, actors in the middle. Stores are tall cylinders listing the rows/keys/queues that steps touch.

## CONFIG reference

- `NODES`: `{ id: { x, y, w, h, title, sub, note?: [lines], color?, dashed? } }`. `dashed` is for components with limited access (for example an LLM). `color` tints the title and pulse ring.
- `STORES`: `{ id: { x, y, w, h, color, title, sub, items: [[itemId, label], ...] } }`. Item rows light up with R/W badges when a step lists them.
- `EDGES`: `{ a, b, d, label, lx, ly, anchor? }`. `d` is an SVG path from one box edge to the other; `lx, ly` position the label.
- `TAGS`: step categories with label and color, shown as a pill and dot (for example `control`, `deterministic`, `llm`). Define any you like.
- `OPTIONS`: `[{ id, label }]` checkboxes. Their values arrive as `opts[id]` in `buildSteps`.
- `buildSteps(opts)` returns ordered steps: `{ group, tag, title, op, detail, items?, phases }`.
  - `items`: `I(storeId, itemId, 'r' | 'w')` rows touched.
  - `phases` run sequentially. A phase is an array of transfers `T(from, to, kind, delayMs?)` that run in parallel, or `P(nodeId, ms)` for a processing pulse.
  - `kind` is `req` (signal), `read`, `write`, or `llm`; it sets dot and edge color.
  - Helpers: `chain([a,b,c], kind)` makes sequential hops; `roundTrip([a,b,c], backKind)` goes there and back.

## Template: `data-flow.html`

Replace the contents of `CONFIG` (the example is a generic web app: client → API → database/cache/queue → worker). Keep everything below the `ENGINE` marker as is.

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Data flow</title>
<style>
:root{--bg:#0b0f14;--panel:#121820;--panel-2:#171e27;--border:#252e39;--border-strong:#3a4552;--text:#e6edf3;--muted:#8b96a3;--faint:#5d6874;--req:#c9d1d9;--read:#38bdf8;--write:#f59e0b;--llm:#a78bfa;--mono:ui-monospace,SFMono-Regular,Menlo,Consolas,monospace}
*{box-sizing:border-box}[hidden]{display:none!important}
body{margin:0;background:var(--bg);color:var(--text);font:15px/1.5 system-ui,-apple-system,"Segoe UI",Roboto,sans-serif}
.top{display:flex;flex-wrap:wrap;gap:16px 32px;align-items:flex-start;justify-content:space-between;padding:20px 24px 0}
.top h1{margin:0;font-size:22px;font-weight:600}.top .sub{margin:4px 0 0;color:var(--muted)}
.context{max-width:560px;background:var(--panel);border:1px solid var(--border);border-radius:10px;padding:8px 14px}
.context summary{cursor:pointer;color:var(--muted);font-size:13px}.context blockquote{margin:8px 0 4px;font-size:13px;line-height:1.55}
.layout{display:grid;grid-template-columns:minmax(0,1fr) 340px;gap:20px;padding:16px 24px 24px}
@media(max-width:1100px){.layout{grid-template-columns:minmax(0,1fr)}}
.stage-col{display:flex;flex-direction:column;gap:12px;min-width:0}
.stage{background:var(--panel);border:1px solid var(--border);border-radius:12px;padding:8px}
#diagram{display:block;width:100%;height:auto}
.edge{fill:none;stroke:var(--border-strong);stroke-width:2;transition:stroke .2s,stroke-width .2s}
.edge.on{stroke-width:3}.edge.on.k-req{stroke:var(--req)}.edge.on.k-read{stroke:var(--read)}.edge.on.k-write{stroke:var(--write)}.edge.on.k-llm{stroke:var(--llm)}
.edge-label{fill:var(--faint);font:11px var(--mono)}
.node .box{fill:var(--panel-2);stroke:var(--border-strong);stroke-width:1.5;transition:stroke .2s}
.node.active .box{stroke:var(--text);stroke-width:2}
.node .title{fill:var(--text);font-size:16px;font-weight:600}.node .sub{fill:var(--muted);font-size:12px}.node .note{fill:var(--faint);font-size:12px}
.node.dashed .box{stroke-dasharray:6 4}
.halo{fill:none;stroke-width:2;opacity:0;transform-box:fill-box;transform-origin:center}
.halo.pulsing{animation:pulse 1s ease-out infinite}
@keyframes pulse{0%{opacity:.9;transform:scale(1)}100%{opacity:0;transform:scale(1.1)}}
body.frozen .halo.pulsing{animation-play-state:paused}
@media(prefers-reduced-motion:reduce){.halo.pulsing{animation:none;opacity:.9}}
.store .body,.store .lid{stroke-width:1.5;transition:stroke-width .2s}.store.active .body,.store.active .lid{stroke-width:2.5}
.store .title{fill:var(--text);font-size:17px;font-weight:600}.store .sub{fill:var(--muted);font-size:12px}
.row rect{fill:#161d26;stroke:#242d38;stroke-width:1;transition:fill .2s,stroke .2s}
.row text{fill:var(--muted);font:12px var(--mono)}.row .badge{fill:transparent;font:600 11px var(--mono)}
.row.touched rect{fill:#1b2430}.row.touched text{fill:var(--req)}.row.touched .badge{fill:var(--muted)}
.row.active-r rect{fill:rgba(56,189,248,.16);stroke:var(--read);stroke-width:1.5}
.row.active-w rect{fill:rgba(245,158,11,.16);stroke:var(--write);stroke-width:1.5}
.row.active-rw rect{fill:rgba(230,237,243,.1);stroke:var(--text);stroke-width:1.5}
.row.active-r text,.row.active-w text,.row.active-rw text{fill:var(--text)}
.row.active-r .badge{fill:var(--read)}.row.active-w .badge{fill:var(--write)}.row.active-rw .badge{fill:var(--text)}
.dot .head{stroke:var(--bg);stroke-width:1.5}
.dot-req .head,.dot-req .trail{fill:var(--req)}.dot-read .head,.dot-read .trail{fill:var(--read)}.dot-write .head,.dot-write .trail{fill:var(--write)}.dot-llm .head,.dot-llm .trail{fill:var(--llm)}
.legend{display:flex;flex-wrap:wrap;gap:8px 20px;color:var(--muted);font-size:13px}
.legend-item{display:inline-flex;align-items:center;gap:8px}.swatch{width:10px;height:10px;border-radius:50%;display:inline-block}
.swatch.k-req{background:var(--req)}.swatch.k-read{background:var(--read)}.swatch.k-write{background:var(--write)}.swatch.k-llm{background:var(--llm)}
.controls{display:flex;flex-wrap:wrap;align-items:center;gap:12px 20px}.btn-group{display:flex;gap:8px}
button,select{font:inherit;font-size:14px;color:var(--text);background:var(--panel-2);border:1px solid var(--border-strong);border-radius:8px;padding:6px 14px;cursor:pointer}
button:hover,select:hover{border-color:var(--muted)}button:disabled{opacity:.4;cursor:default}
button.primary{background:#1f6feb;border-color:#1f6feb;min-width:88px}button.primary:hover{background:#2b7bf5}select{padding:5px 8px}
.field{display:inline-flex;align-items:center;gap:8px;color:var(--muted);font-size:14px}.field.check{cursor:pointer}.field input{accent-color:#1f6feb}
.caption{background:var(--panel);border:1px solid var(--border);border-radius:12px;padding:14px 18px 16px;min-height:150px}
.cap-head{display:flex;align-items:center;gap:10px}.cap-count{color:var(--muted);font-size:13px}
.caption h2{margin:6px 0 8px;font-size:18px;font-weight:600}
.caption code{display:inline-block;font:13px var(--mono);background:var(--panel-2);border:1px solid var(--border);border-radius:6px;padding:3px 8px}
.caption p{margin:10px 0 0;color:var(--muted);max-width:80ch}
.tag{font-size:12px;font-weight:500;border-radius:999px;padding:1px 10px;border:1px solid}
.chips{display:flex;flex-wrap:wrap;gap:8px;margin-top:12px}.chip{font:12px var(--mono);border-radius:6px;padding:2px 8px;border:1px solid}
.chip-r{color:var(--read);border-color:rgba(56,189,248,.45)}.chip-w{color:var(--write);border-color:rgba(245,158,11,.45)}
.steps{background:var(--panel);border:1px solid var(--border);border-radius:12px;padding:14px 10px 10px;align-self:start;max-height:calc(100vh - 140px);overflow-y:auto;position:sticky;top:16px}
@media(max-width:1100px){.steps{position:static;max-height:none}}
.steps h2{margin:0 8px 8px;font-size:14px;font-weight:600;color:var(--muted)}.steps ol{list-style:none;margin:0;padding:0}
.group-head{margin:12px 8px 4px;font-size:12px;color:var(--faint)}.group-head:first-child{margin-top:0}
.step-btn{display:flex;align-items:baseline;gap:10px;width:100%;text-align:left;background:transparent;border:1px solid transparent;border-radius:8px;padding:6px 8px;color:var(--muted);font-size:14px}
.step-btn:hover{background:var(--panel-2);border-color:transparent}
.step-btn .num{font:12px var(--mono);color:var(--faint);min-width:20px}.step-btn .kdot{width:8px;height:8px;border-radius:50%;flex:none;align-self:center}
.step-btn.done{color:var(--req)}.step-btn.current{background:var(--panel-2);border-color:var(--border-strong);color:var(--text)}.step-btn.current .num{color:var(--text)}
</style>
</head>
<body>
<header class="top">
  <div><h1 id="h-title"></h1><p class="sub" id="h-sub"></p></div>
  <details class="context" id="h-context" hidden><summary id="h-context-sum"></summary><blockquote id="h-context-body"></blockquote></details>
</header>
<main class="layout">
  <section class="stage-col">
    <div class="stage"><svg id="diagram" viewBox="0 0 1200 720" role="img"></svg></div>
    <div class="legend">
      <span class="legend-item"><span class="swatch k-req"></span>Request / signal</span>
      <span class="legend-item"><span class="swatch k-read"></span>Read (data out of a store)</span>
      <span class="legend-item"><span class="swatch k-write"></span>Write (data into a store)</span>
      <span class="legend-item"><span class="swatch k-llm"></span>LLM / external call</span>
    </div>
    <div class="controls">
      <div class="btn-group">
        <button id="btn-prev" type="button" title="Previous (←)">Back</button>
        <button id="btn-play" type="button" class="primary" title="Play / pause (space)">Play</button>
        <button id="btn-next" type="button" title="Next (→)">Next</button>
        <button id="btn-restart" type="button" title="Restart (R)">Restart</button>
      </div>
      <label class="field">Speed
        <select id="speed"><option value="0.5">0.5×</option><option value="1" selected>1×</option><option value="1.5">1.5×</option><option value="2">2×</option></select>
      </label>
      <span id="options" style="display:contents"></span>
    </div>
    <article class="caption" aria-live="polite">
      <div class="cap-head"><span id="cap-count" class="cap-count">Ready</span><span id="cap-tag" class="tag" hidden></span></div>
      <h2 id="cap-title"></h2><code id="cap-op" hidden></code><p id="cap-detail"></p><div id="cap-items" class="chips"></div>
    </article>
  </section>
  <aside class="steps"><h2>Order of operations</h2><ol id="step-list"></ol></aside>
</main>
<script>
'use strict';
// ═════════════════════════ CONFIG: edit this block only ═════════════════════════
const CONFIG = {
  title: 'How a checkout request flows through the system',
  subtitle: 'Each dot is one transfer. A dot moves in the direction the data moves.',
  context: { summary: 'Scenario', text: 'A customer places an order. The API stores it, queues a job, and a worker fulfils it.' }, // or null
  idle: 'Press Play, or use the arrow keys to step',
  idleHint: 'Toggle options below to see alternate paths.',
};

const NODES = {
  client: { x: 290, y: 30,  w: 170, h: 70,  title: 'Client', sub: 'Browser' },
  api:    { x: 290, y: 150, w: 170, h: 470, title: 'API', sub: 'REST service', note: ['only service with a', 'database connection'] },
  worker: { x: 530, y: 300, w: 150, h: 80,  title: 'Worker', sub: 'background jobs' },
};

const STORES = {
  db: { x: 20, y: 110, w: 220, h: 530, color: '#4f86c6', title: 'PostgreSQL', sub: 'system of record',
        items: [['orders', 'orders'], ['stock', 'inventory']] },
  redis: { x: 960, y: 110, w: 220, h: 530, color: '#d4574c', title: 'Redis', sub: 'queue · cache',
        items: [['queue', 'jobs:pending'], ['cache', 'cache:inventory']] },
};

const EDGES = [
  { a: 'client', b: 'api',    d: 'M375 100 L375 150', label: 'HTTPS', lx: 385, ly: 129, anchor: 'start' },
  { a: 'api',    b: 'db',     d: 'M290 385 L240 385', label: 'SQL', lx: 265, ly: 374 },
  { a: 'api',    b: 'redis',  d: 'M375 620 L375 690 L1070 690 L1070 658', label: 'LPUSH · GET', lx: 722, ly: 708 },
  { a: 'worker', b: 'redis',  d: 'M680 340 L960 340', label: 'BRPOP', lx: 820, ly: 329 },
  { a: 'worker', b: 'api',    d: 'M530 340 L460 340', label: 'HTTP', lx: 495, ly: 329 },
];

const TAGS = {                                   // step categories
  control: { label: 'Control plane', color: '#c9d1d9' },
  work:    { label: 'Business logic', color: '#2dd4bf' },
};

const OPTIONS = [ { id: 'cacheHit', label: 'Cache hit' } ];   // [] for none

// helpers available here: T(from,to,kind,delay) P(node,ms) I(store,item,'r'|'w') chain([...],kind) roundTrip([...],backKind)
function buildSteps(opts) {
  const s = [];
  s.push({ group: 'Intake', tag: 'control', title: 'Customer submits the order', op: 'POST /orders',
    detail: 'The client sends the cart. Nothing is stored yet.', phases: [[T('client', 'api', 'req')]] });
  s.push({ group: 'Intake', tag: 'work', title: opts.cacheHit ? 'Inventory cache hit' : 'Inventory cache miss',
    op: 'GET cache:inventory', detail: opts.cacheHit ? 'Stock is served from the cache.' : 'No cached value, so the API reads the database.',
    items: [I('redis', 'cache', 'r')], phases: [[T('api', 'redis', 'req')], [T('redis', 'api', opts.cacheHit ? 'read' : 'req')]] });
  if (!opts.cacheHit) s.push({ group: 'Intake', tag: 'work', title: 'Read stock from the database', op: 'SELECT inventory',
    detail: 'The source of truth is queried.', items: [I('db', 'stock', 'r')], phases: roundTrip(['api', 'db']) });
  s.push({ group: 'Persist', tag: 'work', title: 'Save the order', op: 'INSERT orders',
    detail: 'The order row is the durable record.', items: [I('db', 'orders', 'w')], phases: [[T('api', 'db', 'write')]] });
  s.push({ group: 'Persist', tag: 'control', title: 'Enqueue fulfilment', op: 'LPUSH jobs:pending',
    detail: 'One message per order; the queue delivers work, it does not decide it.', items: [I('redis', 'queue', 'w')], phases: [[T('api', 'redis', 'write')]] });
  s.push({ group: 'Fulfil', tag: 'control', title: 'Worker picks up the job', op: 'BRPOP jobs:pending',
    detail: 'Workers are stateless and scale horizontally.', items: [I('redis', 'queue', 'r')], phases: [[T('redis', 'worker', 'read')]] });
  s.push({ group: 'Fulfil', tag: 'work', title: 'Worker marks the order shipped', op: 'PATCH /orders/{id}',
    detail: 'The worker goes through the API; it never opens a database connection.', items: [I('db', 'orders', 'w')],
    phases: [[T('worker', 'api', 'write')], [T('api', 'db', 'write')]] });
  return s;
}
// ═════════════════════════════════ ENGINE ═══════════════════════════════════════
const SVG_NS = 'http://www.w3.org/2000/svg', STEP_GAP_MS = 700;
const T = (from, to, kind, delay = 0) => ({ from, to, kind, delay });
const P = (node, ms) => ({ pulse: node, ms });
const I = (store, id, op) => ({ store, id, op });
const chain = (nodes, kind) => nodes.slice(1).map((n, i) => [T(nodes[i], n, kind)]);
const roundTrip = (nodes, back = 'read') => [...chain(nodes, 'req'), ...chain([...nodes].reverse(), back)];

const $ = (id) => document.getElementById(id);
const svg = $('diagram');
function el(tag, attrs = {}, parent, text) {
  const n = document.createElementNS(SVG_NS, tag);
  for (const [k, v] of Object.entries(attrs)) n.setAttribute(k, v);
  if (text != null) n.textContent = text;
  if (parent) parent.appendChild(n);
  return n;
}
document.title = CONFIG.title;
$('h-title').textContent = CONFIG.title;
$('h-sub').textContent = CONFIG.subtitle || '';
if (CONFIG.context) { $('h-context').hidden = false; $('h-context-sum').textContent = CONFIG.context.summary; $('h-context-body').textContent = CONFIG.context.text; }
svg.setAttribute('aria-label', CONFIG.title);

const edgeLayer = el('g', {}, svg), nodeLayer = el('g', {}, svg), dotLayer = el('g', {}, svg);
for (const e of EDGES) {
  e.el = el('path', { d: e.d, class: 'edge' }, edgeLayer);
  e.live = new Set();
  el('text', { x: e.lx, y: e.ly, class: 'edge-label', 'text-anchor': e.anchor || 'middle' }, edgeLayer, e.label);
}
const nodeEls = {};
for (const [id, n] of Object.entries(NODES)) {
  const g = el('g', { class: `node ${n.dashed ? 'dashed' : ''}` }, nodeLayer);
  const halo = el('rect', { x: n.x - 6, y: n.y - 6, width: n.w + 12, height: n.h + 12, rx: 14, class: 'halo', stroke: n.color || '#2dd4bf' }, g);
  el('rect', { x: n.x, y: n.y, width: n.w, height: n.h, rx: 10, class: 'box' }, g);
  const cx = n.x + n.w / 2, tall = n.h > 120, ty = tall ? n.y + 34 : n.y + n.h / 2 - 3;
  const t = el('text', { x: cx, y: ty, class: 'title', 'text-anchor': 'middle' }, g, n.title);
  if (n.color) t.style.fill = n.color;
  el('text', { x: cx, y: ty + 19, class: 'sub', 'text-anchor': 'middle' }, g, n.sub);
  (n.note || []).forEach((line, i) => el('text', { x: cx, y: n.y + n.h / 2 + 40 + i * 18, class: 'note', 'text-anchor': 'middle' }, g, line));
  nodeEls[id] = { g, halo };
}
const rowEls = {};
for (const [id, s] of Object.entries(STORES)) {
  const g = el('g', { class: 'store' }, nodeLayer), rx = s.w / 2, bottom = s.y + s.h;
  el('path', { d: `M${s.x} ${s.y} L${s.x} ${bottom} A${rx} 18 0 0 0 ${s.x + s.w} ${bottom} L${s.x + s.w} ${s.y} Z`, class: 'body', fill: s.color, 'fill-opacity': 0.1, stroke: s.color }, g);
  el('ellipse', { cx: s.x + rx, cy: s.y, rx, ry: 18, class: 'lid', fill: s.color, 'fill-opacity': 0.2, stroke: s.color }, g);
  el('text', { x: s.x + rx, y: s.y + 56, class: 'title', 'text-anchor': 'middle' }, g, s.title);
  el('text', { x: s.x + rx, y: s.y + 76, class: 'sub', 'text-anchor': 'middle' }, g, s.sub);
  s.items.forEach(([itemId, label], i) => {
    const y = s.y + 120 + i * 56, row = el('g', { class: 'row' }, g);
    el('rect', { x: s.x + 16, y, width: s.w - 32, height: 38, rx: 6 }, row);
    el('text', { x: s.x + 28, y: y + 24 }, row, label);
    const badge = el('text', { x: s.x + s.w - 24, y: y + 24, class: 'badge', 'text-anchor': 'end' }, row, '');
    rowEls[`${id}:${itemId}`] = { row, badge };
  });
  nodeEls[id] = { g, halo: null };
}

// Pausable clock (also lets a recorder drive time deterministically via performance.now)
const clock = { offset: 0, pausedAt: null,
  now() { return (this.pausedAt ?? performance.now()) - this.offset; },
  pause() { if (this.pausedAt == null) this.pausedAt = performance.now(); },
  resume() { if (this.pausedAt != null) { this.offset += performance.now() - this.pausedAt; this.pausedAt = null; } } };
const state = { steps: [], index: -1, token: 0, speed: 1, running: false, auto: false, frozen: false, opts: {} };
let transferSeq = 0;
const ease = (t) => (t < 0.5 ? 4 * t * t * t : 1 - Math.pow(-2 * t + 2, 3) / 2);
const clamp01 = (v) => Math.min(1, Math.max(0, v));
const KINDS = 'k-req k-read k-write k-llm'.split(' ');

function edgeFor(from, to) {
  for (const e of EDGES) {
    if (e.a === from && e.b === to) return { edge: e, reverse: false };
    if (e.a === to && e.b === from) return { edge: e, reverse: true };
  }
  throw new Error(`No edge between ${from} and ${to}`);
}
function edgeOn(edge, id, kind) { edge.live.add(id); edge.el.classList.remove(...KINDS); edge.el.classList.add('on', `k-${kind}`); }
function edgeOff(edge, id) { edge.live.delete(id); if (edge.live.size === 0) edge.el.classList.remove('on', ...KINDS); }
function wait(ms, token) {
  return new Promise((resolve) => {
    const start = clock.now();
    const tick = () => { if (token !== state.token || clock.now() - start >= ms) return resolve(); requestAnimationFrame(tick); };
    requestAnimationFrame(tick);
  });
}
function transfer(t, token) {
  return new Promise((resolve) => {
    const { edge, reverse } = edgeFor(t.from, t.to), path = edge.el, len = path.getTotalLength();
    const duration = (260 + len * 1.6) / state.speed, delay = t.delay / state.speed, id = ++transferSeq;
    const g = el('g', { class: `dot dot-${t.kind}`, visibility: 'hidden' }, dotLayer);
    const trail = [0.05, 0.1, 0.15].map((lag, i) => ({ lag, c: el('circle', { r: 5 - i, class: 'trail', opacity: 0.5 - i * 0.14 }, g) }));
    const head = el('circle', { r: 7, class: 'head' }, g);
    const place = (c, p) => { const pt = path.getPointAtLength(reverse ? len * (1 - p) : len * p); c.setAttribute('cx', pt.x); c.setAttribute('cy', pt.y); };
    const start = clock.now(); let began = false, arrived = false;
    const finish = () => { g.remove(); edgeOff(edge, id); if (!arrived) resolve(); };
    const tick = () => {
      if (token !== state.token) return finish();
      const elapsed = clock.now() - start - delay;
      if (elapsed < 0) return requestAnimationFrame(tick);
      if (!began) { began = true; g.setAttribute('visibility', 'visible'); edgeOn(edge, id, t.kind); }
      const p = elapsed / duration;
      place(head, ease(clamp01(p)));
      for (const { lag, c } of trail) place(c, ease(clamp01(p - lag)));
      if (p >= 1 && !arrived) { arrived = true; resolve(); }
      if (p >= 1.15) return finish();
      requestAnimationFrame(tick);
    };
    requestAnimationFrame(tick);
  });
}
async function pulse(nodeId, ms, token) {
  const { halo } = nodeEls[nodeId];
  halo.classList.add('pulsing'); await wait(ms / state.speed, token); halo.classList.remove('pulsing');
}
function setActiveNodes(ids) { for (const [id, { g }] of Object.entries(nodeEls)) g.classList.toggle('active', ids.has(id)); }
async function runPhase(phase, token) {
  if (phase.pulse) { setActiveNodes(new Set([phase.pulse])); await pulse(phase.pulse, phase.ms, token); return; }
  setActiveNodes(new Set(phase.flatMap((t) => [t.from, t.to])));
  await Promise.all(phase.map((t) => transfer(t, token)));
}
function clearTransient() {
  dotLayer.replaceChildren();
  for (const e of EDGES) { e.live.clear(); e.el.classList.remove('on', ...KINDS); }
  for (const { halo } of Object.values(nodeEls)) halo?.classList.remove('pulsing');
  setActiveNodes(new Set());
}

const ui = { list: $('step-list'), count: $('cap-count'), tag: $('cap-tag'), title: $('cap-title'), op: $('cap-op'), detail: $('cap-detail'),
  items: $('cap-items'), play: $('btn-play'), prev: $('btn-prev'), next: $('btn-next'), restart: $('btn-restart'), speed: $('speed') };
let stepButtons = [];
function renderList() {
  ui.list.replaceChildren(); stepButtons = []; let group = null;
  state.steps.forEach((step, i) => {
    if (step.group !== group) { group = step.group; const h = document.createElement('li'); h.className = 'group-head'; h.textContent = group; ui.list.appendChild(h); }
    const li = document.createElement('li'), btn = document.createElement('button');
    btn.type = 'button'; btn.className = 'step-btn';
    btn.innerHTML = '<span class="num"></span><span class="kdot"></span><span></span>';
    btn.children[0].textContent = i + 1; btn.children[1].style.background = TAGS[step.tag].color; btn.children[2].textContent = step.title;
    btn.addEventListener('click', () => { btn.blur(); runFrom(i, false); });
    li.appendChild(btn); ui.list.appendChild(li); stepButtons.push(btn);
  });
}
function renderCaption() {
  const step = state.steps[state.index];
  stepButtons.forEach((b, i) => { b.classList.toggle('current', i === state.index); b.classList.toggle('done', i < state.index); });
  if (!step) {
    ui.count.textContent = 'Ready'; ui.tag.hidden = true; ui.title.textContent = CONFIG.idle || 'Press Play';
    ui.op.hidden = true; ui.detail.textContent = CONFIG.idleHint || ''; ui.items.replaceChildren(); return;
  }
  const tag = TAGS[step.tag];
  ui.count.textContent = `Step ${state.index + 1} of ${state.steps.length}`;
  ui.tag.hidden = false; ui.tag.textContent = tag.label; ui.tag.style.color = tag.color; ui.tag.style.borderColor = tag.color + '66';
  ui.title.textContent = step.title; ui.op.hidden = false; ui.op.textContent = step.op; ui.detail.textContent = step.detail;
  ui.items.replaceChildren();
  for (const it of step.items || []) {
    const chip = document.createElement('span'); chip.className = `chip chip-${it.op}`;
    const label = STORES[it.store].items.find(([id]) => id === it.id)[1];
    chip.textContent = `${it.op === 'w' ? 'write' : 'read'} · ${STORES[it.store].title} · ${label}`; ui.items.appendChild(chip);
  }
  stepButtons[state.index]?.scrollIntoView({ block: 'nearest' });
}
function applyRows() {
  const done = new Map(), current = new Map();
  const addOp = (map, it) => { const k = `${it.store}:${it.id}`; if (!map.has(k)) map.set(k, new Set()); map.get(k).add(it.op); };
  for (let i = 0; i < state.index; i++) (state.steps[i].items || []).forEach((it) => addOp(done, it));
  (state.steps[state.index]?.items || []).forEach((it) => addOp(current, it));
  for (const [key, { row, badge }] of Object.entries(rowEls)) {
    row.classList.remove('touched', 'active-r', 'active-w', 'active-rw');
    const all = new Set([...(done.get(key) || []), ...(current.get(key) || [])]);
    badge.textContent = ['r', 'w'].filter((o) => all.has(o)).join(' ').toUpperCase();
    if (done.has(key)) row.classList.add('touched');
    const cur = current.get(key);
    if (cur) row.classList.add(cur.size > 1 ? 'active-rw' : `active-${[...cur][0]}`);
  }
}
function updateControls() {
  const last = state.steps.length - 1; let label = 'Play';
  if (state.running && state.frozen) label = 'Resume';
  else if (state.running && state.auto) label = 'Pause';
  else if (!state.running && state.index >= last) label = 'Replay';
  ui.play.textContent = label; ui.prev.disabled = state.index <= 0;
}
function setFrozen(on) { state.frozen = on; document.body.classList.toggle('frozen', on); }
async function runStep(k, token) {
  state.index = k; renderCaption(); applyRows(); updateControls();
  for (const phase of state.steps[k].phases) { if (token !== state.token) return; await runPhase(phase, token); }
}
async function runFrom(start, auto) {
  const token = ++state.token;
  clock.resume(); setFrozen(false); clearTransient();
  state.running = true; state.auto = auto; updateControls();
  for (let k = start; k < state.steps.length; k++) {
    await runStep(k, token); if (token !== state.token) return;
    if (!state.auto || k === state.steps.length - 1) break;
    await wait(STEP_GAP_MS / state.speed, token); if (token !== state.token) return;
  }
  state.running = false; state.auto = false; setActiveNodes(new Set()); updateControls();
}
function togglePlay() {
  if (state.running) {
    if (state.frozen) { clock.resume(); setFrozen(false); state.auto = true; }
    else if (state.auto) { clock.pause(); setFrozen(true); }
    else state.auto = true;
    updateControls(); return;
  }
  runFrom(state.index >= state.steps.length - 1 ? 0 : state.index + 1, true);
}
const next = () => runFrom(Math.min(state.index + 1, state.steps.length - 1), false);
const prev = () => runFrom(Math.max(state.index - 1, 0), false);
const restart = () => runFrom(0, true);
function rebuild() {
  state.token++; clock.resume(); setFrozen(false); clearTransient();
  state.running = false; state.auto = false; state.index = -1;
  state.steps = buildSteps(state.opts); renderList(); renderCaption(); applyRows(); updateControls();
}
for (const o of OPTIONS) {
  state.opts[o.id] = false;
  const label = document.createElement('label'); label.className = 'field check';
  const input = document.createElement('input'); input.type = 'checkbox';
  input.addEventListener('change', () => { state.opts[o.id] = input.checked; rebuild(); });
  label.append(input, ' ' + o.label); $('options').appendChild(label);
}
const onClick = (btn, fn) => btn.addEventListener('click', () => { btn.blur(); fn(); });
onClick(ui.play, togglePlay); onClick(ui.next, next); onClick(ui.prev, prev); onClick(ui.restart, restart);
ui.speed.addEventListener('change', () => { state.speed = Number(ui.speed.value); });
document.addEventListener('keydown', (e) => {
  if (['INPUT', 'SELECT', 'BUTTON', 'TEXTAREA'].includes(e.target.tagName)) return;
  if (e.key === ' ') { e.preventDefault(); togglePlay(); }
  else if (e.key === 'ArrowRight') { e.preventDefault(); next(); }
  else if (e.key === 'ArrowLeft') { e.preventDefault(); prev(); }
  else if (e.key === 'r' || e.key === 'R') restart();
});
rebuild();
</script>
</body>
</html>
```

## Recording the GIF

Requirements: Node 18+. Everything else installs in a scratch folder. The recorder replaces `requestAnimationFrame` and `performance.now` with a virtual clock and advances it one frame at a time, so output is deterministic and independent of machine speed. It also steps CSS animations (the pulse rings) in sync.

```bash
mkdir -p /tmp/dfd-rec && cd /tmp/dfd-rec
npm init -y >/dev/null && npm i puppeteer ffmpeg-static   # puppeteer downloads its own Chrome
# if the Chrome download is blocked, set CHROME_PATH to an installed Chrome/Chromium binary
```

Save as `/tmp/dfd-rec/rec.mjs`:

```js
// node rec.mjs <data-flow.html> <out.gif> [width=1600] [height=900] [fps=12.5] [optionIndex,optionIndex...]
import puppeteer from 'puppeteer';
import ffmpeg from 'ffmpeg-static';
import { execFileSync } from 'child_process';
import fs from 'fs'; import os from 'os'; import path from 'path';

const [html, out, w = 1600, h = 900, fps = 12.5, opts = ''] = process.argv.slice(2);
if (!html || !out) { console.error('usage: node rec.mjs data-flow.html out.gif [w h fps optionIdx,...]'); process.exit(1); }
const frameMs = 1000 / Number(fps);
const dir = fs.mkdtempSync(path.join(os.tmpdir(), 'dfd-'));
const b = await puppeteer.launch({ headless: 'new', args: ['--no-sandbox'], executablePath: process.env.CHROME_PATH || undefined });
const p = await b.newPage();
await p.setViewport({ width: Number(w), height: Number(h) });
await p.evaluateOnNewDocument(() => {
  let now = 1000, q = [];
  performance.now = () => now;
  window.requestAnimationFrame = (cb) => { q.push(cb); return q.length; };
  window.__adv = (dt) => { now += dt; const c = q; q = []; c.forEach((f) => f(now)); document.getAnimations().forEach((a) => { try { a.currentTime = now; } catch {} }); };
});
await p.goto('file://' + path.resolve(html));
for (const i of opts.split(',').filter(Boolean)) await p.evaluate((n) => document.querySelectorAll('#options input')[n].click(), Number(i)); // toggle scenario options
await p.click('#btn-play');
let i = 0;
for (; i < 6000; i++) {
  await p.evaluate((ms) => window.__adv(ms), frameMs);
  await p.screenshot({ path: path.join(dir, `f${String(i).padStart(5, '0')}.png`) });
  if (i > 20 && (await p.$eval('#btn-play', (e) => e.textContent)) === 'Replay') break;
}
for (let k = 0; k < 12; k++, i++) await p.screenshot({ path: path.join(dir, `f${String(i + 1).padStart(5, '0')}.png`) }); // hold last frame
await b.close();
execFileSync(ffmpeg, ['-y', '-loglevel', 'error', '-framerate', String(fps), '-i', path.join(dir, 'f%05d.png'),
  '-vf', 'split[a][b];[a]palettegen=max_colors=128[p];[b][p]paletteuse=dither=none', path.resolve(out)]);
fs.rmSync(dir, { recursive: true, force: true });
console.log(`wrote ${out} (${i} frames)`);
```

Run: `node rec.mjs /abs/path/data-flow.html /abs/path/data-flow.gif`. To record the cache-hit variant, pass option indexes as the last argument (for example `node rec.mjs a.html b.gif 1600 900 12.5 0`).

A full run is about a minute of animation, roughly 700 frames, and the GIF is about 1 MB. Afterwards extract a mid-run frame to verify it:

```bash
node_modules/ffmpeg-static/ffmpeg -y -ss 5 -i /abs/path/out.gif -frames:v 1 check.png   # run from /tmp/dfd-rec
```

Then read `check.png` and look for clipped labels, overlapping boxes, or arrows crossing nodes. Fix the `CONFIG` and re-record if needed.

## Checklist before sharing

- [ ] Every arrow direction matches who actually initiates the call.
- [ ] No node is connected to something it doesn't talk to.
- [ ] Every `T(from, to)` pair has an edge, and every store item in `items` exists in `STORES`.
- [ ] Every `tag` used by a step exists in `TAGS`.
- [ ] `op` text is the real call or command; `detail` is accurate against the code or docs.
- [ ] Each `OPTIONS` toggle produces a sensible alternate path (the page rebuilds on toggle).
- [ ] A GIF frame spot-check shows no clipped labels.
