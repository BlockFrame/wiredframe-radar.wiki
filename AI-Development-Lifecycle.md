# AI Development Lifecycle

Wiredframe Radar uses an AI Development Lifecycle (AIDLC) that keeps fast AI-assisted delivery reviewable and auditable.

```mermaid
flowchart LR
    I[Issue or observation] --> S[Scope and acceptance criteria]
    S --> B[Branch and implementation]
    B --> V[Tests, security and artifact validation]
    V --> R[Pull request review]
    R --> D[Deploy and monitor]
    D --> I
```

## Working agreement

1. Capture work through an Issue or Project item, including intended outcome and risk.
2. Keep implementation changes traceable to a branch and pull request.
3. Run proportionate automated checks before merge.
4. Review security-sensitive, workflow and model-routing changes explicitly.
5. Monitor deployment and the next scheduled pipeline after release.

The daily pipeline may publish only validated generated report artifacts. Stronger PR enforcement is introduced once the automated publisher has an explicit, reviewed bypass or is migrated to a PR-based delivery flow.

See the [full AIDLC policy](https://github.com/BlockFrame/wiredframe-radar/blob/main/docs/ai-development-lifecycle.md).
