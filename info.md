# How the README works

This repo generates a dynamic profile README as an SVG (`dark_mode.svg` / `light_mode.svg`), rendered live by `README.md`.

1. **[.github/workflows/build.yaml](.github/workflows/build.yaml)** runs `today.py` on every push to `main` and on a daily cron schedule.
<br><br>
2. **[today.py](today.py)** queries the GitHub GraphQL API (using a personal access token in `ACCESS_TOKEN`) for commit count and lines of code across all repos.
<br><br>
3. Lines-of-code counts are computed by walking commit history per repo and cached in `cache/<sha256 of username>.txt` so unchanged repos aren't re-queried on every run. `cache/requirements.txt` lists the Python dependencies installed by the workflow.
<br><br>
4. The results are stamped into the two SVG templates (the `commit_data`, `loc_data`, `loc_add`, and `loc_del` elements), so the stats section updates automatically.
<br><br>
5. The workflow commits and pushes the updated SVGs back to the repo, so the README (embedded via GitHub's raw SVG URLs) always shows current stats.

## What to edit manually

The SVGs use a terminal-journal style (Tokyo Night colour scheme). Most content is **manually written** — edit the SVG files directly:

- **Work entries** (`dark_mode.svg` + `light_mode.svg`, between the `EDIT YOUR WORK ENTRIES` comments): your current projects. Use `+` for done, `>` for in progress, `~` for exploring. Each entry can have an optional subtitle line.
- **Prompt line** (the first content line): update uni, year, or other info as it changes.
- **Language bar** (the `rect` elements above the content `text` block + the legend line): adjust segment widths and percentages. Bar total width is 832px; segment width = percentage × 8.32.

**Important:** edits must be mirrored across both `dark_mode.svg` and `light_mode.svg` — they have different colour schemes but identical structure and content.

## Credit

This project is built on [Andrew6rant](https://github.com/Andrew6rant)'s original dynamic-README generator. All credit for the original design and implementation goes to him — this repo is a personalized fork/adaptation.
