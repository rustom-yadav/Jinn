# M0 — Bootstrap

> Milestone document for `docs/milestones/m0-bootstrap.md`. In `AGENTS.md` this is priority 3: it wins over the component documents it lists under "Read first". Follow the steps in order. Create only the files listed. When done, write the report from `AGENTS.md` §7 and stop.

---

## 1. Goal

Set up the repository, two empty projects (`ui/` and `backend/`) with their tools and lockfiles, one placeholder test in each, and CI that runs on Windows, macOS, and Linux.

This milestone has **no app features**.

---

## 2. Needs from the owner

Before you write anything, check every item below. If any item is missing or still says "Owner fills in", **stop and ask the owner**. Do not guess.

| # | What the owner provides | Where it is recorded |
| --- | --- | --- |
| 1 | Python version | Table in `01-repo-setup.md` §1 |
| 2 | Node.js version | Table in `01-repo-setup.md` §1 |
| 3 | GitHub repository URL | Table in `01-repo-setup.md` §1 |
| 4 | The official AGPL-3.0 text, already saved as `LICENSE` in the repository root | The file itself |
| 5 | pnpm version and uv version | Table in `02-ci-cd.md` §2 |
| 6 | A full commit SHA, with its version, for each of these actions: `actions/checkout`, `actions/setup-node`, `pnpm/action-setup`, `astral-sh/setup-uv` | Table in `02-ci-cd.md` §2 |
| 7 | Secret scanning tool, its action, commit SHA, and required workflow env/inputs | `02-ci-cd.md` §2 and §5.4 |

---

## 3. Read first

Read `AGENTS.md` first, as it says. Then read these, and nothing else:

1. `docs/architecture/00-master.md`
2. `docs/architecture/01-repo-setup.md`
3. `docs/architecture/02-ci-cd.md`
4. `docs/architecture/03-testing.md`
5. `docs/architecture/04-conventions.md`

Do not read ahead into later milestones.

---

## 4. Files to create

Create **exactly** these files. Create nothing else.

### Repository root

- `.gitattributes`
- `.editorconfig`
- `.gitignore`
- `README.md`
- `.github/pull_request_template.md`
- `.github/workflows/ci.yml`

`LICENSE` is **not** on this list. The owner supplies it. Do not edit it.

### `backend/`

- `backend/.python-version`
- `backend/pyproject.toml`
- `backend/uv.lock` (created by `uv`, never by hand)
- `backend/tests/test_placeholder.py`

### `ui/`

- `ui/.nvmrc`
- `ui/package.json`
- `ui/pnpm-workspace.yaml`
- `ui/pnpm-lock.yaml` (created by `pnpm`, never by hand)
- `ui/tsconfig.json`
- `ui/eslint.config.mjs`
- `ui/.prettierignore`
- `ui/tests/placeholder.test.ts`

The backend has no source package yet. Its folder layout comes from `06-backend-agent.md` in M1.

---

## 5. Steps

Run each command on its own line. Run backend commands inside `backend/` and UI commands inside `ui/`.

### Branch and root files

1. Check every item in §2. If one is missing, stop and ask.
2. Create the branch `m0-bootstrap` from `main` (`01-repo-setup.md` §6).
3. Create `.gitattributes`. It holds one line: `* text=auto eol=lf`.
4. Create `.editorconfig` as described in `01-repo-setup.md` §3. Start it with `root = true`.
5. Create `.gitignore` so that it covers everything in `01-repo-setup.md` §3. Do not ignore lockfiles.
6. Create `README.md` as described in `01-repo-setup.md` §3. Use the repository URL from §2.
7. Check that `LICENSE` exists in the root. If it does not, stop and ask.
8. Commit: `chore(repo): add git and editor config files`.
9. Commit: `docs: add readme`.
10. Create `.github/pull_request_template.md` as described in `01-repo-setup.md` §6.
11. Commit: `chore(repo): add pull request template`.

### Backend project

12. Create `backend/.python-version`. It holds the Python version from §2 and nothing else.
13. Create `backend/pyproject.toml` as shown below.
14. In `backend/`, run `uv add --dev pytest ruff pyright`.
15. Create `backend/tests/test_placeholder.py` as shown below.
16. In `backend/`, run `uv sync --locked`. It must finish without changing `uv.lock`.
17. In `backend/`, run the four backend checks from `01-repo-setup.md` §5: format check, lint, type check, tests. All four must pass.
18. Commit: `chore(backend): set up uv project with ruff, pyright, and pytest`. Include `uv.lock`.

`backend/pyproject.toml` starts as:

```toml
[project]
name = "jinn-backend"
version = "0.0.0"
requires-python = ">=<the Python version from §2>"
dependencies = []

[tool.ruff.lint]
select = ["E4", "E7", "E9", "F", "I", "N", "B", "ANN", "T20"]

[tool.pyright]
typeCheckingMode = "standard"

[tool.pytest.ini_options]
testpaths = ["tests"]
```

- `uv` needs `requires-python`, so the Python version appears here as well as in `.python-version`. Keep the two in step.
- The ruff rules turn the conventions in `04-conventions.md` into checks: naming, type hints, and no `print`.
- `uv add` adds the dev dependencies to this file. Do not type them by hand.

`backend/tests/test_placeholder.py`:

```python
"""Placeholder test that proves pytest runs in CI."""


def test_placeholder_runs() -> None:
    """Check that the test tools work."""
    assert 1 + 1 == 2
```

### UI project

