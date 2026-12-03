---
title: Testing
summary: There are no automated tests; how to sanity-check report edits.
owner: Frontend team (to be confirmed)
status: active
type: tooling
lastReviewed: 2025-06-01
---

# Testing

There is no test suite. When editing [bundle-analysis.md](bundle-analysis.md), check manually that:

- Deltas match the two columns they derive from (Δ = Vite − Webpack).
- Summary numbers match the "Key deltas" and comparison tables (e.g. +5.4% total gzip, 5.32 MB vs 5.61 MB).
- Chunk totals (358 Webpack, 487 Vite) agree everywhere they appear.
