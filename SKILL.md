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

**Step 2: Ask for more if needed.** One screenshot isn't enough for multi-page sites. Ask for other tabs, scrolled content, mobile view, or exact font/color values — but only what's missing, not everything at once.

**Step 3: Rebuild.** Same build steps as other paths, but estimating values instead of extracting them. For monospace fonts on dark backgrounds, check IBM Plex Mono, Fira Code, JetBrains Mono, SF Mono. For dark themes, common backgrounds: `#000`, `#0a0b0c`, `#111`, `#1a1a1a`.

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

### Step 5: Multi-view navigation (if multiple pages/tabs)

All views in one file using show/hide. No router needed.

**Page switching:** `.pg{display:none}.pg.a{display:block}` with `go()` function:

```javascript
function go(id,el){
  document.querySelectorAll('.pg').forEach(p=>p.classList.remove('a'));
  document.querySelectorAll('.tab').forEach(t=>t.classList.remove('a'));
  document.getElementById(id).classList.add('a');
  el.classList.add('a');
}
```

**Row expand/collapse:** `.det{display:none}.det.open{display:block}` with toggle on click.

**CRITICAL: Every repeated element must be interactive, not just the first one.** If you have 5 rows, all 5 need onclick handlers and detail divs. If desktop rows expand, mobile cards must expand too. This is the most common snapshot bug.

**Filters:** Wire them up with `data-tags` attributes and show/hide:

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

**Archive banner:** `<div id="snap-bar">` at top, toggleable via the control widget.

### Step 6: Add the responsive toggle (if enabled)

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

## Quality checks

- [ ] Single file, no external deps (CDN fonts OK)
- [ ] Colors, fonts, layout match source exactly
- [ ] Text is realistic (actual content where available, plausible placeholders elsewhere)
- [ ] All repeated elements interactive (every row/card expands, not just the first)
- [ ] Filters work on both desktop and mobile
- [ ] Responsive toggle triggers real layout change (both `@media` and `.mobile` rules)
- [ ] Banner toggle hides/shows cleanly
- [ ] iframe-safe, no console errors, no broken images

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
→ Output: single HTML file with all tabs navigable, stat cards, data table, responsive toggle

**Example 2: "Snapshot my project tracker — projects page and journal page"**
User provides: codebase with router, two pages, shared header, expandable rows
→ Read design system, layout, both pages, detail components
→ Output: single HTML with nav switching, table rows with expand/collapse, archive banner

**Example 3: "Snapshot this site" + URL (no code)**
User provides: `https://example.com/dashboard`
→ Fetch, check for content vs SPA shell
→ If full HTML: extract styles, strip artifacts, rebuild. If SPA: ask for code or screenshots
→ Output: clean static HTML from fetched content

**Example 4: "Here's what my site looks like" + screenshots**
User provides: 2-3 screenshots (desktop + mobile)
→ Analyze layout, colors, fonts, content. Ask for exact values if needed.
→ Output: visual match with estimated design system, note that values are approximate

**In each case:** one HTML file, ready for browser, iframe, or archive.
