# Security

## Baseline controls

- GitHub secret scanning and push protection are enabled.
- Dependabot security updates and dependency review are enabled.
- CodeQL default setup monitors the repository.
- GitHub Actions are SHA-pinned where third-party actions are used.
- `main` has linear-history protection and disallows force pushes and deletion.

## Reporting and triage

Never commit API keys, tokens or production credentials. Report a suspected vulnerability privately through the repository’s [Security Policy](https://github.com/BlockFrame/wiredframe-radar/security/policy).

Security findings are triaged through GitHub Issues. Current CodeQL findings are tracked before adding them as a merge-blocking gate, so that a gate represents a reviewed risk policy rather than unresolved legacy debt.

See the [repository security policy](https://github.com/BlockFrame/wiredframe-radar/blob/main/.github/SECURITY.md).
