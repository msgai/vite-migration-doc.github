# AGENTS.md

Documentation-only repository: a Webpack vs Vite bundle-size report. No code, build, tests or CI.

## Layout

- `README.md` — landing page (Netomi docs standard: frontmatter + fixed H2s).
- `docs/bundle-analysis.md` — the report (the only extra doc page; linked from README and `docs/architecture.md`).
- `docs/{getting-started,architecture,configuration,deployment,testing,contributing}.md` — required pages.

## Rules

- Write only Markdown. Every `docs/` page keeps the six-field frontmatter (title, summary, owner, status, type, lastReviewed).
- File names under `docs/` are lowercase with hyphens. Do not touch `docs/changelog/` (none exists today).
- Do not invent numbers; figures come from analyzer JSON payloads that are not in the repo.
- Keep deltas consistent (Δ = Vite − Webpack) across tables.
