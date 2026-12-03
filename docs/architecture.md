---
title: Architecture
summary: Layout of the documentation-only repo and how the bundle report is organised.
owner: Frontend team (to be confirmed)
status: active
type: tooling
lastReviewed: 2025-06-01
---

# Architecture

The repo has no code or runtime components.

| Path | Purpose |
|---|---|
| `README.md` | Landing page (standard sections) |
| `docs/bundle-analysis.md` | The report itself |
| `docs/*.md` | Standard pages: getting started, configuration, deployment, testing, contributing |
| `AGENTS.md` | Guidance for coding agents (not published) |

## Report structure (`docs/bundle-analysis.md`)

1. Summary — totals and chunk counts for each bundler.
2. Key deltas and gzip size comparison.
3. Per-package gap table (Webpack vs Vite gzip and module counts, with fix suggestions).
4. Vendor chunks status.
5. Top 20 chunks for Webpack and for Vite.

Data sources: webpack-bundle-analyzer JSON (Webpack) and rollup-plugin-visualizer v2 (Vite). The payloads themselves are not stored here.

See [Bundle analysis](bundle-analysis.md).