19. Create `ui/.nvmrc`. It holds the Node.js version from §2 and nothing else.
20. Create `ui/package.json` as shown below. Write it by hand. Do not run `pnpm init`.
21. Create `ui/pnpm-workspace.yaml` as shown below so `pnpm` allows `esbuild`'s build script (needed by `vitest`).
22. In `ui/`, run `pnpm add -D typescript @types/node vitest eslint @eslint/js typescript-eslint eslint-config-prettier prettier`.
23. Create `ui/tsconfig.json` as described below.
24. Create `ui/eslint.config.mjs` as shown below.
25. Create `ui/.prettierignore`. It holds one line: `pnpm-lock.yaml`.
26. Create `ui/tests/placeholder.test.ts` as shown below.
27. In `ui/`, run `pnpm install --frozen-lockfile`. It must finish without changing `pnpm-lock.yaml`.
28. In `ui/`, run the four UI checks from `01-repo-setup.md` §5: format check, lint, type check, tests. All four must pass.
29. Commit: `chore(ui): set up pnpm project with eslint, prettier, tsc, and vitest`. Include `pnpm-lock.yaml`.

`ui/package.json` starts as:

```json
{
  "name": "jinn-ui",
  "version": "0.0.0",
  "private": true,
  "packageManager": "pnpm@<the pnpm version from §2>",
  "scripts": {
    "format:check": "prettier --check .",
    "format": "prettier --write .",
    "lint": "eslint .",
    "typecheck": "tsc --noEmit",
    "test": "vitest run"
  }
}
```

- Add no other field. In particular, add no `license` field.
- `pnpm add -D` adds the `devDependencies` block. Do not type it by hand.

`ui/pnpm-workspace.yaml`:

```yaml
allowBuilds:
  esbuild: true
```

`pnpm` v12 blocks dependency build scripts by default, and `vitest` relies on `esbuild`.

`ui/tsconfig.json` sets these options and no others, unless a check needs one more:

- `strict: true`, `noEmit: true`, `skipLibCheck: true`
- `target: "ES2022"`, `module: "ESNext"`, `moduleResolution: "Bundler"`
- `include: ["tests"]`

If the type check needs another option, add the simplest one and list it under "Questions or assumptions" in the report.

`ui/eslint.config.mjs`:

```js
import eslint from "@eslint/js";
import tseslint from "typescript-eslint";
import prettier from "eslint-config-prettier";

export default [
  { ignores: ["node_modules", "dist"] },
  eslint.configs.recommended,
  ...tseslint.configs.recommended,
  prettier,
];
```

`ui/tests/placeholder.test.ts`:

```ts
import { expect, test } from "vitest";

/** Placeholder test that proves Vitest runs in CI. */
test("placeholder runs", () => {
  expect(1 + 1).toBe(2);
});
```

Prettier takes its indent size and line endings from `.editorconfig`, so it needs no config file of its own.

### CI

30. Create `.github/workflows/ci.yml` as described in `02-ci-cd.md` §4 to §7. Use the values from `02-ci-cd.md` §2 and the secret scanning step from §2 item 7 above.
31. Commit: `ci: add three-OS workflow with secret scan`.
32. Push the branch `m0-bootstrap` to the remote.
33. Ask the owner to open the Actions tab for the branch and tell you the result of every job. Seven jobs must pass: `ui` on three systems, `backend` on three systems, and `secrets`.
34. If a job fails, fix the code or the workflow. Do not disable a check and do not change a tool's config to hide a failure (`01-repo-setup.md` §5). If you cannot fix it, ask the owner.
35. Write the milestone report (`AGENTS.md` §7) and stop. Wait for the owner to say "next".

---

## 6. Do not build

These look close, but they belong to later milestones or are not allowed in v1.

- Any app code: no `src/` folder, no backend package folder, no Electron, React, Vite, or FastAPI. They start in M1.
- Any dependency not named in this document.
- An installer workflow or a release workflow. That is M8.
- Branch protection rules. The owner sets them after the first CI run (`02-ci-cd.md` §8).
- Git hooks, editor settings folders such as `.vscode/`, Docker files, or dependency-update bots.
- Changes to anything in `docs/`, to `AGENTS.md`, or to `LICENSE`.
- A `license` field in `package.json` or `pyproject.toml`.
- Custom `actions/cache` steps or caching directories other than the built-in dependency caches in `02-ci-cd.md` §4.

---

## 7. How to test

The owner checks these three things:

1. On a fresh clone of the branch, run `pnpm install --frozen-lockfile` and then `pnpm run test` inside `ui/`. Run `uv sync --locked` and then `uv run pytest` inside `backend/`. Both tests pass.
2. In the GitHub Actions tab, all seven jobs are green: `ui` and `backend` on Linux, Windows, and macOS, plus `secrets`.
3. Push a deliberately failing test to a throwaway branch. CI turns red on all three systems. Then delete the throwaway branch.

---

## 8. Done checklist

- [ ] Format check passes in `ui/` and in `backend/`.
- [ ] Lint passes in `ui/` and in `backend/`.
- [ ] Type check passes in `ui/` and in `backend/`.
- [ ] All tests pass in `ui/` and in `backend/`. You ran them and saw them pass.
- [ ] `pnpm-lock.yaml` and `uv.lock` are committed and match their dependency files.
- [ ] Only the files in §4 were created.
- [ ] CI is green on all three systems, and the owner has confirmed it.
- [ ] The report is written and ends with: Waiting for "next".
