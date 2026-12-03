---
title: Contributing
summary: How to update the bundle analysis report.
owner: Frontend team (to be confirmed)
status: active
type: tooling
lastReviewed: 2025-06-01
---

# Contributing

- Edit Markdown only; the repo holds no code.
- Update figures in [bundle-analysis.md](bundle-analysis.md) from fresh analyzer output (webpack-bundle-analyzer JSON, rollup-plugin-visualizer v2) and keep the tables consistent (see [Testing](testing.md)).
- Say what changed in the build being measured (e.g. lodash-es migration) in the page intro.
- Keep each fact in one place; link instead of repeating.
- Files and folders under `docs/` use lowercase-hyphenated names.
