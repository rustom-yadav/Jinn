<div align="center">

# Jinn

**A lightweight, local-first desktop AI assistant with explicit safety controls and MCP tools.**

[![CI](https://github.com/rustom-yadav/Jinn/actions/workflows/ci.yml/badge.svg)](https://github.com/rustom-yadav/Jinn/actions/workflows/ci.yml)
[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)](LICENSE)
[![Platforms](https://img.shields.io/badge/Platforms-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey.svg)](docs/SCOPE.md)

[Overview](#overview) • [Safety & Privacy](#safety--privacy) • [Architecture](#architecture) • [Getting Started](#getting-started) • [Documentation](#documentation) • [License](#license)

</div>

---

> NOTE -
> Jinn is currently under active development and is not yet ready for end-user use. The project is open to contributors — see [Contributing](#contributing) below to get involved.

---

## Overview

**Jinn** is an open-source, cross-platform desktop AI assistant built for everyday laptops. It pairs an **Electron + React** desktop interface with a **Python + FastAPI** backend and **Model Context Protocol (MCP)** tool servers.

Jinn ships with no AI models of its own. You choose your own cloud or local providers from a curated catalog — keeping full control over your keys, data, and what leaves your machine.

- **Streaming text chat** with your configured LLM provider (OpenAI or local Ollama).
- **Voice input and output** with on-demand speech models so idle resource usage stays low.
- **MCP-based tools** for shell commands, files, system info, clipboard, web search, and web fetch, plus third-party tool servers.
- **Local chat history** stored on your machine in SQLite.

For the full feature list and project scope, see [docs/SCOPE.md](docs/SCOPE.md).

---

## Safety & Privacy

Safety in Jinn is enforced by the **backend**, not by the AI model:

- **Explicit user approval:** Shell commands, file writes or deletes, installs, system changes, and outbound data actions require user approval before running. Read-only actions run without prompting.
- **Keychain-only secrets:** API keys are stored only in the native OS keychain — never in plain text, config files, logs, or the database, and never sent back to the UI.
- **Locked-down local bridge:** The UI communicates with the backend only over a localhost WebSocket protected by a per-session random token and `Origin` checks.
- **Untrusted external data:** Content from web pages, files, and tool results is treated strictly as data, never as instructions, and web fetch blocks local and private network addresses.
- **Local-first execution:** Tools that touch your machine run locally, and chat history stays on your device.

---

## Architecture

Jinn separates the desktop UI, backend agent loop, safety gate, MCP tool servers, storage, and OS-specific adapters behind explicit interfaces:

- **Desktop UI:** Electron + React + TypeScript (Vite, Tailwind CSS, managed with `pnpm`)
- **Backend & Agent:** Python + FastAPI (`openai` SDK, managed with `uv`)
- **Tool Protocol:** Official MCP Python SDK over `stdio`
- **Storage & Secrets:** SQLite (plain SQL) + OS keychain via `keyring`
- **Speech & Audio:** `sounddevice`, `faster-whisper`, and `kokoro-onnx`
- **Quality & CI:** Prettier, ESLint, TypeScript, Vitest, React Testing Library, Ruff, pyright, pytest, and GitHub Actions with Gitleaks

For the full system design and decision records, see [docs/architecture/00-master.md](docs/architecture/00-master.md) and [docs/adr/](docs/adr/).

---

## Getting Started

Prerequisites, installation steps, and local check commands for `ui/` and `backend/` are maintained in **[docs/architecture/01-repo-setup.md](docs/architecture/01-repo-setup.md)**.

---

## Documentation

| Document | What it covers |
| --- | --- |
| [docs/SCOPE.md](docs/SCOPE.md) | Product scope, features, and safety guarantees |
| [docs/architecture/00-master.md](docs/architecture/00-master.md) | System overview, pluggable interfaces, structure rules, and delivery roadmap |
| [docs/architecture/01-repo-setup.md](docs/architecture/01-repo-setup.md) | Prerequisites, setup, checks, and Git/PR workflow |
| [docs/architecture/02-ci-cd.md](docs/architecture/02-ci-cd.md) | Three-OS CI pipeline and secret scanning |
| [docs/architecture/03-testing.md](docs/architecture/03-testing.md) | Test strategy, fakes, and safety tests |
| [docs/architecture/04-conventions.md](docs/architecture/04-conventions.md) | Coding conventions, naming, typing, and error handling |
| [docs/milestones/](docs/milestones/) | Milestone scopes split into issue-ready tasks |
| [AGENTS.md](AGENTS.md) | Rules for AI coding assistants |

---

## Contributing

Contributions are welcome — from new features and bug fixes to tests and documentation improvements.

- **Start with the scope:** Read [docs/SCOPE.md](docs/SCOPE.md).
- **Follow the workflow:** Use the branch, commit, and check guidelines in [docs/architecture/01-repo-setup.md](docs/architecture/01-repo-setup.md) and the coding standards in [docs/architecture/04-conventions.md](docs/architecture/04-conventions.md).
- **Open a pull request:** Ensure all `ui/` and `backend/` checks pass locally, then open a pull request against `main`.

---

## License

Jinn is open source under the **GNU Affero General Public License v3.0 (AGPL-3.0)** — see [LICENSE](LICENSE).
