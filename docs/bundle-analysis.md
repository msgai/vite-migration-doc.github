---
title: Bundle Analysis — Webpack vs Vite
summary: Size comparison of the same Vue project built with Webpack (production) and Vite latest, from analyzer JSON payloads.
owner: Frontend team (to be confirmed)
status: active
type: tooling
lastReviewed: 2025-06-01
---

# Bundle Analysis: Webpack vs Vite (latest)

*Same project — Webpack (production) vs Vite latest (lodash-es migration + partial Element Plus fix applied). Numbers from analyzer JSON payloads.*

Sources: Webpack — webpack-bundle-analyzer JSON; Vite — rollup-plugin-visualizer v2 (latest build). The analyzed project's source is not in this repository.

## Summary

### Webpack

- **Total gzip:** 5.32 MB
- **Parsed:** 20.42 MB
- **Stat:** 41.23 MB
- **Chunks:** 358

**Entry:** `app.[hash].js` — 38.7% of bundle in one file. SplitChunksPlugin not configured.

### Vite (latest) — `+5.4% vs Webpack`

- **Total gzip:** 5.61 MB
- **Rendered:** 26.45 MB
- **Brotli:** 5.61 MB
- **Chunks:** 487

**Fixed:** lodash-es (−140 KB gzip) · Element Plus partial (−38 KB gzip).
**Remaining:** `lodash.clonedeep` / `lodash.isequal` CJS stragglers, `exceljs` lazy-import, Element Plus on-demand.

## Key deltas

| Metric | Value | Detail |
|---|---|---|
| Total gzip gap | **+5.4%** | WP 5.32 MB · Vite 5.61 MB |
| Entry chunk Δ | **−11.4%** | WP 2.18 MB · Vite 1.94 MB |
| Vite brotli | **5.61 MB** | vs gzip saving: 15.0% |
| Chunk count Δ | **+129** | Vite 487 vs WP 358 |

## Gzip size comparison

| Component | Webpack | Vite | Δ |
|---|---|---|---|
| Total bundle | 5.32 MB | 5.61 MB | **+5.4%** |
| Entry chunk (gzip) | 2.18 MB | 1.94 MB | **−11.4%** |
| Element Plus (gzip) | 493.1 KB | 552.6 KB | **+12.1%** |
| lodash / lodash-es (gzip) | 59.0 KB | 104.0 KB | **+76.2%** |
| moment + timezone (gzip) | 169.4 KB | 75.7 KB | **−55.3%** |
| App source code (gzip) | 4.32 MB | 3.40 MB | **−21.1%** |

## Why is there a ~290 KB gzip gap?

Positive Δ = Vite ships more; negative Δ = Webpack ships more. Sorted by absolute difference.

