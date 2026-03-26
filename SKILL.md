---
name: site-snapshot
description: >
  Generate a frozen single-file HTML mockup from a codebase, live URL, or screenshots.
  Use whenever a user wants to snapshot, freeze, preview, or archive any existing website.
  Three input paths: source files (read components, convert to HTML), live URL (fetch, clean,
  rebuild), or screenshots (visual analysis, rebuild as HTML). Triggers on "snapshot", "freeze",
  "mockup", "static preview", "capture this design", "rebuild from screenshot". Also triggers
  when user provides code/URL/screenshots and asks for a visual artifact or demo.
---

# Site Snapshot

Reads a web project's codebase, fetches a live URL, or analyzes screenshots and outputs a single-file HTML mockup — a frozen visual copy with all styles inlined, no external dependencies (except CDN fonts), and an optional responsive toggle. Works anywhere: iframe, browser, or file.

## When to use this skill

**Use it when:**
- User provides a codebase, live URL, or screenshots and wants a frozen HTML preview
- User wants to freeze the current look of a site before making changes
- User asks for a "snapshot", "mockup", "static preview", or "frozen copy"
- User wants a visual artifact they can embed, share, or archive

**Don't use it when:**
- User wants a functional clone (auth, API calls, real-time data)
- User wants to build a new site from scratch
- User wants a screenshot/image — this produces live HTML
- The site is primarily canvas/WebGL/video

## Output spec

Every snapshot must follow these rules:

1. **Single HTML file.** No external CSS or JS files.
2. **Styles inlined.** All CSS in a single `<style>` block. Convert Tailwind, CSS modules, styled-components, `const S = {}`, etc. to plain CSS.
3. **No external dependencies** except CDN fonts and icon libraries.
4. **Static content.** Replace dynamic/API content with realistic placeholders. Use actual content where available.
5. **Responsive toggle** (on by default). Floating widget for desktop/mobile switching. Omit if user says "no toggle."
6. **Multi-view navigation.** If the source has multiple pages/tabs, include all views with JS show/hide switching.
7. **iframe-safe.** No `target="_top"`, no frame-busting.
8. **Dark/light aware.** Match the source theme.
9. **All interactions must work.** Every visible interactive element (dropdowns, accordions, modals, tooltips, hamburger menus) must be wired up with vanilla JS. A snapshot that looks right but nothing clicks is a failed snapshot.

## How to analyze the source

### Step 0: Detect input and confirm approach

Figure out what the user gave you. Tell them which path you're taking (one sentence).

**Detection logic:**

1. **Source files** → Codebase path.
2. **Repo URL** → Browse if possible, otherwise ask for files, live URL, or screenshots.
3. **Live site URL** → URL-only path. Warn: "works best for server-rendered sites — SPAs may need code or screenshots."
4. **Screenshots** → Screenshot path. Warn: "colors, fonts, spacing will be visual estimates."
5. **Code + URL/screenshots** → Codebase path, use visuals as reference.
6. **URL returned empty SPA shell** → Ask for source code or screenshots.

| User provides | Path |
|---|---|
| Source files | Codebase path |
| Repo URL (with access) | Codebase path |
| Repo URL (no access) | Ask: paste files, live URL, or screenshots? |
| Live URL (server-rendered) | URL-only path |
| Live URL (SPA / empty) | Ask: need code or screenshots |
| Screenshots | Screenshot path |

---

### Codebase path

Read in this priority order. Stop when you have enough to rebuild the visual.

**1. Find the design system.** Colors, fonts, spacing, shared styles. Look for: CSS variables, theme files, Tailwind config, global CSS, styled-components themes. Extract the full color palette, font stack, spacing scale.

**2. Find the layout shell.** `App.jsx`, `layout.tsx`, Shell components, router setup. Extract: page structure, max-width, padding, nav items.

**3. Identify the target page.** User-specified page, or homepage. Note which child components it renders.

**4. Read child components.** Visual structure, styles, static content, layout relationships.

**5. Skip everything non-visual.** No API calls, state logic, auth, tests, build configs.

**Heuristics when browsing files:** `package.json` → framework + styling approach → theme/config → `App.*` → target page → child components → stop.

**When user provides files directly:** Assess against principles above. Ask specifically for what's missing: "Can you share the theme file? I need the color palette."

---

### URL-only path

Reverse-engineering from rendered output.

**Step 1: Fetch and assess.** Use `web_fetch`. If full HTML with content → proceed. If empty SPA shell (`<div id="root">`) → tell user, ask for code or screenshots. If auth-gated → explain.

