# CLAUDE.md

This file provides guidance for AI assistants working with the **awesome-quant** repository.

## Project Overview

**awesome-quant** is a curated list of libraries, packages, and resources for Quants (Quantitative Finance). It follows the [awesome list](https://awesome.re) format: the primary content lives in `README.md` as categorized markdown links, and a companion static website is auto-generated from that content.

The core data flow is:
```
README.md  →  parse.py  →  site/projects.csv  →  Quarto site  →  GitHub Pages
```

## Repository Structure

```
awesome-quant/
├── README.md               # Primary content: curated quant finance links
├── pyproject.toml          # Python dependencies (Poetry)
├── poetry.lock             # Locked dependency versions
├── parse.py                # Parses README.md and generates projects.csv
├── cranscrape.py           # Scrapes CRAN R package URLs
├── topic.py                # Searches GitHub by topic for discovery
├── quants.md               # Supplementary resource links
├── legacy.txt              # Deprecated/historical links
├── cran.csv                # Output from cranscrape.py
├── styles.css              # Custom CSS for the website
├── recommendation.ipynb    # Experimental notebook (unrelated to main project)
├── github.ipynb            # GitHub-related notebook
├── .github/
│   └── workflows/
│       └── build.yml       # CI/CD pipeline (GitHub Actions)
└── site/                   # Quarto website source
    ├── _quarto.yml         # Quarto project configuration
    ├── index.qmd           # Homepage (renders README.md)
    ├── projects.qmd        # Interactive projects table
    ├── about.qmd           # About page
    ├── CODE_OF_CONDUCT.qmd # Community guidelines
    ├── styles.css          # Site styling
    └── docs/               # Built output (git-ignored, deployed to GH Pages)
```

## Technology Stack

| Component | Technology |
|-----------|-----------|
| Dependency management | [Poetry](https://python-poetry.org/) |
| GitHub API client | [PyGithub](https://pygithub.readthedocs.io/) `^2.2.0` |
| Data processing | [pandas](https://pandas.pydata.org/) `^2.2.0` |
| Type checking | [mypy](https://mypy.readthedocs.io/) `^1.14.0` |
| Site generation | [Quarto](https://quarto.org/) |
| Site theme | Cosmo (Bootstrap-based) |
| CI/CD | GitHub Actions |
| Hosting | GitHub Pages |
| Python version | `^3.11` |

## Development Setup

```bash
# Install Python dependencies
pip install poetry
poetry install --no-root --no-interaction

# Set required environment variable
export GITHUB_ACCESS_TOKEN=<your_github_personal_access_token>

# Run the README parser (generates site/projects.csv)
poetry run python parse.py

# Build the website (requires Quarto + R installed)
quarto render site

# Type-check Python scripts
poetry run mypy parse.py cranscrape.py topic.py
```

**Note:** `parse.py` requires a valid `GITHUB_ACCESS_TOKEN` environment variable to query the GitHub API for last-commit dates. Without it the script will crash immediately.

## Key Scripts

### `parse.py`
Reads `README.md` line by line and:
1. Detects markdown links matching `- [Name](URL) - Description`
2. Extracts section hierarchy from headings (`#`, `##`, `###`, etc.)
3. For each GitHub URL, spawns a `Thread` (`Project` class) to fetch the last commit date via PyGithub
4. Waits for all threads to finish, then writes `site/projects.csv`

**Output columns:** `project`, `section`, `last_commit`, `url`, `description`, `github`, `cran`, `repo`

### `cranscrape.py`
Scrapes CRAN pages for finance-related R packages to find their linked GitHub repositories. Outputs `cran.csv`. Used for research/discovery, not part of the main build.

### `topic.py`
Searches GitHub for repositories tagged with the `quant` topic, filtered by star count (≥1000). Used for discovering new projects to add to the list.

## CI/CD Pipeline (`.github/workflows/build.yml`)

The pipeline runs on every push to `master` and on a daily schedule (1:00 AM UTC).

Steps:
1. Checkout code
2. Set up Python 3.x + install Poetry + install dependencies
3. Run `parse.py` with `GITHUB_ACCESS_TOKEN` → generates `site/projects.csv`
4. Set up R 4.2.0 + install `knitr`, `rmarkdown`, `DT` packages
5. Set up Quarto
6. Run `quarto render site` → generates `site/docs/`
7. Verify `site/docs/` is non-empty
8. Deploy `site/docs/` to GitHub Pages via `peaceiris/actions-gh-pages@v3`

## Content Conventions (README.md)

The README is the canonical source of truth. Follow these conventions when adding or editing entries:

### Link Format
```markdown
- [Project Name](https://url-to-project) - Brief description in present tense.
```

- One entry per line, starting with `- `
- Square brackets around the project name, parentheses around the URL
- Description separated by ` - ` (space-dash-space)
- Descriptions should be concise (one sentence)
- Do **not** add trailing punctuation to descriptions that don't already have it—be consistent with surrounding entries
- Append `*ARCHIVED*` (in italic asterisks) if the project is no longer maintained

### Section Structure
```markdown
## Language

### Subcategory

- [Project](url) - Description
```

- Top-level `##` headings for programming languages or major categories
- `###` subheadings for subcategories within a language (e.g., "Trading & Backtesting", "Risk Analysis")
- `parse.py` relies on this structure to determine the `section` field in `projects.csv`; do not deviate from this heading hierarchy

### Adding a New Language Section
Add the language to the `## Languages` table of contents at the top of README.md, then add the `## Language` section body further down.

### Entry Ordering
Within a subcategory, entries are roughly ordered by popularity/maturity, but there is no strict enforced ordering. New entries are generally appended at a reasonable position.

## Quarto Site (`site/`)

- `index.qmd` embeds the entire `README.md` via `{{< include ../README.md >}}` or equivalent—edits to README.md are automatically reflected in the site
- `projects.qmd` reads `site/projects.csv` and renders it as an interactive DataTable using the R `DT` package
- Theme is `cosmo`; custom overrides live in `site/styles.css` and the root `styles.css`
- The build output directory is `site/docs/` (git-ignored; regenerated on every CI run)
- `site/_quarto.yml` excludes `quant.md` and `github.ipynb` from rendering

## Important Notes for AI Assistants

1. **Do not edit `site/projects.csv` directly.** It is auto-generated by `parse.py` from `README.md`. Always modify `README.md` first and let the pipeline regenerate the CSV.

2. **The primary contribution surface is `README.md`.** Most issues and PRs involve adding, removing, or correcting entries in the README.

3. **`parse.py` is regex-driven.** It uses two compiled patterns:
   - `r'^(#+) (.*)$'` — matches headings
   - `r'^\s*- \[(.*)\]\((.*)\) - (.*)$'` — matches project entries
   Any entry that does not match this exact format will be silently skipped by `parse.py`.

4. **Thread safety in `parse.py`:** The `Project` class extends `Thread` and writes results to `self.regs`; the main thread joins all workers before collecting results. This design is intentional—do not refactor to async without testing.

5. **`GITHUB_ACCESS_TOKEN` is required at runtime.** In CI it is provided via `${{ secrets.GITHUB_TOKEN }}`. Locally, set it in your environment before running `parse.py`.

6. **No test suite exists.** There are no unit tests or linting scripts configured beyond `mypy`. Do not assume `pytest` or any test runner is installed.

7. **`recommendation.ipynb` is unrelated** to the quantitative finance curation work. It contains a healthcare recommendation system and appears to be experimental/out-of-place content.

8. **R and Quarto are only needed for site building.** If your task only involves updating `README.md` or the Python scripts, you do not need R or Quarto installed locally.
