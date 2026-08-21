# Sources and Models

## Current collection surface

| Category | Active collection |
|---|---|
| AI News | 43 RSS/Atom feeds, 13 direct pages, Hacker News, and qualifying articles linked from X |
| Research | Hugging Face Daily Papers, AlphaXiv, 20 configured feed routes, and 4 dated hubs |
| Social | 170 X accounts through GetXAPI, queried in groups of at most 20 |
| GitHub Trending | Daily trending repositories as an independent category |

Hacker News is part of AI News. `LinkFollower` is an internal dependency of `NewsGatherer`; direct pages and Hacker News are collected separately and merged into News before deduplication.

## Current model routing

| Workload | Primary | Fallback |
|---|---|---|
| Bulk analysis and utilities | OpenRouter MiniMax M3 | Gemini 3.5 Flash Lite → Gemini 3.1 Flash Lite |
| Ranking and critical synthesis | OpenRouter MiniMax M3 | Gemini 3.6 Flash → NVIDIA GLM 5.2 → Gemini 3.5 Flash → Gemini 3.5 Flash Lite |
| Link enrichment | Deterministic matching | Isolated MiniMax M3 only for unresolved evidence blocks |

OpenRouter promotional pricing is checked before source collection or paid calls. The Wiki records the architecture, while the live source of truth remains [`config/providers.yaml`](https://github.com/BlockFrame/wiredframe-radar/blob/main/config/providers.yaml) and the files under [`config/`](https://github.com/BlockFrame/wiredframe-radar/tree/main/config).

For source-specific routing, exact URLs, and maintenance rules, use the canonical [source inventory](https://github.com/BlockFrame/wiredframe-radar/blob/main/docs/sources.md).