| Package | WP gzip | WP mods | Vite gzip | Vite mods | Δ gzip | Δ % | Why / Fix |
|---|---:|---:|---:|---:|---:|---:|---|
| `__app_code__` | 4.32 MB | 8908 | 3.40 MB | 2738 | **−911.9 KB** | −21.1% | **[Both]** Your own source code. Most libs are separate vendor chunks in Vite, but the delta shows Vite still has more unresolved deps bundled into the entry. |
| `core-js` | 107.1 KB | 473 | — | 0 | **−107.1 KB** | −100.0% | **[WP only]** Webpack ships 473 core-js polyfill modules. Vite targets modern browsers via `@vitejs/plugin-legacy` only if configured. Vite wins here. |
| `moment` | 132.9 KB | 139 | 36.1 KB | 2 | **−96.9 KB** | −72.9% | **[Fixable]** WP has 139 modules (full moment dist); Vite has 2 (moment.js only). Full fix: replace with `date-fns-tz` and drop `moment-timezone` — saves ~150 KB gzip on both. |
| `lodash-es` | 12.6 KB | 141 | 104.0 KB | 640 | **+91.3 KB** | +722.6% | **[Fixable]** WP uses individual lodash-es imports; Vite ships 640 modules (correct behaviour). Gap vs WP is because WP still references lodash CJS in separate chunks. |
| `@msgai/passport-authz-js` | 27.3 KB | 1 | 100.9 KB | 1 | **+73.5 KB** | +269.0% | **[Vite only]** Private internal package — Vite bundling full source tree (1 module = entire unminified source). WP may import a pre-built dist. Check the package.json `main` vs `module` field resolution. |
| `readable-stream` | 34.9 KB | 39 | 95.5 KB | 56 | **+60.6 KB** | +173.7% | **[Vite only]** Vite pulling in more of the stream polyfill tree, likely because `aws-crt` or `exceljs` needs it and Vite resolves a different entry point. |
| `element-plus` | 493.1 KB | 720 | 552.6 KB | 885 | **+59.5 KB** | +12.1% | **[Fixable]** Vite ships 885 modules vs WP 720. Fix: `unplugin-vue-components` + `ElementPlusResolver` → removes global `app.use(ElementPlus)` → only used components ship. Saves ~73 KB gzip. |
| `@lezer/common` | 9.3 KB | 1 | 64.9 KB | 5 | **+55.5 KB** | +594.1% | **[Vite only]** Lezer is the CodeMirror parser runtime — Vite ships 5 separate lezer packages while WP bundled them into one. Version differences likely. |
| `@codemirror/view` | 60.8 KB | 1 | 115.3 KB | 1 | **+54.5 KB** | +89.6% | **[Vite only]** Same library — Vite is bundling a newer/larger version or including more of the optional features. Check your CodeMirror version pinning. |
| `lodash` | 46.4 KB | 146 | — | 0 | **−46.4 KB** | −100.0% | **[WP only]** WP still has 146 lodash (CJS) modules at 46 KB from other chunks. Vite has zero — lodash-es migration worked for Vite. WP can clean this up with the same lodash → lodash-es alias. |
| `@element-plus/icons-vue` | 50.6 KB | 1 | 6.1 KB | 1 | **−44.5 KB** | −88.0% | **[Fixable]** WP 51 KB (full icon set). Vite 6 KB (only used icons). Fix on WP: same `unplugin-vue-components` approach. |
| `lottie-web` | 76.2 KB | 1 | 116.5 KB | 3 | **+40.3 KB** | +52.9% | **[Vite only]** Vite ships 3 modules vs WP 1. Vite bundling full lottie + helpers; WP just the main file. Check if lottie is being dynamically imported everywhere. |
| `quill` | 28.8 KB | 63 | 66.1 KB | 63 | **+37.2 KB** | +129.2% | **[Vite only]** Both ship same library but Vite includes quill + delta + quill-delta as separate modules. WP tree-shook to a single concatenated module. Likely CJS/ESM resolution difference. |
| `axios` | 23.3 KB | 30 | 58.4 KB | 80 | **+35.1 KB** | +150.8% | **[Vite only]** Vite bundles axios + a nested `aws-crt/axios` copy + all sub-modules individually. WP concatenated to one. Check if `aws-crt` brings its own axios. |
| `aws-crt` | 31.3 KB | 28 | 64.7 KB | 55 | **+33.4 KB** | +106.8% | |
| `@vue/runtime-core` | 25.5 KB | 1 | 58.6 KB | 1 | **+33.1 KB** | +129.5% | |
| `crypto-js` | 31.0 KB | 36 | 62.3 KB | 72 | **+31.3 KB** | +101.1% | **[Vite only]** Vite pulling in more crypto-js modules — likely because some dependency imports the full CJS build while others import individual algorithms. |
| `@vueuse/core` | 34.6 KB | 1 | 4.6 KB | 1 | **−30.0 KB** | −86.7% | **[WP only]** VueUse is properly tree-shaken in Vite — only used composables ship. WP bundles the full dist. Vite wins significantly here. |
| `json2csv` | 23.4 KB | 1 | 52.5 KB | 3 | **+29.1 KB** | +124.5% | **[Vite only]** json2csv ships CommonJS — Vite resolves it differently and pulls in helpers + transforms separately. Consider lazy-importing since it's likely only used on export actions. |
| `js-sdsl` | 3.7 KB | 7 | 24.8 KB | 21 | **+21.1 KB** | +574.5% | |
| `@codemirror/language` | 13.3 KB | 1 | 33.1 KB | 3 | **+19.8 KB** | +149.0% | |
| `@codemirror/state` | 15.1 KB | 1 | 34.3 KB | 1 | **+19.2 KB** | +127.7% | |
| `vuedraggable` | 17.6 KB | 1 | 36.6 KB | 3 | **+19.0 KB** | +107.8% | |
| `js-beautify` | 33.4 KB | 4 | 50.2 KB | 49 | **+16.8 KB** | +50.3% | **[Vite only]** Webpack bundled to 4 concatenated modules; Vite walks all 49 individual files. Consider lazy-importing — code beautification is typically triggered on demand. |
| `@vue/compiler-core` | 24.6 KB | 1 | 38.7 KB | 1 | **+14.1 KB** | +57.3% | |
| `d3-geo` | 12.8 KB | 58 | — | 0 | **−12.8 KB** | −100.0% | |
| `sortablejs` | 14.6 KB | 1 | 27.3 KB | 2 | **+12.8 KB** | +87.4% | |
| `vue-router` | 10.5 KB | 2 | 22.6 KB | 2 | **+12.1 KB** | +115.3% | |
| `buffer` | 13.1 KB | 2 | 25.1 KB | 4 | **+12.0 KB** | +91.5% | |
| `amazon-quicksight-embedding-sdk` | 20.1 KB | 20 | 31.4 KB | 41 | **+11.3 KB** | +56.5% | |
| `cropperjs` | 12.1 KB | 2 | 23.1 KB | 2 | **+10.9 KB** | +90.1% | |
| `aws-iot-device-sdk-v2` | 7.4 KB | 10 | 17.8 KB | 21 | **+10.3 KB** | +139.2% | |
| `robust-predicates` | 9.8 KB | 6 | — | 0 | **−9.8 KB** | −100.0% | |
| `highcharts` | 160.7 KB | 7 | 170.4 KB | 21 | **+9.7 KB** | +6.0% | **[Fixable]** Both bundlers ship the full Highcharts. Fix: import only the modules you use (`import Highcharts from "highcharts/highcharts"`) instead of the whole dist. Saves ~80–100 KB gzip on both. |
| `mqtt` | 13.3 KB | 12 | 23.0 KB | 14 | **+9.7 KB** | +72.5% | |
| `@babel/runtime` | 9.4 KB | 44 | — | 0 | **−9.4 KB** | −100.0% | |
| `d3-shape` | 8.2 KB | 60 | — | 0 | **−8.2 KB** | −100.0% | |
| `uuid` | 7.4 KB | 21 | 15.1 KB | 40 | **+7.7 KB** | +104.2% | |
| `d3-selection` | 4.0 KB | 53 | 11.7 KB | 48 | **+7.7 KB** | +189.9% | |
| `lodash.isequal` | 3.6 KB | 1 | 10.9 KB | 2 | **+7.3 KB** | +205.9% | |
| `lodash.clonedeep` | 3.1 KB | 1 | 10.2 KB | 2 | **+7.0 KB** | +223.8% | |
| `punycode` | 2.6 KB | 2 | 9.3 KB | 4 | **+6.7 KB** | +261.2% | |
| `fast-diff` | 2.9 KB | 1 | 9.6 KB | 1 | **+6.7 KB** | +228.9% | |
| `string_decoder` | 1.1 KB | 1 | 7.8 KB | 6 | **+6.7 KB** | +587.9% | |
| `async` | 7.4 KB | 1 | 14.0 KB | 1 | **+6.6 KB** | +89.5% | |
| `d3-transition` | 3.7 KB | 29 | 9.5 KB | 27 | **+5.8 KB** | +156.7% | |
| `@codemirror/autocomplete` | 13.0 KB | 1 | 18.6 KB | 2 | **+5.6 KB** | +43.1% | |
| `diff` | 10.8 KB | 19 | 5.3 KB | 1 | **−5.5 KB** | −50.9% | |
| `@vue/runtime-dom` | 10.2 KB | 1 | 15.5 KB | 2 | **+5.4 KB** | +52.7% | |
| `@vueuse/shared` | 7.2 KB | 1 | 1.9 KB | 1 | **−5.3 KB** | −73.5% | |
| `@codemirror/commands` | 9.3 KB | 1 | 14.4 KB | 1 | **+5.1 KB** | +55.0% | |
| `@lezer/lr` | 8.8 KB | 1 | 13.7 KB | 1 | **+4.9 KB** | +56.4% | |
| `@lezer/highlight` | 2.9 KB | 1 | 7.8 KB | 1 | **+4.9 KB** | +168.4% | |
| `@vue/reactivity` | 6.5 KB | 1 | 11.3 KB | 1 | **+4.8 KB** | +74.1% | |
| `@codemirror/lang-sql` | 12.9 KB | 1 | 8.2 KB | 1 | **−4.8 KB** | −36.9% | |
| `url` | 2.6 KB | 1 | 7.1 KB | 2 | **+4.4 KB** | +168.4% | |
| `mqtt-packet` | 8.7 KB | 7 | 12.9 KB | 9 | **+4.2 KB** | +48.1% | |
| `@codemirror/search` | 6.9 KB | 1 | 10.9 KB | 1 | **+4.0 KB** | +57.7% | |
| `d3-array` | 5.5 KB | 61 | 1.5 KB | 6 | **−3.9 KB** | −72.0% | |
| `@floating-ui/dom` | 3.1 KB | 1 | 6.7 KB | 1 | **+3.7 KB** | +120.0% | |
| `cron-parser` | 3.9 KB | 3 | 7.5 KB | 4 | **+3.7 KB** | +94.1% | |
| `d3-scale-chromatic` | 3.6 KB | 47 | — | 0 | **−3.6 KB** | −100.0% | |
| `parchment` | 4.3 KB | 1 | 7.8 KB | 1 | **+3.5 KB** | +82.5% | |
| `d3-format` | 1.7 KB | 16 | 5.2 KB | 15 | **+3.5 KB** | +206.1% | |
| `d3-quadtree` | 1.6 KB | 15 | 4.9 KB | 14 | **+3.3 KB** | +212.5% | |
| `turndown` | 4.0 KB | 1 | 7.2 KB | 1 | **+3.2 KB** | +80.4% | |
| `@ctrl/tinycolor` | 6.4 KB | 10 | 9.6 KB | 11 | **+3.2 KB** | +49.7% | |
| `@popperjs/core` | 10.4 KB | 2 | 7.5 KB | 1 | **−2.9 KB** | −28.1% | |
| `d3-delaunay` | 2.9 KB | 5 | — | 0 | **−2.9 KB** | −100.0% | |
| `d3-time-format` | 2.7 KB | 5 | — | 0 | **−2.7 KB** | −100.0% | |
| `moment-timezone` | 36.5 KB | 3 | 39.2 KB | 7 | **+2.6 KB** | +7.3% | |
| `events` | 1.1 KB | 1 | 3.8 KB | 2 | **+2.6 KB** | +232.6% | |
| `async-validator` | 5.0 KB | 1 | 7.6 KB | 1 | **+2.6 KB** | +51.7% | |
| `d3-brush` | 2.5 KB | 5 | — | 0 | **−2.5 KB** | −100.0% | |
| `@vue/compiler-dom` | 2.9 KB | 1 | 5.4 KB | 2 | **+2.5 KB** | +87.6% | |
| `quill-delta` | 3.5 KB | 4 | 5.8 KB | 9 | **+2.4 KB** | +68.9% | |
| `vuex` | 4.8 KB | 1 | 7.2 KB | 1 | **+2.4 KB** | +49.3% | |
| `dayjs` | 6.7 KB | 9 | 9.1 KB | 27 | **+2.4 KB** | +35.2% | |
| `d3-scale` | 4.4 KB | 23 | 2.1 KB | 6 | **−2.3 KB** | −52.2% | |
| `d3-interpolate` | 2.2 KB | 26 | 4.5 KB | 15 | **+2.3 KB** | +102.3% | |
| `d3-zoom` | 2.4 KB | 6 | 4.6 KB | 5 | **+2.3 KB** | +95.2% | |
| `delaunator` | 2.1 KB | 1 | — | 0 | **−2.1 KB** | −100.0% | |
| `util` | 4.4 KB | 3 | 6.4 KB | 5 | **+2.1 KB** | +47.3% | |
| `vue-virtual-scroller` | 6.5 KB | 2 | 8.5 KB | 2 | **+2.0 KB** | +31.7% | |
| `@tinymce/tinymce-vue` | 2.2 KB | 6 | 4.2 KB | 5 | **+2.0 KB** | +91.8% | |
| `jsoneditor` | 270.4 KB | 1 | 272.3 KB | 4 | **+1.8 KB** | +0.7% | |
| `@vue/shared` | 6.8 KB | 1 | 8.2 KB | 2 | **+1.4 KB** | +20.2% | |
| `d3-hierarchy` | 5.1 KB | 34 | 6.3 KB | 21 | **+1.3 KB** | +24.7% | |
| `exceljs` | 254.9 KB | 1 | 256.1 KB | 3 | **+1.2 KB** | +0.5% | |
| `tippy.js` | 11.4 KB | 2 | 10.2 KB | 2 | **−1.2 KB** | −10.4% | |
| `@floating-ui/core` | 4.0 KB | 1 | 5.1 KB | 1 | **+1.1 KB** | +27.2% | |
| `marked` | 12.1 KB | 1 | 12.6 KB | 1 | **+0.5 KB** | +4.0% | |
| `papaparse` | 6.9 KB | 1 | 7.3 KB | 3 | **+0.4 KB** | +5.4% | |
| `@codemirror/lint` | 6.0 KB | 1 | 6.2 KB | 1 | **+0.2 KB** | +3.5% | |

