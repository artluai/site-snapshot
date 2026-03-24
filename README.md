# site-snapshot

A Claude skill that generates frozen single-file HTML copies of any website.

Give it a codebase, a live URL, or screenshots — it outputs one HTML file with all styles inlined, working navigation, a responsive desktop/mobile toggle, and no external dependencies.

## What it does

- Reads source code and converts components to static HTML
- Fetches live URLs and cleans the rendered output
- Analyzes screenshots and rebuilds the layout visually
- Produces a single `.html` file that works anywhere — browser, iframe, email attachment

## How to use

This is a **Claude skill**, not a standalone app. It works inside any Claude environment:

**Claude.ai** — Add `SKILL.md` to your project knowledge. Then ask Claude to snapshot a site.

**Claude Code** — Place the `SKILL.md` in your skills directory. Claude will follow it when you ask for a snapshot.

**Cursor / Windsurf / other IDEs** — Same approach. Add `SKILL.md` where your IDE reads skill files.

## Example prompts

- "Snapshot my site — here's the codebase" + paste files
- "Freeze this URL as a single HTML file" + paste URL
- "Rebuild this from screenshots" + upload images
- "Snapshot the homepage and journal page with working tab navigation"

## Output features

- Single-file HTML (inline CSS, inline JS, no build tools)
- Multi-page navigation via show/hide (tabs, pages, expandable rows)
- Responsive toggle (desktop/mobile with real layout switching)
- Working filters and interactive elements
- Archive banner with version info (toggleable)
- iframe-safe (`srcdoc` compatible)

## Limitations

Works well for marketing pages, dashboards, portfolios, docs, and multi-page apps with clear design systems.

Won't attempt auth flows, real-time data, canvas/WebGL, or video players. URL-only path can't snapshot client-side SPAs (need source code or screenshots instead).

## Part of artlu.ai

Built as part of [artlu.ai](https://artlu.ai) — 100 projects in 100 days.

## License

MIT
