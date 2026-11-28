# CI/CD — Jinn

> This document describes **how Jinn's continuous integration (CI) runs**: when it runs, which jobs it has, which operating systems it covers, and what it must check.
>
> **What Jinn does** (features, scope, build order) is in `docs/SCOPE.md`. **How Jinn is built** (tech stack, folder layout) is in `docs/architecture/00-master.md`. **Install, format, lint, type-check, and test commands** are in `docs/architecture/01-repo-setup.md`. This document does not repeat them. **Rules for AI coding assistants** are in `AGENTS.md`.

---

## 1. What CI must guarantee

1. Every push is built and tested on **Windows, macOS, and Linux**, from the first commit (`docs/SCOPE.md` §2).
2. CI runs the same commands as the developer. It uses only the commands in `01-repo-setup.md` §4 and §5.
3. CI never uses real API keys or real AI services. Tests use the fakes described in `03-testing.md`.
4. Every push is scanned for secrets.
5. CI installs dependencies only from the lockfiles. It never changes a lockfile.

---

## 2. Values only the owner supplies

Never guess these values. If a value below is empty when a milestone needs it, stop and ask the owner.

| Value | Used for | Value |
| --- | --- | --- |
| pnpm version | The pnpm setup step in job `ui` | `12.23.0` |
| uv version | The uv setup step in job `backend` | `0.13.10` |
| Commit SHA for each action listed in §6 | Pinning the actions | See table below |
| Secret scanning tool | Job `secrets` (§5.4) | `gitleaks/gitleaks-action` (`docs/adr/0019-secret-scanning-gitleaks.md`) |

### Action commit SHAs

| Action | Version | Commit SHA |
| --- | --- | --- |
| `actions/checkout` | `v7.0.1` | `3d3c42e5aac5ba805825da76410c181273ba90b1` |
| `actions/setup-node` | `v7.1.0` | `949feb2413d6458794dcd2491c4babbbce0c15c1` |
| `pnpm/action-setup` | `v6.1.1` | `73e46992e05b19abd31f2f3c20e0e7370d762115` |
| `astral-sh/setup-uv` | `v10.4.0` | `1db35dd8eee11c5894872e0b383ae6c406cf738d` |
| `gitleaks/gitleaks-action` | `v3.0.0` | `e0c47f4f8be36e29cdc102c57e68cb5cbf0e8d1e` |

In `ci.yml`, the pnpm version and the uv version are written **once**, in an `env` block at the top of the file. (`ui/package.json` also records the pnpm version in `packageManager` for Corepack; keep the two in step.) The Python version and the Node.js version are not here: CI reads them from the files named in `01-repo-setup.md` §1.

---

## 3. Workflow files

| File | What it does | Milestone |
| --- | --- | --- |
| `.github/workflows/ci.yml` | Format check, lint, type check, and tests on three operating systems, plus the secret scan | M0 |
| Installer workflow | Installer builds | M8. Not defined yet — see §9. |

Do not create any other workflow file without asking the owner.

---

## 4. When and how CI runs

- **Trigger:** every push to any branch, and a manual run (`workflow_dispatch`). GitHub shows the result of the latest commit on the pull request, so no separate pull-request trigger is needed.
- **New push:** a new push to the same branch cancels the older run of that branch.
- **Permissions:** the workflow gets read-only access to the repository contents and nothing else.
- **Timeout:** every job has `timeout-minutes: 20`. Raise it only with the owner's approval.
- **Caching:** enabled for dependencies using the built-in caches of `actions/setup-node` (pnpm store) and `astral-sh/setup-uv` (uv cache), keyed on the lockfiles. Do not add `actions/cache` or cache custom directories without the owner's approval.
- **Secrets:** v1 uses no repository secrets. CI never needs an API key.

---

## 5. Jobs

All three jobs live in `ci.yml`.

### 5.1 The operating-system matrix

Jobs `ui` and `backend` run once for each row:

| System | Runner label |
| --- | --- |
| Linux | `ubuntu-latest` |
| Windows | `windows-latest` |
| macOS | `macos-latest` |

Turn `fail-fast` off. A failure on one system must not cancel the other two, so the owner sees all three results.

### 5.2 Job `ui`

Steps, in this order:

1. Check out the repository.
2. Set up pnpm, with the version from §2.
3. Set up Node.js with pnpm caching enabled (`cache: "pnpm"`, `cache-dependency-path: "ui/pnpm-lock.yaml"`). Read the version from `ui/.nvmrc`.
4. Install dependencies from the lockfile (`01-repo-setup.md` §4, UI column).
5. Format check.
6. Lint.
7. Type check.
8. Tests.

Steps 5 to 8 use the UI column of `01-repo-setup.md` §5. Every `run` step uses `ui/` as its working directory.

### 5.3 Job `backend`

Steps, in this order:

1. Check out the repository.
2. Set up uv, with the version from §2 and dependency caching enabled (`enable-cache: true`, `cache-dependency-glob: "backend/uv.lock"`).
3. Install dependencies from the lockfile (`01-repo-setup.md` §4, backend column). uv installs the Python version from `backend/.python-version` by itself, so there is no separate Python setup step.
4. Format check.
5. Lint.
6. Type check.
7. Tests.

Steps 4 to 7 use the backend column of `01-repo-setup.md` §5. Every `run` step uses `backend/` as its working directory.

### 5.4 Job `secrets`

- Runs on Linux (`ubuntu-latest`) only.
- Steps, in this order:
  1. Check out the repository with `fetch-depth: 0` (full Git history).
  2. Run `gitleaks/gitleaks-action` (pinned to the SHA in §2) with `env: GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}` (GitHub's built-in automatic token — no repository secret needed on a personal repo).
- The job fails if the tool finds a secret.
- A failure here is a real leak. Remove the secret from the code and tell the owner. The owner must replace the key, because a secret that was pushed once stays in the Git history. Deleting it in a later commit is not enough.

---

## 6. Rules for actions and runners

These are the only actions CI may use:

| Action | Used in |
| --- | --- |
| `actions/checkout` | All jobs |
| `actions/setup-node` | `ui` |
| `pnpm/action-setup` | `ui` |
| `astral-sh/setup-uv` | `backend` |
| `gitleaks/gitleaks-action` | `secrets` |

Adding any other action needs an ADR that the owner approves.

- **Pin every action to a full commit SHA.** Write the human-readable version in a comment next to it. Never use a tag or a branch name. The SHAs come from the owner (§2). Never type one from memory.
- Use only the runner labels in §5.1.
- The `-latest` labels move to newer system versions over time. If CI breaks after such a move, report it to the owner. Do not change the label yourself.

---

## 7. What differs between operating systems

- **One command per `run` step.** On the Windows runner, a failing command in the middle of a multi-line step can be missed. Do not chain commands with `&&` either (`01-repo-setup.md` §2).
- **Line endings.** `.gitattributes` forces LF on every text file (`01-repo-setup.md` §3). Without it, the format check fails on Windows.
- **Keychain.** The Linux runner has no OS keychain. Tests never use the real keychain on any system. They use the fake keychain (`03-testing.md`).
- **Audio.** Runners have no microphone or speakers. Speech tests use fakes. If a later milestone needs a system package on a runner (for example, an audio library on Linux in M6), that milestone's document lists the install step, and the step is added to `ci.yml` in that milestone.

---

## 8. Reading the results

- **"CI is green"** means every job passed, on all three systems, on the latest commit of the branch.
- An AI coding assistant cannot see CI results unless the owner shows them. After pushing, ask the owner to check the Actions tab for the branch. Never write "CI is green" unless you saw it.
- **Branch protection on `main`** is a manual step for the owner in the GitHub settings. Require every job: `ui` and `backend` on all three systems, and `secrets`. GitHub lets you pick a required check only after the workflow has run once, so the owner does this after the first CI run in M0.

---

## 9. Installer builds (placeholder until M8)

Two decisions are still open in `00-master.md` §3: the Python bundling tool and the installer tool. Each needs an ADR.

What is already known:

- M8 delivers installer builds for all three operating systems in CI (`docs/SCOPE.md` §10).
- v1 ships unsigned installers for Windows, macOS, and Linux (`docs/SCOPE.md` §12).
- Installer jobs follow the action and runner rules in §6.

Do not create an installer job before the ADRs are approved. If M8 starts and this section is still a placeholder, stop and tell the owner. This section is completed after the ADRs are approved.

---

## 10. Changing this document

- Only the owner changes a trigger, a job, a runner label, or an action rule here.
- If a CI step fails and you cannot fix the code, stop and report it under "Questions or assumptions" in the milestone report. Do not change the workflow to make a check pass.
