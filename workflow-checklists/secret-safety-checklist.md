# Secret-Safety Checklist (pre-publish audit)

Run this **before making any repository public** — and it's good hygiene even for private repos an agent works in. Making a repo public exposes the **entire git history**, not just the current files.

See also [`SECURITY.md`](../SECURITY.md) and [`docs/claude-code-readiness.md`](../docs/claude-code-readiness.md).

## Scan the working tree
- [ ] No `.env` / `.env.*` files committed.
- [ ] No key/cert files: `*.pem`, `*.p12`, `*.key`, `*.pfx`, `*.mobileprovision`, `id_rsa`, `id_ed25519`.
- [ ] No local databases with real data: `*.sqlite`, `*.db`.
- [ ] No hard-coded credentials: search for `TOKEN`, `SECRET`, `API_KEY`, `PASSWORD`, `PRIVATE_KEY`, `client_secret`, provider key prefixes (e.g. `sk-`, `ghp_`, `AKIA`), `BEGIN RSA/OPENSSH PRIVATE KEY`.

## Scan the whole history (not just HEAD)
- [ ] Grep the full history for the same patterns — a secret committed then "deleted" is still public in history.
- [ ] Check for sensitive files that were ever added and later removed.

Example sweeps (adapt to your tools):
```bash
# current tree
git grep -inE 'sk-|ghp_|AKIA|BEGIN (RSA|OPENSSH) PRIVATE KEY|client_secret|api[_-]?key' -- . ':!*.lock'

# full history
git log --all -p | grep -inE 'sk-|ghp_|AKIA|BEGIN (RSA|OPENSSH) PRIVATE KEY|client_secret'

# files ever added with sensitive extensions
git log --all --pretty=format: --name-only --diff-filter=A | sort -u \
  | grep -iE '\.(env|pem|p12|key|mobileprovision|sqlite|db)$'
```

## Personal / private content (not secrets, but think before publishing)
- [ ] No personal notes, journals, or private planning material.
- [ ] No unreleased product strategy or internal roadmap you don't want public.
- [ ] No private absolute paths / usernames you'd rather not expose (cosmetic, but easy to redact).
- [ ] No third-party private data, client work, or licensed content.

## `.gitignore`
- [ ] Covers `.env*`, key/cert files, local settings, and build/vendored output — and did so *from the first commit* (check history, not just now).

## If a secret is found
- [ ] **Rotate it immediately** — assume it's compromised the moment it was pushed.
- [ ] Remove it from history (history rewrite) — deleting the current copy is not enough.
- [ ] Only then proceed toward making the repo public.

## Verdict
- [ ] **Safe to publish: yes / no** — and if no, list exactly what must be removed or redacted first.