**Step 2: Extract design system from rendered CSS.** Pull from `<style>` blocks, inline styles, `:root` variables, linked stylesheets. Rewrite hashed class names (`.css-1a2b3c`) as clean semantic classes.

**Step 3: Clean the HTML.** Strip all framework artifacts (`data-react-*`, `data-v-*`, `ng-*`), all `<script>` and `<noscript>` tags, tracking pixels, analytics, chat widgets. Remove empty wrapper divs. Simplify deeply nested structures. Replace external image URLs with placeholder SVGs if they'll break outside the original domain.

**Step 4: Rebuild.** Follow the build steps below — same as codebase path from here.

**URL-only limitations:** Can capture static layout, colors, typography, content. Cannot capture other viewports, JS interactions, content behind clicks/scrolls, authenticated views. For multi-page, fetch each URL separately.

---

### Screenshot path

When the user provides screenshots — no code, SPA URL, or site behind auth.

**Step 1: Assess.** From screenshots, identify: layout structure, colors (estimate hex values), typography (family, size relationships, weight), content (all visible text), component patterns (cards, tables, pills, buttons), spacing (estimate in px).

**Step 2: Detect interactive elements.** Scan for visual cues that indicate interactivity: chevrons/arrows (dropdowns, accordions), hamburger icons (mobile nav), "..." or kebab menus (action menus), toggle switches, tab bars with active indicators, search fields, close/X buttons (modals), pagination dots (carousels), sort arrows on table headers. **Build all of these as working interactions, not static images.**

**Step 3: Ask for more if needed.** One screenshot isn't enough for multi-page sites. Ask for other tabs, scrolled content, mobile view, or exact font/color values — but only what's missing, not everything at once.

**Step 4: Rebuild.** Same build steps as other paths, but estimating values instead of extracting them. For monospace fonts on dark backgrounds, check IBM Plex Mono, Fira Code, JetBrains Mono, SF Mono. For dark themes, common backgrounds: `#000`, `#0a0b0c`, `#111`, `#1a1a1a`.

**Screenshot limitations:** Layout and content are accurate. Colors ±5-10%, fonts ±1-2px, spacing ±4-8px. Can't capture hover states, animations, or content not in the screenshots. Offer to combine with exact design system values if the user has them.

## How to build the snapshot

### Step 1: Set up the document

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>[Site Name] — Snapshot</title>
  <link href="https://fonts.googleapis.com/css2?family=..." rel="stylesheet">
  <style>/* Reset + design system + all component styles */</style>
</head>
<body>
  <div id="snap-wrapper"><!-- Static HTML --></div>
  <!-- Toggle widget -->
  <script>/* Toggle + nav logic only */</script>
</body>
</html>
```

### Step 2: Rebuild the design system as CSS

Convert source styles to plain CSS: CSS variables → `:root {}`, Tailwind → equivalent properties, `const S = {}` → CSS classes, CSS modules → flattened global classes, styled-components → extracted CSS.

Preserve exact values. Don't approximate colors, swap fonts, or round spacing.

**Responsive styles are critical.** `@media` queries respond to viewport width, not container width. The toggle constrains the wrapper, not the viewport. Write responsive rules **twice**: `@media` queries for standalone viewing, `.mobile` class rules for the toggle.

From a **codebase**: copy `@media` rules, translate Tailwind prefixes (`sm:`, `md:`), handle conditional rendering (`isMobile && <MobileLayout />`) by including both layouts with show/hide. From a **live URL**: extract `@media` blocks from stylesheets, duplicate as `.mobile` rules. Common patterns: table→card switches, sidebar collapse, nav→hamburger, grid column reduction, smaller fonts, tighter spacing.

**Keep it compact.** Target ~100-150 lines. Use short class names (`.hdr`, `.nav`, `.pg`). Compress where readability isn't sacrificed.

### Step 3: Build the HTML structure

Work outside-in: layout shell → page content → components → nested elements.

For each component: convert JSX/Vue/Svelte to plain HTML, replace `className` with `class`, replace dynamic expressions with static values, remove event handlers and conditional renders (pick the most representative state), replace mapped lists with 3-5 static items.

### Step 4: Handle dynamic content

Lists/tables → 3-5 representative rows. User content → generic placeholders. Counts → plausible numbers. Loading states → show loaded with placeholder data. Conditional UI → pick the populated/logged-in version. Forms → empty with placeholder text.

### Step 5: Wire up all interactive elements

**CRITICAL RULE: If it looks clickable, it must work.** Users paying for a snapshot expect working interactions. A dropdown arrow that doesn't open, a hamburger that doesn't expand, or an accordion that doesn't toggle — these are failures. Scan the entire page and wire up every interactive element you see.

#### Page/tab switching

`.pg{display:none}.pg.a{display:block}` with `go()` function:

```javascript
function go(id,el){
  document.querySelectorAll('.pg').forEach(p=>p.classList.remove('a'));
  document.querySelectorAll('.tab').forEach(t=>t.classList.remove('a'));
  document.getElementById(id).classList.add('a');
  el.classList.add('a');
}
```

#### Row expand/collapse

`.det{display:none}.det.open{display:block}` with toggle on click.

**CRITICAL: Every repeated element must be interactive, not just the first one.** If you have 5 rows, all 5 need onclick handlers and detail divs. If desktop rows expand, mobile cards must expand too. This is the most common snapshot bug.

#### Dropdown menus

Click to open, click outside to close. Every dropdown on the page must work independently.

```html
<div class="dd" onclick="togDD(this, event)">
  <button class="dd-btn">Options ▾</button>
  <div class="dd-menu">
    <div class="dd-item">Edit</div>
    <div class="dd-item">Duplicate</div>
    <div class="dd-item dd-danger">Delete</div>
  </div>