## Vendor chunks

| Package | Webpack gzip | Vite gzip | Δ gzip | Status |
|---|---:|---:|---:|---|
| `element-plus` | 493.1 KB | 552.6 KB | +59.5 KB (+12%) | Similar — Vite +13%, unplugin-vue-components will fix |
| `lodash-es` | 59.0 KB | 104.0 KB | +44.9 KB (+76%) | Similar — Vite +76%, 2 CJS stragglers remain |
| `moment+timezone` | 169.4 KB | 75.7 KB | −93.7 KB (−55%) | Vite wins — only loads moment.js |
| `vue ecosystem` | *in app.js* | 170.6 KB | — | Split out — Vite only chunk |
| `axios` | 23.3 KB | 58.4 KB | +35.1 KB (+151%) | WP wins — nested aws-crt/axios duplicate |
| `@vueuse/core` | 34.6 KB | 4.6 KB | −30.0 KB (−87%) | Vite wins — tree-shakes properly |
| `@element-plus/icons-vue` | 50.6 KB | 6.1 KB | −44.5 KB (−88%) | Vite wins — already on-demand |
| `core-js (polyfills)` | 107.1 KB | 0 | −107.1 KB (−100%) | Vite wins — targets modern browsers |
| `lottie-web` | 76.2 KB | 116.5 KB | +40.3 KB (+53%) | WP wins — Vite bundles extra helpers |
| `highcharts` | 160.7 KB | 170.4 KB | +9.7 KB (+6%) | Similar — needs lazy-import on both |

