# Architecture

Wiredframe Radar converts a curated set of AI sources into a daily, evidence-linked briefing.

```mermaid
flowchart LR
    A[News, research, social and GitHub sources] --> B[Collection and normalization]
    B --> C[Deduplication and relevance ranking]
    C --> D[LLM analysis and topic synthesis]
    D --> E[Evidence-link enrichment and quality checks]
    E --> F[Validated report artifacts]
    F --> G[GitHub Pages data repository]
    G --> H[Vercel production site]
```

## Design principles

- **Evidence first.** Every published insight should resolve to current source items.
- **Fail safely.** Validation protects publication, while observability makes partial failures visible.
- **Deterministic where possible.** Source identity, dates and artifact validation do not rely on model judgement.
- **Cost-aware intelligence.** Model routing is explicit, measured and bounded by task criticality.

For the detailed system design, see the [versioned architecture documentation](https://github.com/BlockFrame/wiredframe-radar/blob/main/docs/architecture.md).
