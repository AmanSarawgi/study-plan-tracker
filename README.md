# Coverage — a study-plan tracker

A single-file, dependency-free tracker for interview / study problem sets. Instead of counting how many problems you've done, it tracks **coverage per pattern** — so a half-empty row tells you your next real gap, whatever order you work in.

Ships with the full **LeetCode Top Interview 150** as the built-in sample, and loads any custom plan from JSON.

> **[ add a screenshot or GIF here ]** — drop an image in the repo and reference it, e.g. `![screenshot](screenshot.png)`. This is the single highest-impact thing in the README; most people decide from it in a few seconds.

**[ Live demo ](https://YOUR-USERNAME.github.io/REPO-NAME/)** ← update this link once GitHub Pages is on.

## Why

Most trackers are checklists that reward volume. This one groups every problem by pattern and shows a segmented meter per pattern — each pip is one problem you need there. You aim for even coverage across patterns rather than a tall stack in two of them and holes in five.

## Features

- **Coverage meters** — per-pattern pips; targets auto-derive from the plan (or set them explicitly).
- **Check off + notes** — tick problems, jot approach notes on any of them, plus free-form notes per section.
- **Reorder freely** — move any problem to another section (handy for scheduling ahead or catching up); coverage is unaffected because it groups by pattern, not by section.
- **Hide solved**, expand/collapse, live solved + patterns-covered counters.
- **Load any plan** — from a `.json` file or pasted JSON.
- **Progress persistence** — saved in your browser, separately per plan.
- **Export / import** progress as JSON for backups or moving between machines.

No build step, no framework, no tracking, no dependencies. One `index.html`.

## Use it

- **Online:** open the live demo link above.
- **Locally:** download `index.html` and open it in any browser.

Progress is stored in that browser via `localStorage`. It's per-origin, so a hosted copy and a local copy don't share data — pick one home and use Export/Import to move a backup between them.

## Load your own plan

Click **Paste plan** (or **Load plan file**) and provide JSON in this shape:

```json
{
  "title": "My Plan",
  "subtitle": "optional tagline",
  "targets": { "Arrays": 5 },
  "sections": [
    {
      "name": "Arrays",
      "focus": "optional note shown at the top of the section",
      "problems": [
        { "name": "Two Sum", "difficulty": "E", "tier": "core", "pattern": "Arrays" },
        ["Trapping Rain Water", "H"]
      ]
    }
  ]
}
```

- `difficulty`: `E` | `M` | `H`
- `tier`: `core` | `stretch` | `opt` — defaults to `opt` for Hard, otherwise `core`
- `pattern`: defaults to the section name. **Coverage groups by pattern.**
- `targets`: optional; if omitted, each pattern's target is the number of non-`opt` problems in it.
- Problems may be full objects or the shorthand `["Name", "Difficulty"]`.

### Sample plans

- Built-in: **LeetCode Top Interview 150** (loads by default).
- [`blind75.json`](blind75.json) — the classic Blind 75. Download it and load via **Load plan file**, or open it and copy into **Paste plan**.

## Tech

Plain HTML/CSS/JavaScript in one file. State lives in `localStorage`. That's the whole stack — the simplicity is the point.

## License

MIT — see [LICENSE](LICENSE).
