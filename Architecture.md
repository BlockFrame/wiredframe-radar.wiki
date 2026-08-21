# Architecture

R[AI]DAR is a checkpointed Python pipeline that produces versioned report data for a static SvelteKit application.

```mermaid
flowchart TD
    SOURCES[News, Research, X and GitHub sources] --> GATHER[Collect and normalize]
    GATHER --> ANALYZE[Analyze and rank by category]
    ANALYZE --> SYNTH[Cross-category topics and executive summary]
    SYNTH --> LINKS[Deterministic-first evidence links]
    LINKS --> GATE{Publish gate}
    GATE -->|Valid| DATA[Versioned report data]
    GATE -->|Invalid| KEEP[Keep last good report]
    DATA --> VERCEL[Vercel static deployment]
```

## Core boundaries

| Layer | Responsibility |
|---|---|
| Collection | Retrieve the exact coverage window and record per-source health. |
| Category analysis | Filter, batch-analyze, rank, and summarize News, Research, Social, and GitHub independently. |
| Synthesis | Build current-evidence, cross-category topics and the executive briefing. |
| Enrichment | Attach internal evidence links deterministically, using a model only for unresolved references. |
| Validation | Enforce schema, evidence, fallback-rate, editorial, and numeric quality contracts. |
| Delivery | Commit validated JSON to `main`; Vercel builds and serves the static application. |

Historical summaries are anti-repetition context, never evidence for a current claim. Critical synthesis fails closed; incomplete link enrichment fails open so valid paid output is not discarded.

Read the [versioned architecture documentation](https://github.com/BlockFrame/wiredframe-radar/blob/main/docs/architecture.md) for sequence diagrams, data contracts, and failure boundaries.