## Top 20 Webpack chunks

| Name | Stat | Parsed | Gzip |
|---|---:|---:|---:|
| `app.7146967371c8340e8b79.js` | 15.95 MB | 7.90 MB | 2.18 MB |
| `1207.ebcfff9542fb434c5a60.js` | 1.04 MB | 1.03 MB | 272.2 KB |
| `actions.93a6f90ac19d42727fdc.js` | 1.84 MB | 935.6 KB | 199.1 KB |
| `bots.48bba94dc8bf5d1f8fd1.js` | 1.62 MB | 738.1 KB | 171.5 KB |
| `actionsV2.e6a86dd4f7a0b8f68283.js` | 1.00 MB | 471.3 KB | 107.8 KB |
| `analytics.7b367724db5e22e479f5.js` | 932.6 KB | 415.7 KB | 92.7 KB |
| `7973.bc941159c6e7a971eaca.js` | 697.5 KB | 282.2 KB | 92.6 KB |
| `settings-integration-manage.529d955912ab68f6e853.js` | 1.04 MB | 482.7 KB | 88.1 KB |
| `8192.058da1f032f3a4b3fe54.js` | 798.9 KB | 415.4 KB | 86.4 KB |
| `1046.dbfd2f9291f6e99eda47.js` | 846.5 KB | 264.5 KB | 79.2 KB |
| `9891.8092caae1d83692f026f.js` | 625.5 KB | 305.4 KB | 76.2 KB |
| `7912.056bebd7d35bc9e6d8c9.js` | 577.9 KB | 299.9 KB | 62.4 KB |
| `answers.d6d60e3b44a9e55d83df.js` | 460.1 KB | 247.9 KB | 53.7 KB |
| `training-intents-list.faee9d552581b2b34170.js` | 454.0 KB | 235.4 KB | 52.3 KB |
| `conversation-viewer.942e4df8f3b5c92fe546.js` | 496.7 KB | 220.1 KB | 51.6 KB |
| `settings-conversational-os.f0af7c5c8643fc3b8311.js` | 386.0 KB | 191.9 KB | 39.6 KB |
| `settings-knowledge-setup.194f0cc7174b07a7815f.js` | 332.1 KB | 166.7 KB | 37.4 KB |
| `settings-answer-ai-sources.34bf38b0670cbdd3cef7.js` | 359.9 KB | 183.1 KB | 35.8 KB |
| `2786.89e0c7e853a6f7981f8e.js` | 323.0 KB | 154.3 KB | 34.2 KB |
| `training.7ed76b43c79038f8d0e6.js` | 326.6 KB | 156.0 KB | 34.1 KB |

