# Security

> **Do not open a public Issue for a suspected vulnerability, credential exposure, or data-security concern.**

Use [GitHub private vulnerability reporting](https://github.com/BlockFrame/wiredframe-radar/security/advisories/new) and include impact, reproduction steps, affected paths or deployments, and a suggested remediation when available.

## Security boundaries

- Never commit API keys, provider tokens, raw production prompts, checkpoints, or sensitive responses.
- Routine tests must mock paid providers and GetXAPI.
- Third-party content is untrusted input and must remain separated from system instructions.
- Model-routing, billing, workflow, evidence-contract, and publishing-gate changes require explicit review.
- Actions are SHA-pinned; dependency review, Dependabot, secret scanning, push protection, and CodeQL provide independent controls.
- `main` disallows force pushes and deletion; validated automation uses a narrowly scoped deploy-key bypass.

The canonical policy is [`.github/SECURITY.md`](https://github.com/BlockFrame/wiredframe-radar/blob/main/.github/SECURITY.md). General bugs and operational incidents may use Issues only when they contain no confidential security information.
