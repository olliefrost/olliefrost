# How the README works

This repo generates a dynamic profile README as an SVG (`dark_mode.svg` / `light_mode.svg`), rendered live by `README.md`.

1. **[.github/workflows/build.yaml](.github/workflows/build.yaml)** runs `today.py` on every push to `main` and on a daily cron schedule.
<br><br>
2. **[today.py](today.py)** queries the GitHub GraphQL API (using the `ACCESS_TOKEN` and `USER_NAME` repository secrets) for commit count and lines of code across every repo I own, collaborate on or can access through an organisation. Repos or owners listed in `EXCLUDED_REPOS` in the workflow are skipped. It also totals GitHub's language byte counts across the non-fork repos I own, with the same exclusions.
<br><br>
3. Lines-of-code counts are computed by walking commit history per repo and cached in `cache/<sha256 of username>.txt` so unchanged repos aren't re-queried on every run. `cache/requirements.txt` lists the Python dependencies installed by the workflow.
<br><br>
4. The results are stamped into the two SVG templates (the `commit_data`, `loc_data`, `loc_add`, and `loc_del` elements), so the stats section updates automatically. The language bar and legend (the `lang_bar_*`, `lang_dot_*` and `lang_text_*` elements) are filled in the same way. Nothing else in the SVGs is generated.
<br><br>
5. The workflow commits and pushes the updated SVGs back to the repo, so the README (embedded via GitHub's raw SVG URLs) always shows current stats.

## What to edit manually

The SVGs use a terminal-journal style (Tokyo Night colour scheme). Most content is **manually written** — edit the SVG files directly:

- **Work entries** (`dark_mode.svg` + `light_mode.svg`, between the `WORK ENTRIES` and `END WORK ENTRIES` comments): your current projects. Use `+` for done, `>` for in progress, `~` for exploring. Each entry can have an optional subtitle line.
- **Prompt line** (the first content line): update uni, year, or other info as it changes.
- **Languages** (in `today.py`, not the SVGs): the top five languages plus "Other" are generated. Edit `EXCLUDED_LANGUAGES` to change what is left out (currently Jupyter notebooks, HTML, CSS and TeX).

**Important:** edits must be mirrored across both `dark_mode.svg` and `light_mode.svg` — they have different colour schemes but identical structure and content.
