# Operations

## Daily briefing runbook

1. The scheduled GitHub Actions workflow collects current source material.
2. It produces, validates and publishes the daily report artifacts.
3. Vercel serves the updated static application.
4. Operators verify workflow status, report freshness and the production page.

## First response to an incident

- Open the failed GitHub Actions run and identify the failed stage.
- Check whether collection, model calls, enrichment, validation or publishing is affected.
- Confirm whether a last-known-good report remains visible in production.
- Create or update an Issue with the run URL, impact, evidence and owner.
- Avoid rerunning paid collection steps until the failure cause is understood.

## Quality and observability

The pipeline records source coverage, model outcomes, validation results and generated artifacts. Operational fixes should include a regression test where feasible.

Useful references:

- [Deployment guide](https://github.com/BlockFrame/wiredframe-radar/blob/main/docs/deployment.md)
- [Getting started](https://github.com/BlockFrame/wiredframe-radar/blob/main/docs/getting-started.md)
- [GitHub Actions workflows](https://github.com/BlockFrame/wiredframe-radar/actions)
