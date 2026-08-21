# AI Development Lifecycle

R[AI]DAR uses an evidence-led AIDLC: AI may accelerate delivery, but every material change remains attributable, testable, reviewable, and reversible.

```mermaid
flowchart LR
    ISSUE[Issue and evidence] --> DESIGN[Scope, risk and cost]
    DESIGN --> BUILD[Short-lived branch]
    BUILD --> VERIFY[Tests and security checks]
    VERIFY --> REVIEW[Pull request review]
    REVIEW --> RELEASE[Squash merge and deploy]
    RELEASE --> OBSERVE[Telemetry and follow-up]
```

## Working agreement

1. Start material work from an Issue or Project item.
2. Record intended outcome, evidence, risk, provider-cost impact, and rollback path.
3. Use a short-lived branch and pull request against `main`.
4. Mock paid providers and GetXAPI during routine development.
5. Resolve required checks and human review before merge.
6. Verify the deployment and monitor the next relevant pipeline run.

The scheduled data publisher is a narrow exception: it may write only validated generated artifacts through its reviewed deploy-key bypass. Human-authored code and configuration still follow the pull-request path.

See the [full AIDLC policy](https://github.com/BlockFrame/wiredframe-radar/blob/main/docs/ai-development-lifecycle.md) and [[Contributing]].
