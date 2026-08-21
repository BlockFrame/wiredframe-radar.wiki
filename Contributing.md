# Contributing

R[AI]DAR welcomes code, source maintenance, documentation, tests, issue triage, and design feedback.

## Contribution path

1. Open or reference an Issue for material work.
2. Branch from current `main` using `type/concise-description`.
3. Keep provider calls mocked and add regression coverage for changed behavior.
4. Open a pull request against `main` and review the Vercel Preview.
5. Resolve checks, CODEOWNERS review, and conversations before squash merge.

There is no permanent `dev` branch. `main` is the releasable integration branch; production deploys come from `main`, while pull requests receive non-indexed previews.

## Documentation changes

- Update `docs/sources.md` with source changes.
- Update `docs/architecture.md` when boundaries or data contracts change.
- Update `docs/operations.md` when recovery or publication behavior changes.
- Keep the Wiki concise and link to canonical repository documentation.

Read the [contribution guide](https://github.com/BlockFrame/wiredframe-radar/blob/main/.github/CONTRIBUTING.md), [governance policy](https://github.com/BlockFrame/wiredframe-radar/blob/main/docs/governance.md), and [[AI Development Lifecycle]] before submitting a material change.
