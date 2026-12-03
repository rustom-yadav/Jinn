# Repo Setup — Jinn

> This document describes **how the Jinn repository is set up**: root files, package managers, lockfiles, branch and commit rules, and the install, format, lint, type-check, and test commands.
>
> - **What Jinn does** (product scope and safety invariants): `docs/SCOPE.md`
> - **How Jinn is built** (system overview, pluggable interfaces, delivery roadmap): `docs/architecture/00-master.md`
> - **Rules for AI coding assistants**: `AGENTS.md`
>
> This document is the **single place** for install, format, lint, type-check, and test commands. Other documents link here instead of repeating them.

---

## 1. Pinned environment values

Never invent these values from memory. Keep version numbers in one primary place so updates never drift out of sync:

| Value | Used for | Where it lives | Current value |
|---|---|---|---|
| Python version | Backend development and CI | `backend/.python-version` (mirrored in `requires-python` inside `backend/pyproject.toml`) | `3.12` |
| Node.js version | UI development and CI | `ui/.nvmrc` | `24` |
| pnpm version | UI package manager | `ui/package.json` (`packageManager`) | `12.23.0` |
| uv version | Backend package manager | `backend/pyproject.toml` (`[tool.uv].required-version`) | `>=0.13.10` |
| GitHub repository URL | `README.md`, CI badges | `README.md` | `https://github.com/rustom-yadav/Jinn` |
| Official AGPL-3.0 licence text | `LICENSE` file | `LICENSE` | Provided |

CI reads directly from these files rather than duplicating version numbers. Whenever you update a primary version file, update its tool-required mirror if one exists.

---

## 2. Tools on the developer machine

| Tool | Used for |
|---|---|
| Git | Version control |
| Node.js | Runs the UI tools. Version comes from `ui/.nvmrc`. |
| pnpm | UI package manager |
| uv | Backend package manager. Installs and manages the Python version from `backend/.python-version`. |

Development works identically on **Windows, macOS, and Linux** — every command in this document is the same across all three. Run each command on its own line (do not chain commands with `&&`, because older shells such as Windows PowerShell 5.1 do not support it).

Docker, Redis, and external database servers are **not** used.

---

## 3. Files at the repository root

The root contains the shared project files listed in `00-master.md` §6. There is **no** root `package.json` and no root Python project file — `ui/` and `backend/` are independent projects.

| File | What it holds |
|---|---|
| `AGENTS.md` | Working rules for AI coding assistants |
| `README.md` | Project overview, CI badge, scope/architecture links, and licence |
| `LICENSE` | Official AGPL-3.0 licence text |
| `.gitignore` | Files Git must ignore (see below) |
| `.gitattributes` | Forces LF line endings on text files (`* text=auto eol=lf`) for cross-OS consistency |
| `.editorconfig` | UTF-8, LF, final newline, no trailing spaces (except `.md`), 2-space indent (4 spaces for `.py`) |
| `.github/` | CI workflows (`workflows/`), issue templates (`ISSUE_TEMPLATE/`), and `pull_request_template.md` |

### What `.gitignore` covers

- Dependency folders: `node_modules/`, `.venv/`.
- Build output: `dist/`, `build/`.
- Tool caches: `__pycache__/`, `.pytest_cache/`, `.ruff_cache/`.
- Secrets: `.env` and `.env.*`.
- Local model files (e.g. `models/`, `*.onnx`, `*.bin`, `*.gguf`) so test downloads inside the repo are never committed.
- Local databases and log files (`*.db`, `*.sqlite`, `*.log`).
- OS and editor files: `.DS_Store`, `Thumbs.db`, `.idea/`.

Lockfiles are **never** ignored. Always commit them.

---

## 4. Package managers and lockfiles

| Project | Package manager | Dependency file | Lockfile |
|---|---|---|---|
| `ui/` | pnpm | `ui/package.json` | `ui/pnpm-lock.yaml` |
| `backend/` | uv | `backend/pyproject.toml` | `backend/uv.lock` |

### Rules

1. Add or remove dependencies **only** with the commands below.
2. **Never type dependency versions by hand.** Let the package manager record the exact version in the lockfile.
3. **Never edit a lockfile manually.**
4. Keep dependencies minimal and aligned with `00-master.md` §3 and approved ADRs (`docs/adr/`).
5. Commit the lockfile in the same commit as the dependency change.
6. If a command modifies a lockfile unexpectedly, inspect the diff before proceeding.