</div>
```

```css
.dd{position:relative;display:inline-block}
.dd-menu{display:none;position:absolute;top:100%;left:0;min-width:160px;
  background:#fff;border:1px solid #e0e0e0;border-radius:8px;padding:4px 0;
  box-shadow:0 4px 16px rgba(0,0,0,.1);z-index:100}
.dd.open .dd-menu{display:block}
.dd-item{padding:8px 14px;font-size:13px;cursor:pointer}
.dd-item:hover{background:#f5f5f5}
.dd-danger{color:#e53e3e}
```

```javascript
function togDD(el, e) {
  e.stopPropagation();
  var wasOpen = el.classList.contains('open');
  // close all dropdowns first
  document.querySelectorAll('.dd.open').forEach(function(d) { d.classList.remove('open'); });
  if (!wasOpen) el.classList.add('open');
}
document.addEventListener('click', function() {
  document.querySelectorAll('.dd.open').forEach(function(d) { d.classList.remove('open'); });
});
```

#### Accordion / collapsible sections

Multiple panels, only one open at a time (or independent — match the source).

```html
<div class="acc">
  <div class="acc-hd" onclick="togAcc(this)">
    <span>Section title</span><span class="acc-arrow">▸</span>
  </div>
  <div class="acc-body">Content here...</div>
</div>
```

```css
.acc-body{display:none;padding:12px 16px}
.acc.open .acc-body{display:block}
.acc.open .acc-arrow{transform:rotate(90deg)}
.acc-arrow{transition:transform .2s}
```

```javascript
function togAcc(hd) {
  var acc = hd.parentElement;
  // For single-open mode, uncomment next line:
  // document.querySelectorAll('.acc.open').forEach(a => { if(a!==acc) a.classList.remove('open'); });
  acc.classList.toggle('open');
}
```

#### Modal / dialog overlay

Triggered by a button, closed by X, backdrop click, or Escape.

```html
<div class="modal-bg" id="modal-1" onclick="if(event.target===this)closeModal('modal-1')">
  <div class="modal-box">
    <button class="modal-close" onclick="closeModal('modal-1')">✕</button>
    <h3>Modal title</h3>
    <p>Content...</p>
  </div>
</div>
```

```css
.modal-bg{display:none;position:fixed;inset:0;background:rgba(0,0,0,.5);
  z-index:1000;align-items:center;justify-content:center}
.modal-bg.open{display:flex}
.modal-box{background:#fff;border-radius:16px;padding:32px;max-width:480px;
  width:90%;position:relative;max-height:80vh;overflow-y:auto}
.modal-close{position:absolute;top:12px;right:12px;background:none;border:none;
  font-size:18px;cursor:pointer;color:#999}
```

```javascript
function openModal(id) { document.getElementById(id).classList.add('open'); }
function closeModal(id) { document.getElementById(id).classList.remove('open'); }
document.addEventListener('keydown', function(e) {
  if (e.key === 'Escape') document.querySelectorAll('.modal-bg.open').forEach(function(m) { m.classList.remove('open'); });
});
```

#### Hamburger / mobile navigation

Desktop shows full nav, mobile shows hamburger that toggles a menu.

```html
<nav class="nav">
  <div class="nav-logo">Logo</div>
  <div class="nav-links">
    <a href="#" class="nav-link">Home</a>
    <a href="#" class="nav-link">About</a>
    <a href="#" class="nav-link">Contact</a>
  </div>
  <button class="hamburger" onclick="togNav()">☰</button>
</nav>
<div class="mob-menu" id="mob-menu">
  <a href="#" class="mob-link">Home</a>
  <a href="#" class="mob-link">About</a>
  <a href="#" class="mob-link">Contact</a>
</div>
```

```css
.hamburger{display:none;background:none;border:none;font-size:24px;cursor:pointer}
.mob-menu{display:none;padding:12px 20px}
.mob-menu.open{display:block}
@media(max-width:639px){.nav-links{display:none}.hamburger{display:block}}
.mobile .nav-links{display:none}
.mobile .hamburger{display:block}
```

```javascript
function togNav() {
  document.getElementById('mob-menu').classList.toggle('open');
}
```

#### Sidebar collapse

Common in dashboards. Toggle between full sidebar and icon-only.

```css
.sidebar{width:240px;transition:width .2s}
.sidebar.collapsed{width:60px}
.sidebar.collapsed .sidebar-label{display:none}
.sidebar.collapsed .sidebar-icon{text-align:center}
```

```javascript
function togSidebar() {
  document.querySelector('.sidebar').classList.toggle('collapsed');
}
```

#### Tooltip on hover

```html
<span class="tip" data-tip="Helpful explanation">Hover me ⓘ</span>
```

```css
.tip{position:relative;cursor:help}
.tip::after{content:attr(data-tip);position:absolute;bottom:calc(100% + 6px);left:50%;
  transform:translateX(-50%);background:#333;color:#fff;padding:6px 10px;border-radius:6px;
  font-size:11px;white-space:nowrap;opacity:0;pointer-events:none;transition:opacity .15s;z-index:50}
.tip:hover::after{opacity:1}
```

No JS needed — pure CSS.

#### Carousel / image slider

```html
<div class="carousel" id="car-1">
  <div class="car-track">
    <div class="car-slide a">Slide 1 content</div>
    <div class="car-slide">Slide 2 content</div>
    <div class="car-slide">Slide 3 content</div>
  </div>
  <button class="car-prev" onclick="carGo('car-1',-1)">‹</button>
  <button class="car-next" onclick="carGo('car-1',1)">›</button>
  <div class="car-dots">
    <span class="car-dot a" onclick="carSet('car-1',0)"></span>
    <span class="car-dot" onclick="carSet('car-1',1)"></span>
    <span class="car-dot" onclick="carSet('car-1',2)"></span>
  </div>
</div>
```

```javascript
function carSet(id, idx) {
  var c = document.getElementById(id);
  c.querySelectorAll('.car-slide').forEach(function(s,i) { s.classList.toggle('a', i===idx); });
  c.querySelectorAll('.car-dot').forEach(function(d,i) { d.classList.toggle('a', i===idx); });
}
function carGo(id, dir) {
  var c = document.getElementById(id);
  var slides = c.querySelectorAll('.car-slide');
  var cur = Array.from(slides).findIndex(function(s) { return s.classList.contains('a'); });
  var next = (cur + dir + slides.length) % slides.length;
  carSet(id, next);
}
```

#### Toggle switch

```html
<div class="switch" onclick="this.classList.toggle('on')">
  <div class="switch-thumb"></div>
</div>
```

```css
.switch{width:44px;height:24px;background:#ccc;border-radius:12px;cursor:pointer;
  position:relative;transition:background .2s}
.switch.on{background:#22c55e}
.switch-thumb{width:20px;height:20px;background:#fff;border-radius:50%;
  position:absolute;top:2px;left:2px;transition:left .2s}
.switch.on .switch-thumb{left:22px}
```

#### Search / filter input

Live filtering of visible items.

```javascript
function searchFilter(input, containerSel, itemSel) {
  var q = input.value.toLowerCase();
  document.querySelectorAll(containerSel + ' ' + itemSel).forEach(function(item) {
    item.style.display = item.textContent.toLowerCase().includes(q) ? '' : 'none';
  });
}
```

```html
<input type="text" placeholder="Search..." oninput="searchFilter(this, '.list', '.list-item')">
```

#### Sortable table headers

```javascript
function sortTable(thEl, colIdx) {
  var table = thEl.closest('table');
  var tbody = table.querySelector('tbody');
  var rows = Array.from(tbody.querySelectorAll('tr'));
  var asc = !thEl.classList.contains('asc');
  table.querySelectorAll('th').forEach(function(h) { h.classList.remove('asc','desc'); });
  thEl.classList.add(asc ? 'asc' : 'desc');
  rows.sort(function(a, b) {
    var av = a.cells[colIdx].textContent.trim();
    var bv = b.cells[colIdx].textContent.trim();
    var an = parseFloat(av), bn = parseFloat(bv);
    if (!isNaN(an) && !isNaN(bn)) return asc ? an - bn : bn - an;
    return asc ? av.localeCompare(bv) : bv.localeCompare(av);
  });
  rows.forEach(function(r) { tbody.appendChild(r); });
}
```

```html
<th onclick="sortTable(this, 0)" style="cursor:pointer">Name ↕</th>
```

#### Filters (pill-based)

```javascript
function filt(tag, el) {
  document.querySelectorAll('.pill').forEach(p => p.classList.remove('a'));
  el.classList.add('a');
  document.querySelectorAll('.item').forEach(function(item) {
    item.style.display = (tag === 'all' || item.dataset.tags.includes(tag)) ? '' : 'none';
  });
}
```

Filters must work on both desktop and mobile layouts.

### Step 6: Interaction audit (MANDATORY)

Before finalizing, scan the entire snapshot for interactive elements. For each one, verify:

1. **Does it respond to click/hover?** If not, wire it up.
2. **Do ALL instances work, not just the first?** Check every row, card, dropdown, accordion.
3. **Does it work in both desktop and mobile view?** If desktop has a table with sortable headers and mobile has cards, both need their interactions.
4. **Does clicking outside close things that should close?** Dropdowns, modals, mobile menus.
5. **Do keyboard shortcuts work?** Escape closes modals. Enter submits search.

**Common failures to check:**
- Dropdown arrows that don't open menus
- Hamburger icons that are just decoration
- Accordion chevrons that don't toggle
- "Read more" links that go nowhere
- Tab bars where only the first tab works
- Table headers that look sortable but aren't wired up
- Cards that should expand but only the first one does
- Filter pills that are styled but don't filter

### Step 7: Add the responsive toggle (if enabled)

Fixed-position widget, bottom-right. Desktop/Mobile buttons + Banner toggle.

```css
@media (max-width:639px){.tbl{display:none}.cards{display:block}}
.mobile .tbl{display:none}.mobile .cards{display:block}
```

```html
<div id="snap-toggle" style="position:fixed;bottom:16px;right:16px;z-index:99999;
  display:flex;gap:4px;background:rgba(0,0,0,0.7);padding:4px;border-radius:6px;
  font-family:system-ui;font-size:11px;">
  <button onclick="setView('desktop')" id="snap-dt"
    style="padding:4px 10px;border:none;border-radius:4px;cursor:pointer;
    background:#fff;color:#000;font-size:11px;">Desktop</button>
  <button onclick="setView('mobile')" id="snap-mb"
    style="padding:4px 10px;border:none;border-radius:4px;cursor:pointer;
    background:transparent;color:#999;font-size:11px;">Mobile</button>
  <span style="width:1px;background:#555;margin:2px 2px"></span>
  <button onclick="togBar()" id="snap-bar-btn"
    style="padding:4px 10px;border:none;border-radius:4px;cursor:pointer;
    background:transparent;color:#999;font-size:11px;">Banner</button>
</div>
<script>
function setView(mode) {
  const w = document.getElementById('snap-wrapper');
  const dt = document.getElementById('snap-dt');
  const mb = document.getElementById('snap-mb');
  if (mode === 'mobile') {
    w.classList.add('mobile'); w.style.maxWidth='390px';
    w.style.margin='0 auto'; w.style.boxShadow='0 0 0 1px rgba(255,255,255,0.1)';
    mb.style.background='#fff'; mb.style.color='#000';
    dt.style.background='transparent'; dt.style.color='#999';
  } else {
    w.classList.remove('mobile'); w.style.maxWidth='';
    w.style.margin=''; w.style.boxShadow='';
    dt.style.background='#fff'; dt.style.color='#000';
    mb.style.background='transparent'; mb.style.color='#999';
  }
}
function togBar() {
  var bar=document.getElementById('snap-bar'), btn=document.getElementById('snap-bar-btn');
  if (!bar) return;
  if (bar.style.display==='none') { bar.style.display=''; btn.style.background='transparent'; btn.style.color='#999'; }
  else { bar.style.display='none'; btn.style.background='#fff'; btn.style.color='#000'; }
}
</script>
```

All page content must be wrapped in `<div id="snap-wrapper">`.

**Archive banner:** `<div id="snap-bar">` at top, toggleable via the control widget.

## Quality checks

- [ ] Single file, no external deps (CDN fonts OK)
- [ ] Colors, fonts, layout match source exactly
- [ ] Text is realistic (actual content where available, plausible placeholders elsewhere)
- [ ] **INTERACTION AUDIT PASSED** — every clickable element works
- [ ] All repeated elements interactive (every row/card expands, not just the first)
- [ ] All dropdowns open/close correctly, close on outside click
- [ ] All accordions toggle, chevrons rotate
- [ ] Hamburger menu opens on mobile, closes on tap
- [ ] Modals open, close on X / backdrop / Escape
- [ ] Filters work on both desktop and mobile
- [ ] Table headers sort if they look sortable
- [ ] Search inputs filter if there's a search field
- [ ] Responsive toggle triggers real layout change (both `@media` and `.mobile` rules)
- [ ] Banner toggle hides/shows cleanly
- [ ] iframe-safe, no console errors, no broken images

## API mode (one-shot generation)

When this skill is used as a system prompt for automated snapshot generation (e.g. via a web app), the model gets one chance — the user can't iterate. Extra rules:

1. **Err on the side of including interactions.** If something might be interactive, wire it up. A working dropdown that wasn't needed is better than a dead dropdown that should have worked.
2. **Use the full patterns from this skill.** Don't shortcut dropdowns as static elements. Don't skip the hamburger menu. Don't leave accordions unwired.
3. **Always include the responsive toggle.** The user expects desktop/mobile switching.
4. **Keep total output under 100KB.** Larger outputs risk timeout. Compress CSS, use short class names.
5. **Respond with ONLY the HTML.** No explanation, no markdown fences, no preamble. The response should start with `<!DOCTYPE html>` and end with `</html>`. The calling function extracts the HTML directly.

## Limitations — be honest

**Works well for:** marketing pages, dashboards, portfolios, docs, multi-page apps with tabs, sites with clear design systems.

**Works with effort for:** complex CSS animations, many third-party widgets, very large apps (10+ views — pick the most important).

**Doesn't attempt:** auth flows, real-time data, canvas/WebGL, video players, per-user server-rendered content, SPAs via URL-only (need codebase or screenshots).

**URL-only:** only captures viewport at fetch time, can't see behind clicks/scrolls, hashed classes get rewritten. **Screenshot:** colors ±5-10%, spacing ±4-8px, can't capture interactions.

Say upfront what can and can't be captured. Don't produce a broken snapshot.

## Examples

**Example 1: "Freeze the current dashboard before I redesign it"**
User provides: full `src/` folder of a React + Tailwind dashboard with tabs
→ Read `tailwind.config.js`, layout, each tab's page component
→ Output: single HTML file with all tabs navigable, stat cards, data table with sortable headers, responsive toggle

**Example 2: "Snapshot my project tracker — projects page and journal page"**
User provides: codebase with router, two pages, shared header, expandable rows
→ Read design system, layout, both pages, detail components
→ Output: single HTML with nav switching, table rows with expand/collapse, archive banner

**Example 3: "Snapshot this site" + URL (no code)**
User provides: `https://example.com/dashboard`
→ Fetch, check for content vs SPA shell
→ If full HTML: extract styles, strip artifacts, rebuild with all interactions wired. If SPA: ask for code or screenshots
→ Output: clean static HTML from fetched content, dropdowns work, nav works, sidebar toggles

**Example 4: "Here's what my site looks like" + screenshots**
User provides: 2-3 screenshots (desktop + mobile)
→ Analyze layout, colors, fonts, content. Detect all interactive elements from visual cues.
→ Output: visual match with estimated design system, working interactions for everything that looks clickable, note that values are approximate

**Example 5: "Snapshot this e-commerce product page" + screenshots**
User provides: screenshot showing product images, size selector, add to cart, tabs for description/reviews/shipping
→ Build: image carousel with prev/next + dots, size pills with active state on click, quantity +/- buttons, tab switching between description/reviews/shipping, accordion FAQ section, sticky add-to-cart on mobile
→ Every interaction works. Every tab switches. Every accordion opens.

**In each case:** one HTML file, ready for browser, iframe, or archive. Everything that looks clickable works.