*Total: 358 Webpack chunks*

## Top 20 Vite chunks

| Name | Rendered | Gzip | Brotli |
|---|---:|---:|---:|
| `assets/index.Bgogl-tF.js` | 7.50 MB | 1.94 MB | 1.63 MB |
| `assets/vendor-element-plus.Dxb9WfUy.js` | 1.79 MB | 615.6 KB | 528.4 KB |
| `assets/Vue3Jsoneditor.C2R1tQRv.js` | 1.03 MB | 273.9 KB | 225.7 KB |
| `assets/IntentCreate.D4slnF8E.js` | 1.12 MB | 249.2 KB | 214.9 KB |
| `assets/index.BPSJH1NS.js` | 568.0 KB | 143.4 KB | 122.8 KB |
| `assets/vendor-vue.DVhtgP-Y.js` | 574.5 KB | 139.1 KB | 118.1 KB |
| `assets/LottieStar.B73AsKXU.js` | 693.0 KB | 119.7 KB | 94.6 KB |
| `assets/index.Dvza6Qq8.js` | 384.0 KB | 113.5 KB | 98.8 KB |
| `assets/vendor-lodash.BOT--99m.js` | 207.3 KB | 104.0 KB | 85.4 KB |
| `assets/QnaPanel.DybpMGqb.js` | 317.5 KB | 99.8 KB | 85.5 KB |
| `assets/Manage.DA4tlRDR.js` | 515.5 KB | 86.1 KB | 73.3 KB |
| `assets/vendor-moment.BtDiMPlr.js` | 901.6 KB | 75.7 KB | 59.1 KB |
| `assets/DeviceBotPreview.CRRb3tY-.js` | 322.2 KB | 70.7 KB | 61.0 KB |
| `assets/vuedraggable.umd.C1noB0Or.js` | 281.2 KB | 64.0 KB | 53.7 KB |
| `assets/vendor-axios.BRM_6ZEt.js` | 166.8 KB | 58.4 KB | 50.0 KB |
| `assets/AnswersList.zJ8ZrR0Q.js` | 295.9 KB | 57.5 KB | 49.2 KB |
| `assets/IntentsList.Ce8O4gHv.js` | 363.2 KB | 57.1 KB | 48.2 KB |
| `assets/index.DyIuHlTD.js` | 178.4 KB | 50.5 KB | 43.9 KB |
| `assets/QuicksightDashboard.VmZNkB-Q.js` | 161.8 KB | 50.3 KB | 42.5 KB |
| `assets/index.q9N2XNC5.js` | 233.7 KB | 47.2 KB | 40.6 KB |

*Total: 487 Vite chunks*