### Dependency commands

Run UI commands inside `ui/`. Run backend commands inside `backend/`.

| Action | UI (`ui/`) | Backend (`backend/`) |
|---|---|---|
| Install from lockfile (fresh clone and CI) | `pnpm install --frozen-lockfile` | `uv sync --locked` |
| Add a runtime dependency | `pnpm add <package>` | `uv add <package>` |
| Add a development dependency | `pnpm add -D <package>` | `uv add --dev <package>` |
| Remove a dependency | `pnpm remove <package>` | `uv remove <package>` |

---

## 5. Format, lint, type-check, and test commands

Run UI commands inside `ui/`. Run backend commands inside `backend/`.

| Check | UI (`ui/`) | Backend (`backend/`) |
|---|---|---|
| Format — check only | `pnpm run format:check` | `uv run ruff format --check .` |
| Format — fix | `pnpm run format` | `uv run ruff format .` |
| Lint | `pnpm run lint` | `uv run ruff check .` |
| Type check | `pnpm run typecheck` | `uv run pyright` |
| Tests | `pnpm run test` | `uv run pytest` |

The UI commands map to scripts in `ui/package.json`:

| Script | Runs |
|---|---|
| `format:check` | Prettier in check mode |
| `format` | Prettier in write mode |
| `lint` | ESLint |
| `typecheck` | TypeScript compiler (`tsc --noEmit`) |
| `test` | Vitest (single run, no watch mode) |

Tool configurations live inside `ui/` (`ui/eslint.config.mjs`, `ui/tsconfig.json`, `ui/.prettierignore`) and `backend/` (`backend/pyproject.toml`).

### What "all checks" means

"All checks" means running format check, lint, type check, and tests (in that order) for every project area touched by your change (`ui/`, `backend/`, or both). Every check must pass before requesting review or opening a PR.

### When a check fails

- Fix the underlying code.
- Do **not** disable a lint/type rule or modify linter/formatter configs to silence a failure.
- Do **not** delete, skip, or weaken a test.
- Only report checks as passing if you ran them after your final edit and observed them pass.

---

## 6. Git workflow

### Branches

- `main` stays green on Windows, macOS, and Linux. Nobody pushes directly to `main`; all changes land via pull requests.
- Create focused branches from `main` for each task or fix using lowercase hyphenated names:
  - `feat/<short-name>` for feature tasks
  - `fix/<short-name>` for bug fixes
  - `docs/<short-name>` for documentation updates
  - `chore/<short-name>` or `refactor/<short-name>` for maintenance/refactors
- Never force-push to `main` or rewrite pushed shared history.

### Commits

- Keep commits small and focused — one logical change per commit.
- Message format: `type(scope): summary` (scope is optional).
- Allowed types: `feat`, `fix`, `docs`, `test`, `chore`, `ci`, `refactor`.
- Common scopes: `ui`, `backend`, `docs`, `repo`, `agents`, `scope`, `arch`.
- Summary must be lowercase, imperative mood, at most **72 characters**, with no trailing period.
- Examples:
  - `chore(repo): add editorconfig and gitattributes`
  - `ci: add three-OS test matrix`
  - `feat(backend): stream tokens over websocket`
- **AI coding assistants:** never commit or push automatically — present changes for developer code review first (`AGENTS.md` §2).
- Never commit secrets, `.env` files, build outputs, or model weights.

### Pull requests

- Keep PRs small and task-scoped (typically one task or GitHub issue targeting `main`).
- Use `.github/pull_request_template.md` and link the related issue or milestone.
- Run all relevant local checks (§5) before opening or updating a PR.
- CI (`CI OK`) must pass before a maintainer merges the PR.
- Prefer preserving clean, small commits rather than squashing unrelated work together.

---

## 7. First-time setup after cloning

1. Install the tools in §2 (`Git`, `Node.js`, `pnpm`, `uv`).
2. Inside `ui/`, run `pnpm install --frozen-lockfile`.
3. Inside `backend/`, run `uv sync --locked`.
4. Run all checks (§5) in both `ui/` and `backend/` to verify your local environment.

---

## 8. Changing this document

- Changes to setup commands, branch conventions, or commit rules require maintainer review.
- If a documented command fails on your platform, report the exact command and error in your review summary or an issue rather than silently altering the workflow.
