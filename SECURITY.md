# Security Policy

Workflow OS is a documentation and conventions project — it ships no runtime code, no dependencies, and no build. As a result its security surface is small. Most of this policy is about **the projects that adopt these patterns**, because that is where real risk lives.

## No secrets, ever

The single most important rule, and one this toolkit repeats throughout:

- **Never commit secrets** — API keys, tokens, passwords, private keys, `.env` files, credentials, or signing material.
- Keep a strong `.gitignore` from the first commit (`.env*`, key/certificate files, local settings).
- Before making any repository public, **audit its full history** for secrets — not just the current tree. History is public too.
- If a secret is ever committed, treat it as compromised: **rotate it immediately**, then remove it from history.

See [`workflow-checklists/secret-safety-checklist.md`](workflow-checklists/secret-safety-checklist.md) for a practical pre-publish audit.

## Reporting an issue with this repository

If you find a problem with **this repo** (for example, a checklist that could lead someone to leak data, or an example that accidentally contains sensitive-looking content):

- Open a **minimal** GitHub issue that describes the problem **without** including any sensitive details, secrets, or real credentials.
- If the issue itself would require disclosing sensitive information, open a short placeholder issue asking a maintainer to make contact, and share details privately once a channel is established.

Please do not paste real secrets or private data into a public issue to "prove" a point — describe the class of problem instead.

## Maturity and production use

This is **early software-process work**. The patterns here are meant to *increase* safety and reliability, but they are conventions, not guarantees. Before relying on any workflow, checklist, or template from this repository in a production or high-stakes context:

- Review it against your own environment and threat model.
- Adapt it — don't assume a generic checklist covers your specific risks.
- Keep a human in the loop for anything irreversible or outward-facing.

If in doubt, prefer the more cautious reading of any instruction here.
