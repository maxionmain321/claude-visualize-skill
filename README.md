# visualize — a Claude Code skill

Turn **anything** in your repo — a skill, a CLI, an MCP server, a pipeline, a data file, or just a concept — into a single, beautiful, self-contained HTML page. Opens straight from `file://`, no build step, no dependencies.

It ships with a built-in design system (serif headers, monospace labels, warm panel cards, mermaid diagrams, dark/light aware) so the output looks designed instead of generic.

![what it does: input → visualize skill → one self-contained HTML page](#) <!-- optional screenshot -->

## Why

Most "render this as HTML" attempts produce a wall of Bootstrap. This skill carries an opinionated template (`skills/visualize/references/template.html`) and a decision table that maps *what you're visualizing* to *the right visual form* — a flow for a pipeline, a card grid for a CLI, a dashboard for data. The result is consistent and shareable: one file you can open, screenshare, or drop in a message.

## Install

Copy the skill into your Claude Code skills directory:

```bash
# project-level
mkdir -p .claude/skills
cp -r skills/visualize .claude/skills/

# or user-level (available in every project)
cp -r skills/visualize ~/.claude/skills/
```

Then just ask Claude:

> visualize this CLI
> make an HTML of how this pipeline works
> turn these notes into a screenshare-ready page

## What you get

- **One self-contained `.html` file** — embedded CSS, mermaid + charts via CDN. Works offline from `file://`.
- **The right form for the target** — mermaid flows, card grids, stat-row dashboards, tables.
- **A real representation** — the skill reads the actual target (a skill's phases, a CLI's commands) instead of inventing structure.

See [`examples/`](examples/) for a rendered sample.

## Customize the look

Everything visual lives in the `:root` variables and `<style>` block of `skills/visualize/references/template.html`. Change `--accent` for a different brand colour; the dark-mode palette is in the `prefers-color-scheme: dark` block.

## License

MIT — see [LICENSE](LICENSE).
