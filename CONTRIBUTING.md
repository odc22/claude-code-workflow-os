# Contributing to Workflow OS

Thank you for considering a contribution. This project is a collection of practical, reusable process patterns for AI-assisted software development. The best contributions make the methodology **more useful, more honest, or clearer** — not longer.

## Ways to contribute

### 1. Report an issue
Open a GitHub issue if you find:
- A pattern that doesn't hold up in real use, or a case where it backfires.
- An unclear, contradictory, or outdated doc.
- A broken link, a typo, or a confusing example.

Use the issue templates when they fit. Keep reports concrete: what you tried, what you expected, what actually happened.

### 2. Suggest a workflow improvement
Have a better handoff format, verification habit, or memory pattern? Open a **Workflow improvement** issue first and describe:
- The problem the current approach causes.
- Your proposed change.
- Where you've actually used it (even informally) and how it went.

We prefer patterns that are **battle-tested over invented**. "I tried this on a real project and it helped because X" beats "this seems cleaner."

### 3. Contribute docs or examples
Documentation and realistic examples are the core of this project. Good doc/example PRs:
- Stay tool-agnostic where possible (Claude Code and Codex are fine to reference; don't hard-couple to one).
- Use a **generic, invented project** for examples (e.g. a small API or CLI). Never paste real private code, client work, or personal data.
- Match the existing voice: direct, concrete, no filler.

## Verification expectations

This project is *about* verification, so contributions are held to the same bar:
- If you change a checklist or template, show it working on a concrete (possibly invented) scenario in the PR description.
- If you claim a pattern helps, say **how you know** — from real use, not intuition alone.
- Don't assert something is "done" or "tested" unless it actually is. Honest "this part is unverified" is always acceptable and welcome.

## Pull request process

1. Fork the repo and create a branch (`docs/better-handoff-example`, `fix/broken-link`, etc.).
2. Make a focused change. One idea per PR is easier to review than a sweeping rewrite.
3. Fill out the pull request template honestly — including the verification section.
4. Be ready to iterate. Review here is collaborative, not adversarial.

## Respectful collaboration

- Assume good faith. Everyone here is trying to make agent-assisted work more reliable.
- Critique the pattern, not the person.
- Disagreement is fine and useful; be specific and kind about it.
- Small, kind, concrete feedback moves this project forward faster than grand redesigns.

## What not to include

- Secrets, tokens, API keys, `.env` contents, or credentials of any kind.
- Real private codebases, client work, or personal data in examples.
- Vendor-specific internals that only apply to one closed setup.

By contributing, you agree that your contributions are licensed under the project's [MIT License](LICENSE).
