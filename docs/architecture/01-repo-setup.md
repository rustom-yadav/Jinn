# Repo setup — Jinn

> This document describes **how the Jinn repository is set up**: root files, package managers, lockfiles, branch and commit rules, and the exact install, format, lint, type-check, and test commands.
>
> **What Jinn does** (features, scope, build order) is in `docs/SCOPE.md`. **How Jinn is built** (tech stack, folder layout) is in `docs/architecture/00-master.md`. **Rules for AI coding assistants** are in `AGENTS.md`.
>
> This document is the **only place** for install, format, lint, type-check, and test commands. Other documents link here and do not repeat them.

---

## 1. Values only the owner supplies

Never guess these values. If a value below is empty when a milestone needs it, stop and ask the owner.

| Value | Used for | Where it is recorded | Value |
| --- | --- | --- | --- |
| Python version | Backend development and CI | `backend/.python-version` | 3.12 |
| Node.js version | UI development and CI | `ui/.nvmrc` | 24 |
| GitHub repository URL | `README.md`, CI badges | `README.md` | https://github.com/rustom-yadav/Jinn |
| Official AGPL-3.0 licence text | `LICENSE` file | `LICENSE` | Provided |

Keep each version number in one primary place so updates never go out of sync:

- **Python** lives in `backend/.python-version` (also repeated in `requires-python` inside `backend/pyproject.toml` because `uv` requires it).
- **Node.js** lives in `ui/.nvmrc`.
- **pnpm** and **uv** live in `ci.yml` (`02-ci-cd.md` §2); `pnpm` is also repeated in `packageManager` inside `ui/package.json` for Corepack.

CI reads from these files rather than duplicating the numbers. Whenever you update a version, update both places if it has a tool-required copy.

---

## 2. Tools on the developer machine

| Tool | Used for |
| --- | --- |
| Git | Version control |
| Node.js | Runs the UI tools. Version comes from `ui/.nvmrc`. |
| pnpm | UI package manager |
| uv | Backend package manager. It also installs and manages the Python version from `backend/.python-version`. |

Development works identically on **Windows, macOS, and Linux** — every command in this document is the same across all three. Run each command on its own line (do not join commands with `&&`, because older shells such as Windows PowerShell 5.1 do not support it).

Docker, Redis, and a database server are **not** needed. Do not install them.

---

## 3. Files at the repository root

The root has exactly the files listed in `00-master.md` §6. It has **no** `package.json` and no Python project file. `ui/` and `backend/` are two separate projects.

| File | What it holds |
| --- | --- |
| `AGENTS.md` | Rules for AI coding assistants. Only the owner edits it. |
| `README.md` | One short paragraph on what Jinn is, a CI status badge (using the repository URL from §1), a link to `docs/SCOPE.md`, a link to this document for setup and checks, and the licence name. |
| `LICENSE` | The AGPL-3.0 text, supplied by the owner (see §1). |
| `.gitignore` | Files Git must never track. See below. |
| `.gitattributes` | Forces LF line endings on every text file: `* text=auto eol=lf`. This keeps files identical on Windows, macOS, and Linux. |
| `.editorconfig` | UTF-8, LF line endings, a final newline, no trailing spaces (except `.md` files, where `trim_trailing_whitespace = false` preserves Markdown line breaks). Indent is 2 spaces for all files and 4 spaces for `.py` files. |
| `.github/workflows/` | GitHub Actions files. See `02-ci-cd.md`. |
| `.github/pull_request_template.md` | Pull request template used for milestone and fix PRs (see §6). |

### What `.gitignore` must cover

- Dependency folders: `node_modules/`, `.venv/`.
- Build output: `dist/`, `build/`.
- Tool caches: `__pycache__/`, `.pytest_cache/`, `.ruff_cache/`.
- Secrets: `.env` and `.env.*`.
- Local model files (for example `models/`, `*.onnx`, `*.bin`, `*.gguf`) so test downloads inside the repo are never committed.
- Local databases and log files (`*.db`, `*.sqlite`, `*.log`).
- Operating-system and editor files: `.DS_Store`, `Thumbs.db`, `.idea/`.

Lockfiles are **never** ignored. Commit them.

---

## 4. Package managers and lockfiles

| Project | Package manager | Dependency file | Lockfile |
| --- | --- | --- | --- |
| `ui/` | pnpm | `ui/package.json` | `ui/pnpm-lock.yaml` |
| `backend/` | uv | `backend/pyproject.toml` | `backend/uv.lock` |

### Rules

