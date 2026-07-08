# Claude Code Readiness

How to prepare a repository so that AI coding agents (Claude Code, Codex, and similar) can work in it **effectively and safely**. A repo that's "agent-ready" gets better output with less back-and-forth, and is far less likely to leak secrets or accumulate fake progress.

This is a checklist you can run once per repo, then maintain.

---

## 1. A clear project instructions file

The highest-value single artifact. A `CLAUDE.md` / `AGENTS.md` at the repo root that the agent reads every session. It should answer, concisely:

- **How do I build, run, and test this?** The exact commands. If there's one command that proves the app works (a smoke test, a dev server, a canonical example), name it.
- **What's the layout?** Top-level directories and what lives where.
- **What are the hard constraints?** Things the agent must never do ("don't edit generated files in `dist/`", "money is integer cents", "don't add dependencies without asking").
- **What working principles apply?** Inline or link [agent-workflow-principles.md](agent-workflow-principles.md).

Keep it tight — it's loaded every session, so every line is paid for repeatedly. Load-bearing facts only.

## 2. A defined "verify" command

Agents verify far better when there's an obvious way to. Provide at least one:

- A test command (`npm test`, `pytest`, `go test ./...`).
- A smoke/health command that proves the thing actually runs end-to-end, not just compiles.
- For UI, a way to render and screenshot the result.

Document it in the instructions file, and expect the agent to *use* it before claiming done. See [verification-first-development.md](verification-first-development.md).

## 3. Secret hygiene from the first commit

Before an agent — or anyone — works in the repo, and *especially* before it goes public:

- A strong `.gitignore` covering `.env*`, key/certificate files, local settings, build output.
- **No secrets in the tree or in history.** Audit both. See [`workflow-checklists/secret-safety-checklist.md`](../workflow-checklists/secret-safety-checklist.md).
- Secrets in environment variables or a secrets manager, never hard-coded.
- If a secret was ever committed, rotate it and remove it from history — don't just delete the current copy.

An agent will happily read and echo whatever is in the repo. Assume anything committed can surface in output.

## 4. Scoped, legible structure

Agents navigate a clean repo better:

- Group by feature or domain where practical, so a task maps to a small set of files.
- Keep generated/vendored code (`node_modules/`, `dist/`, `build/` output) out of the tracked tree.
- Name things for what they are. Descriptive filenames are cheap search targets.

## 5. Permissions and tooling hygiene

- Keep the agent's toolchain lean — only the MCP servers / plugins the work needs. Unused tools cost context and add surface.
- Scope permissions deliberately. Prefer explicit allow-lists over blanket "yes to everything," especially for anything that writes, deletes, or reaches the network.
- For anything irreversible or outward-facing (publishing, deleting, deploying), keep a human confirmation in the loop.

## 6. A continuity mechanism

Decide, before you need it, how work will carry across sessions:

- A handoff convention — a `HANDOFF.md` or stage reports (see [multi-session-handoffs.md](multi-session-handoffs.md)).
- A memory approach for durable facts (see [project-memory-patterns.md](project-memory-patterns.md)).

Even a one-line "here's where I left off" beats a cold restart.

## 7. Honest documentation

- A README that says what the project *actually is and does* — not what you hope it becomes. An agent (and a human) will trust and rely on the README; if it overstates, both build on sand.
- Mark scaffolds, stubs, and unfinished areas as such. "This module is a stub" saves an agent from treating it as working.

---

## The readiness checklist

Copy this into an issue or a checklist and run it per repo:

- [ ] Project instructions file exists (`CLAUDE.md` / `AGENTS.md`) with build/run/test commands.
- [ ] Hard constraints and "never do this" rules are written down.
- [ ] At least one concrete **verify** command is documented and works.
- [ ] `.gitignore` covers secrets, local settings, and build output.
- [ ] No secrets in the working tree.
- [ ] No secrets anywhere in git history.
- [ ] Generated/vendored code is not tracked.
- [ ] Repo structure is legible; files are named for what they are.
- [ ] Agent toolchain/permissions are scoped to what's needed.
- [ ] A handoff/continuity convention is chosen.
- [ ] A memory approach for durable facts is chosen.
- [ ] README honestly describes current state; stubs are marked.

Run it once to get ready, and re-check the secret items every time before making a repo public.
