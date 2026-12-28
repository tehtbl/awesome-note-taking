# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

A curated awesome-list of note-taking tools. There is no application code, build system or test suite: the deliverable is `README.md`, plus a docs-only LLM evaluation framework under `docs/evaluation/`. Almost every change is a one-line edit to `README.md` adding, updating or removing a tool entry. (`TODO-manual-steps.md` is an untracked-workflow marketing checklist, not part of the list.)

## Repository layout

- `README.md` — the list itself. Organized as: header/badges, Legend (icon meanings), Contents (anchor table of contents), **Open Source** (subsections: Native GUI, CLI, TUI, Editor Plugin, Electron, Tauri, Web UI), **Proprietary**, **Quick Comparison** (hand-curated table of ~15 popular tools with its own columns), Contributing link.
- `contributing.md` — canonical entry format, icon reference, checklist and category definitions. Keep it in sync with `README.md`'s Legend and categories.
- `docs/evaluation/` — LLM-based evaluation framework, run manually (no scripts):
  - `parameters.md` — 30 evaluation parameters + condensed 15-column table spec.
  - `evaluator-prompt.md` — system prompt for evaluating projects; defines JSON output, condensed table, statistics and recommendations sections.
  - `projects.txt` — pipe-delimited `Name|URL|Category` snapshot of the list (dated 2026-04-15; drifts from `README.md` as entries are added — no generator script exists, edit it by hand if needed). Results are meant to go in `docs/evaluation/results/` (not yet present).
- `media/logo.svg` — header logo referenced from `README.md`.
- `.github/` — PR template (entry-format checklist) and issue templates (`suggest-tool.yml`, `report-issue.yml`) with category dropdowns mirroring the README sections.

## Entry conventions

Format (exact, from `contributing.md`):

```
- [icons] [Tool Name](URL) - Description ending with a period. `LICENSE` `Tech/Language`
```

- Icons are a prefix run of emojis with no spaces: 📖 plain-text storage, 📕 database/proprietary storage, 🤖 Android, 🍎 iOS, 👍 recommended, 🔁 built-in sync, 🔒 E2EE, ⚠️ archived/abandoned.
- Open-source entries end with SPDX license and tech stack in backticks (e.g. `` `AGPL-3.0` `Electron/TypeScript` ``); proprietary entries have no backtick suffix.
- Each category lists tools roughly alphabetically (new additions are sometimes appended at the end of a section instead).
- Every Open Source subsection ends with `<p align="right"><a href="#contents">back to top</a></p>`; Proprietary follows the same pattern. When adding a category or subsection, update both the `## Contents` TOC and the matching back-to-top blocks.
- The Quick Comparison table is manually maintained and independent of the list entries; update it only when a covered popular tool changes.
- Markdown constraints in `.markdownlint.yml`: line length (MD013), inline HTML (MD033) and first-line-heading (MD041) are disabled; nested lists use 2-space indent (MD007). `.editorconfig` sets 2-space indent, LF, final newline, trailing-whitespace trim.

## Lint / validation commands

No CI workflow or pre-commit config exists in the repo; the configs are applied manually. Neither linter is installed globally here — run via `npx`/`uvx`:

- Markdown: `npx markdownlint-cli2 README.md contributing.md docs/evaluation/README.md docs/evaluation/parameters.md docs/evaluation/evaluator-prompt.md`
- YAML: `uvx yamllint .github/` (uses `.yamllint.yml`: line-length and truthy disabled, max one space inside braces/brackets)

There are no build or test commands. Manual verification for a list change: entry matches the format above, link resolves, no duplicate entry, icons match claimed platforms/sync/E2EE, and any PR cites the checklist in `.github/pull_request_template.md`.
