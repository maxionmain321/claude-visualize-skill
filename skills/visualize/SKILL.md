---
name: visualize
description: Turn ANY artifact in your repo — a skill, CLI, MCP server, hook, pipeline, workflow, data file, or a plain concept — into a beautiful self-contained HTML page you can open in the browser, or serve on localhost. Mermaid diagrams, card grids, dashboards, stat rows. Use when the user says "visualize", "spin up a dev server", "show me X on localhost", "make an HTML of", "render this", "diagram this skill/CLI/MCP", "make it pretty", "see this in the browser", or wants a visual of how something works/connects. ALSO absorbs "prep html" — turn messy inputs (bullets, threads, issues, live DB/dashboard data) into a polished, screenshare-ready HTML artifact.
---

# Visualize — anything → a beautiful local page

Render any part of a codebase (or any concept/data) as a polished, self-contained HTML page. Default to a single HTML file that opens via `file://` (portable, zero-setup); serve on localhost only when something genuinely needs a server.

Carries a built-in design system (`references/template.html`) so output is consistently beautiful, not generic — a clean editorial aesthetic (serif headers, monospace labels, warm panel cards, mermaid diagrams, dark/light aware).

## Step 1 — identify the target + pick the visual form

Figure out what's being visualized and choose the form that fits:

| Target | Best visual |
|---|---|
| Skill / workflow / pipeline / scheduled task | **mermaid flow** of phases/data + a card per step |
| CLI / MCP server | **card grid** of commands/tools (name + what it does) + an "how it's invoked" block |
| A whole system / how things connect | mermaid graph |
| Data (CSV, query result, stats) | **dashboard** — stat row + table + (if useful) a chart |
| A concept / architecture / strategy | annotated **mermaid diagram** + short prose |
| A deliverable / report | clean report layout |

Read only enough of the target to represent it faithfully (a skill's phases, a CLI's commands, an MCP's tool list, a script's flow). Don't invent structure that isn't there.

## Step 2 — generate the HTML

- Start from `references/template.html` (copy its `<style>` verbatim — that's the design system). Fill the blocks you need, delete the rest.
- **Single self-contained file:** embedded CSS; mermaid + any chart lib via CDN `<script>`. No build step, no local assets — so `file://` works.
- For charts use Chart.js via CDN only if a stat row/table isn't enough.
- Keep the aesthetic: generous whitespace, one accent colour, serif H1, monospace labels, rounded panels. Beautiful > busy.

## Step 3 — save + open

- **Save to a predictable spot:** an `./out/` folder in the working directory (or the user's Downloads), named `<slug>-<YYYY-MM-DD>.html`. Keep viz output out of source control.
- **The full path IS the deliverable.** Auto-open is unreliable across platforms (a launcher command can exit 0 without surfacing a browser tab). So always print the full path prominently and tell the user to open it. You may fire a best-effort open (`xdg-open` / `open` / `start ""`), but never rely on it or claim "opened" without confirmation.

## Step 4 — localhost (only if needed)

If the page needs http (fetches data, CORS, multiple files, live reload), serve instead of `file://`:
```
python -m http.server 8765 --directory ./out
# then open http://localhost:8765/<file>.html
```
Run it in the background, print the URL, and tell the user how to stop it. Default to `file://` — only serve when there's a real reason.

## Quality gates
- [ ] Single self-contained file that opens via `file://` (unless a server was genuinely required)
- [ ] Used the template's design system (didn't hand-roll generic CSS)
- [ ] Represents the REAL target (phases/commands/tools as they actually are) — nothing invented
- [ ] Full clickable path given (don't claim "opened" without confirmation)
- [ ] Mermaid/charts load from CDN (no broken local refs)

## Anti-patterns
- A wall-of-text HTML with no visual structure — pick a form (diagram/cards/dashboard).
- Inventing a workflow the target doesn't actually have — read it first.
- Spinning a heavyweight dev server (Vite/Next) when a static file does it — HTML-first.
- Generic Bootstrap-looking output — the design system is the point.
