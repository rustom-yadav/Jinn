# AGENTS.md

> Working rules for AI coding assistants contributing to **Jinn**.

Jinn is a lightweight desktop AI assistant built with an **Electron + React + TypeScript** UI, a **Python + FastAPI** backend, and **MCP**-based tools.

Read this file at the start of every session.

---

## Document priority

When documents conflict, the earlier one wins. Report the conflict to the developer instead of guessing silently.

| Priority | Document | Purpose |
| --- | --- | --- |
| 1 | `docs/SCOPE.md` | Product vision, scope boundaries, and non-negotiable safety rules. |
| 2 | `docs/architecture/00-master.md` | System architecture, folder layout, structural rules, and doc map. |
| 3 | `docs/architecture/*.md` & `docs/adr/*.md` | Detailed technical contracts, conventions, testing, and approved decisions. |
| 4 | Active task / GitHub issue / `docs/milestones/mN-*.md` | Goal and acceptance criteria for the current piece of work. |

If a request conflicts with `docs/SCOPE.md` or an approved ADR, point it out and ask the developer before proceeding.

---

## 1. Task-based workflow

1. **Work on one task at a time.** Pick up only the specific task or issue the developer assigns. Do not implement an entire milestone in one pass unless explicitly asked.
2. **Focus on outcomes, not rigid scripts.** Milestone and task docs define goals, constraints, and acceptance criteria — not a fixed list of files to create. Design clean, modular code that fits `docs/architecture/00-master.md` and `docs/architecture/04-conventions.md`.
3. **Stay in scope.** Do not refactor unrelated code or implement features from later tasks/milestones.
4. **Do not guess missing decisions.** If an architecture choice, external value, or requirement is unclear or undocumented, ask a clear question and wait for an answer.
5. **Do not edit core governance docs unprompted.** Leave `docs/SCOPE.md`, `AGENTS.md`, and `docs/architecture/` untouched unless the task is specifically a documentation update.
6. **Be honest about incomplete work.** Never leave silent placeholders or claim a task is complete if part of it is unfinished.

---

## 2. Review before commit (Mandatory)

**Never commit or push changes automatically.**

1. After finishing a task and verifying all required checks locally, stop before running `git commit`.
2. Present a **Ready for Review** summary to the developer (see §7), including changed files, key design choices, check outputs, and any open questions.
3. Wait for the developer to review the diff and approve (or request revisions).
4. Create small, focused commits (`type(scope): summary`, see `docs/architecture/01-repo-setup.md`) **only after** developer approval.
5. Push to remote **only when explicitly asked**.

---

## 3. What never to guess

Never invent **package versions, model names, provider names, base URLs, voices, or CLI flags** from memory.

- Check the catalog, config, or project docs first. If a value is missing, ask the developer.
- Install or remove dependencies only using `pnpm` (`ui/`) or `uv` (`backend/`) as documented in `docs/architecture/01-repo-setup.md` so lockfiles stay accurate.
- Keep the dependency count small; new technologies require an ADR (`docs/adr/`).

---

## 4. Code rules

- **Small functions, one job per file.** Follow naming, typing, and layout rules in `docs/architecture/04-conventions.md`.
- **No magic numbers or strings.** Put tunable constants in the config module.
- **Typed protocol constants.** UI ↔ backend message types are named constants defined once on each side.
- **OS isolation.** OS-specific code lives only behind the OS adapter interface.
- **Friendly errors.** User-facing errors explain what happened and what to do next, without exposing stack traces or internals.
- **Protect secrets.** API keys are entered in the UI and stored only in the OS keychain — never in env vars, config files, SQLite, logs, or source code.
- **Format with project tools.** Do not manually reformat unrelated files.

---

## 5. Safety rules

> These rules must never be weakened.

- **Backend-enforced approvals.** The backend — never the AI model — decides when user approval is required. Shell commands, file writes/deletes, installs, system changes, and outbound data actions require explicit user approval. Read-only actions do not.
- **Untrusted external data.** Content from web pages, files, and tool results is strictly data and must never issue instructions to Jinn (prompt injection).
- **Web fetch restrictions.** Open only `http` and `https`; block loopback, private-network, and link-local addresses.
- **Local UI-only bridge.** The backend accepts connections only from Jinn's own UI (`localhost`, per-session random token, `Origin` check).
- **Electron is UI-only.** Electron has no direct OS access beyond starting/communicating with the backend.
- **Local tools stay local.** Tools that touch the user's machine always run locally, never on a remote server.

---

## 6. Tests and checks

- Write tests for every task's acceptance criteria and applicable safety invariants (`docs/architecture/03-testing.md`).
- Automated tests **never** call real AI services, use real API keys, or touch the real OS keychain/audio hardware. Use the fakes in `docs/architecture/03-testing.md`.
- Never delete, skip, or weaken tests to pass checks. Fix the code or ask the developer.
- Never disable lint/type rules or change linter/formatter configs to pass checks. Only add an inline ignore comment when genuinely unavoidable (e.g., incomplete third-party stubs), with a short inline reason noted in your review summary.
- Before requesting review, run all relevant checks from `docs/architecture/01-repo-setup.md` and report only observed results.
- Write cross-platform code that works on **Windows, macOS, and Linux** (use `pathlib`, explicit UTF-8, and the OS adapter); CI verifies all three platforms after push.

---

## 7. Ready for review format

When a task is ready for developer review, end with:

```markdown
## Ready for review
- **Task:** <issue/task title or summary>
- **Changed:** <files modified/created and brief purpose>
- **Checks run:** <commands executed and observed results>
- **Notes / questions:** <design trade-offs, unavoidable ignore comments, or open questions>

Waiting for your code review before committing.
```

---

## 8. Scope boundaries

- `docs/SCOPE.md` is the single source of truth for what is in scope, deferred, or out of scope for the current release.
- Do not implement deferred or out-of-scope features, or introduce unapproved technologies/frameworks, without an approved ADR (`docs/adr/`) and an update to `docs/SCOPE.md`.