1. Add or remove a dependency **only** with the commands in the table below.
2. **Never type a version number.** The command records the real version in the lockfile.
3. **Never edit a lockfile by hand.**
4. Add only the dependencies the active milestone document lists.
5. Commit the lockfile in the same commit as the dependency change.
6. If a command changes the lockfile in a way you did not expect, stop and report it.

### Dependency commands

Run UI commands inside `ui/`. Run backend commands inside `backend/`.

| Action | UI (`ui/`) | Backend (`backend/`) |
| --- | --- | --- |
| Install everything from the lockfile (fresh clone and CI) | `pnpm install --frozen-lockfile` | `uv sync --locked` |
| Add a runtime dependency | `pnpm add <package>` | `uv add <package>` |
| Add a development dependency | `pnpm add -D <package>` | `uv add --dev <package>` |
| Remove a dependency | `pnpm remove <package>` | `uv remove <package>` |

---

## 5. Format, lint, type-check, and test commands

These are the four checks (plus a format-fix command). Run UI commands inside `ui/`. Run backend commands inside `backend/`.

| Check | UI (`ui/`) | Backend (`backend/`) |
| --- | --- | --- |
| Format — check only | `pnpm run format:check` | `uv run ruff format --check .` |
| Format — fix | `pnpm run format` | `uv run ruff format .` |
| Lint | `pnpm run lint` | `uv run ruff check .` |
| Type check | `pnpm run typecheck` | `uv run pyright` |
| Tests | `pnpm run test` | `uv run pytest` |

The UI commands are scripts in `ui/package.json`. Each script runs one tool:

| Script | Runs |
| --- | --- |
| `format:check` | Prettier in check mode |
| `format` | Prettier in write mode |
| `lint` | ESLint |
| `typecheck` | The TypeScript compiler with no output files |
| `test` | Vitest, one run, no watch mode |

Tool configuration lives inside `ui/` and `backend/`. Ruff and pyright are configured in `backend/pyproject.toml`. The milestone document lists the exact config file paths.

### What "all checks" means

"All checks" means these four checks, on both `ui/` and `backend/`, in this order: format check, lint, type check, tests. Every one must pass. CI runs the same commands (see `02-ci-cd.md`).

### When a check fails

- Fix the code.
- Do **not** disable a rule, add an ignore comment, or change the linter or formatter config.
- Do **not** delete, skip, or weaken a test.
- If you cannot fix it, stop and ask the owner.
- Only say "checks pass" if you ran them and saw them pass.

---

## 6. Git rules

### Branches

- `main` is always green on Windows, macOS, and Linux. Nobody commits to it directly. The owner merges into it.
- Milestone work happens on one branch per milestone, named `mN-short-name`. Example: `m0-bootstrap`.
- Other branches: `docs/short-name` for documentation, `fix/short-name` for bug fixes.
- Branch names are lowercase, with hyphens and no spaces.
- Never force-push to `main`. Never rewrite history that is already pushed.

### Commits

- Small commits. One logical change per commit.
- Message format: `type(scope): summary`. The scope is optional.
- Allowed types: `feat`, `fix`, `docs`, `test`, `chore`, `ci`, `refactor`.
- Common scopes: `ui`, `backend`, `docs`, `repo`.
- The summary is lowercase, in the imperative mood, at most 72 characters, with no full stop at the end.
- Examples:
  - `chore(repo): add editorconfig and gitattributes`
  - `ci: add three-OS test matrix`
  - `feat(backend): stream tokens over websocket`
- Never commit secrets, `.env` files, build output, or model files.

### Pull requests

- Every pull request uses `.github/pull_request_template.md`, with sections for: a short summary, the milestone or issue, the checks run (§5), and a short checklist (small commits, no secrets, all checks pass).
- Each milestone ends with one pull request from its branch into `main`. After the milestone report, the owner opens the pull request and merges it (the AI assistant only pushes the milestone branch).
- CI must be green on all three operating systems before the owner merges.
- The merge keeps the milestone's small commits. Do not squash them.
- After the milestone report, wait for the owner to say "next" (see `AGENTS.md`).

---

## 7. First-time setup after cloning

1. Install the tools in §2.
2. Open a terminal in `ui/` and run `pnpm install --frozen-lockfile`.
3. Open a terminal in `backend/` and run `uv sync --locked`.
4. Run all checks (§5). On a fresh clone, every check must pass.

---

## 8. Changing this document

- Only the owner changes a command, a branch rule, or a commit rule here.
- If a command in this document fails, stop and report it under "Questions or assumptions" in the milestone report. Do not try a different command.
