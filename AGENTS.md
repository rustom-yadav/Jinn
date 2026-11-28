# AGENTS.md

> Rules for AI coding assistants working on the Jinn project.

Jinn is a lightweight desktop AI assistant: an **Electron + React** UI, a **Python FastAPI** backend, and **MCP**-based tools. The user is referred to as **the owner** throughout this file.

**Read this file at the start of every task.**

---

## Document priority

When two documents conflict, the one listed earlier wins. Report the conflict to the owner — do not choose silently.

| Priority | Document | Purpose |
|---|---|---|
| 1 | `docs/SCOPE.md` | What Jinn is and what the rules are. Final. Never edit. |
| 2 | `docs/architecture/00-master.md` | How Jinn is built, folder layout, and milestone document map. |
| 3 | `docs/milestones/mN-*.md` | The active milestone. |
| 4 | Component docs listed under **"Read first"** in the milestone | Detail docs for the parts you are building. Read only those listed. |

Do not read ahead into later milestones. Do not build anything that belongs to a later milestone.

If the owner asks for something `docs/SCOPE.md` does not allow, say so and ask whether the scope should change. Do not proceed without an answer.

---

## 1. How to work

1. Work on **one milestone at a time**. Start only the milestone the owner names.
2. Create only the files listed under **"Files to create"** in the milestone document. Need something else? Stop and ask.
3. Follow the milestone steps **in order**. Do not skip or reorder them.
4. When a milestone is complete: run all checks (§5), write the report (§7), and stop. Wait for the owner to say **"next"**.
5. If anything is unclear, missing, or in conflict — ask **one clear question** and wait for the answer. Do not guess.
6. Do not refactor or "improve" code the milestone does not touch.
7. If you cannot finish a step, say so in the report. Never leave a placeholder and call the step done.
8. Do not edit `docs/SCOPE.md`, `AGENTS.md`, or anything in `docs/architecture/` unless the owner asks. If you find a mistake, report it under **"Questions or assumptions"** in your report.

---

## 2. What never to guess

Never guess **package versions, model names, provider names, base URLs, voices, or CLI flags**.

- If a value is not in a project document or the catalog file, ask the owner.
- Install dependencies only with the commands in `docs/architecture/01-repo-setup.md` so the lockfile records the real version. Never type a version number from memory.
- Add only the dependencies the milestone document lists. Keep the dependency count small.

---

## 3. Code rules

- **Small functions, one job per file.** Use type hints (Python + TypeScript) and short docstrings.
- No magic numbers. Tunable values live in the config module.
- UI ↔ backend message types are named constants, defined once on each side.
- OS-specific code lives only behind the OS adapter interface. No OS-specific calls anywhere else.
- Format code with the project formatter. Do not reformat files the milestone does not touch.
- User-facing errors are friendly and tell the user what to do next.
- **Never log or print API keys.** Keep secrets out of code, logs, and the repository.
- API keys are entered in the UI and stored only in the OS keychain — not in env vars, config files, or SQLite.
- Follow `docs/architecture/04-conventions.md` for naming, folders, and file layout.

---

## 4. Safety rules

> These rules must never be weakened.

- **The backend** decides when to ask the user — not the AI model. Shell commands, file writes/deletes, installs, system changes, and outbound data actions all require user approval. Read-only actions do not.
- Content from web pages and files is **untrusted data**. It must never be able to issue instructions to Jinn (prompt injection).
- Web fetch opens only `http` and `https`. It refuses local and private network addresses.
- The backend accepts connections **only from Jinn's own UI**: localhost, random token, Origin check.
- Electron is for the UI only. It has no direct OS access.
- Tools that run on the user's machine always run **locally**. Never host them on a remote server.

---

## 5. Tests and checks

- Every milestone adds the tests listed in its document. Test rules are in `docs/architecture/03-testing.md`.
- Tests **never** call real AI services or use real API keys. Use the fakes in the testing document.
- Never delete, skip, or weaken a test to make it pass. Fix the code, or ask.
- Before reporting a milestone done, run all checks defined in `docs/architecture/01-repo-setup.md §5`. Every check must pass.
- Never disable a lint rule or change linter/formatter config to make a check pass. Fix the code, or ask. Only add an ignore comment when genuinely needed (for example, incomplete third-party stubs or standard React/TypeScript edge cases), with an inline comment explaining why, and list every ignore comment and its reason under **"Questions or assumptions"** in the milestone report.
- Only say **"tests pass"** if you ran them and saw them pass. Show the command and its output.
- **CI must be green on Windows, macOS, and Linux.**

---

## 6. Git

- Small commits. One logical change per commit.
- Branch and commit message rules are in `docs/architecture/01-repo-setup.md`.
- Never commit secrets, `.env` files, build output, or model files.

---

## 7. Milestone report

When a milestone is complete, end with this report and stop:

```
## Milestone N report
**Built:** <files created or changed>
**How to test:** <2–3 lines>
**Checks run:** <commands and their results>
**Questions or assumptions:** <anything you were unsure about>

Waiting for "next".
```

---

## 8. Not allowed in v1

Do not add anything from this list. A new technology enters Jinn only through an ADR (a short decision record in `docs/adr/`) that the owner approves.

**Off-limits:**
- RAG, vector databases, a Jinn server, user accounts, billing, a mobile app, a plugin marketplace, or AI models bundled in the installer.
- Letting the user type provider URLs or model names — the user picks from the catalog.
- Next.js, any ORM, LangChain, LangGraph, Docker, or Redis.
