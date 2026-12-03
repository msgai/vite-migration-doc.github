---
title: Bundle Analysis — Webpack vs Vite
summary: Documentation-only repo holding a bundle-size comparison of one Vue project built with Webpack and Vite.
owner: Frontend team (to be confirmed)
status: active
type: tooling
lastReviewed: 2025-06-01
---

# Bundle Analysis: Webpack vs Vite

## Overview

This repository contains a single report: a size comparison of the same Vue project built with Webpack (production) and Vite (latest, after a lodash-es migration and a partial Element Plus fix). The numbers come from analyzer JSON payloads (webpack-bundle-analyzer and rollup-plugin-visualizer v2).

Headline result: Vite ships 5.61 MB gzip vs Webpack's 5.32 MB (+5.4%), across 487 vs 358 chunks. Full data is in [Bundle analysis](docs/bundle-analysis.md).

The repository has no source code, build files, tests or CI configuration — only Markdown.

## Architecture

There is no runtime architecture. The repo is documentation only:

- [Bundle analysis](docs/bundle-analysis.md) — the full report (summary, per-package deltas, vendor chunks, top-20 chunks per bundler).
- [Architecture](docs/architecture.md) — repository layout and how the report is organised.

This is a single-module repo; there are no `<module>/README.md` files.

## Getting started

Nothing to build or run. Read [Bundle analysis](docs/bundle-analysis.md). See [Getting started](docs/getting-started.md).

## Configuration

None — the repo has no configuration files or environment variables. See [Configuration](docs/configuration.md).

## Deployment and release

Nothing is deployed; the repo has no pipeline or `docs/changelog/`. See [Deployment](docs/deployment.md).

## Testing

There are no automated tests. See [Testing](docs/testing.md).

## Contributing

See [Contributing](docs/contributing.md).

## Owner and getting help

- Owner: Frontend team (to be confirmed — the repo does not name an owning team).
- Help channel: not specified in the repository.
- Status: active.
