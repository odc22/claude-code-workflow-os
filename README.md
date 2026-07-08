# Workflow OS

**An open-source workflow system for long-running Claude Code, Codex, and AI-assisted software projects.**

Status: **early, actively developed.** Extracted from real multi-session software work. No large user base is claimed — this is a practical process toolkit meant to be read, forked, adapted, and reused.

---

## Why this exists

AI coding agents (Claude Code, Codex, and similar) are genuinely powerful, but *serious* projects — the ones that run across many sessions, weeks, and context windows — tend to fail in the same recurring ways:

- **Context loss** between sessions. The agent forgets what was decided, what was already tried, and why.
- **Unclear handoffs.** When one session ends (or a context window fills), the next session restarts cold and re-derives — or contradicts — earlier work.
- **Fake completion.** "Done" is claimed from a scaffold, a passing type-check, or a green test that never exercised the real path.
- **Weak verification.** Nobody actually drove the feature end-to-end, so regressions ship quietly.
- **No durable memory.** Hard-won facts (constraints, gotchas, dead ends) live only in a chat log that gets cleared.

None of these are model problems. They are **process** problems. Workflow OS is a small, honest, reusable process layer for solving them.

## What problem it solves

It gives a long-running, AI-assisted project the connective tissue a solo chat session lacks:

- A shared definition of **"done" that means verified**, not asserted.
- A repeatable **handoff format** so any session (or any teammate) can pick up cleanly.
- **Project memory** patterns so decisions and dead ends survive a `/clear`.
- **Readiness conventions** that make a repo pleasant and safe for coding agents to work in.

## What it provides

- **Principles** — a compact set of working rules for agent-assisted development (`docs/agent-workflow-principles.md`).
- **Verification-first development** — how to make completion claims trustworthy (`docs/verification-first-development.md`).
- **Multi-session handoffs** — how to end and resume work without losing the thread (`docs/multi-session-handoffs.md`).
- **Project memory patterns** — durable, low-noise memory across sessions (`docs/project-memory-patterns.md`).
- **Claude Code readiness** — how to prepare a repo so agents work well and safely in it (`docs/claude-code-readiness.md`).
- **Reusable prompts** (`prompts/`), **worked examples** (`examples/`), and **checklists** (`workflow-checklists/`) you can copy directly into your own project.

## Who it is for

- Developers using Claude Code, Codex, or similar agents on **real, long-lived** codebases (not one-off scripts).
- Solo builders who work across many sessions and lose continuity between them.
- Small teams who want a shared, lightweight discipline for agent-assisted work.
- Anyone tired of "it's done" turning out to mean "it compiles."

It is tool-agnostic in spirit. The examples reference Claude Code and Codex because that's where it was forged, but the patterns apply to any capable coding agent.

## Repository structure

```
.
├── README.md
├── LICENSE                     # MIT
├── CONTRIBUTING.md
├── SECURITY.md
├── docs/                       # the methodology, one topic per file
│   ├── agent-workflow-principles.md
│   ├── verification-first-development.md
│   ├── multi-session-handoffs.md
│   ├── project-memory-patterns.md
│   └── claude-code-readiness.md
├── prompts/                    # copy-paste prompt templates
│   ├── session-start.md
│   ├── implementation-handoff.md
│   └── verification-gate.md
├── examples/                   # filled-in, realistic artifacts
│   ├── stage-report.example.md
│   ├── handoff.example.md
│   └── project-memory.example.md
├── workflow-checklists/        # short, printable checklists
│   ├── pre-session-checklist.md
│   ├── verification-checklist.md
│   ├── handoff-checklist.md
│   └── secret-safety-checklist.md
└── .github/
    ├── ISSUE_TEMPLATE/
    └── pull_request_template.md
```

## Getting started

There is nothing to install — this is a documentation and convention toolkit. To adopt it:

1. **Read `docs/agent-workflow-principles.md`.** It's the spine; everything else supports it.
2. **Pick one pattern to try first.** For most projects, start with **verification-first development** — it produces the biggest trust improvement fastest.
3. **Copy a template into your repo.** Drop a `HANDOFF.md` from `examples/handoff.example.md`, or a stage report from `examples/stage-report.example.md`, and start filling it in at the end of your next session.
4. **Add a project instructions file** (e.g. `CLAUDE.md` / `AGENTS.md`) using `docs/claude-code-readiness.md` as a guide, so your agent inherits these habits automatically.
5. **Adapt freely.** These are conventions, not a framework. Rename things, cut what you don't need.

## Honest status

This is early software-process work. It has **not** accumulated a large external user base, downloads, or dependents, and this repository makes no such claim. Its value is in the **quality and reusability of the process**, extracted from real multi-session builds and written to be adopted by others. It is public specifically so it can be inspected, critiqued, forked, and improved.

## Contributing

Contributions are welcome — especially real-world corrections, additional patterns, and better examples. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Security

Please do not commit secrets to any project that adopts these patterns, and do not include sensitive data in issues. See [SECURITY.md](SECURITY.md).

## License

[MIT](LICENSE) © 2026 Onel David.
