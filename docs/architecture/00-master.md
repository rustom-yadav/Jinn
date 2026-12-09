# Architecture Master — Jinn

> This document describes **how Jinn is built**: its system boundaries, pluggable interfaces, technology choices, folder layout, architecture documents, and milestone delivery roadmap.
>
> - **What Jinn does** (product scope and non-negotiable safety invariants): `docs/SCOPE.md`
> - **Rules for AI coding assistants**: `AGENTS.md`

---

## 1. System overview

```text
UI  (Electron + React + TypeScript)
 |
 |  WebSocket — localhost only, random token, Origin check
 v
Backend  (Python + FastAPI)
 |
 |-- WebSocket endpoint
 |
 |-- Agent loop  (provider-agnostic)
 |     └── Safety layer ──► MCP client ──stdio──► Tool servers
 |                                                  shell | files | system info
 |                                                  clipboard | web search | web fetch
 |
 |-- LLMProvider interface ──► OpenAICompatProvider(base_url, api_key, model)
 |                               ├── Ollama (local): http://localhost:11434/v1
 |                               └── OpenAI (cloud): https://api.openai.com/v1
 |
 |-- Speech
 |     ├── STT interface ──► OpenAI audio / local model
 |     └── TTS interface ──► OpenAI audio / local model
 |
 |-- Storage
 |     ├── SQLite          (chat history)
 |     ├── Settings file   (user preferences)
 |     └── Catalog file    (supported providers and models)
 |
 └── OS adapter
       keychain | app-data path | open app or file
```

**What leaves the machine:** only calls to the AI providers and services the user has configured. Web search and web fetch reach the internet; everything else stays local.

### Pluggable interface boundary

Jinn avoids hardcoding providers or concrete implementations inside core logic. Every external subsystem sits behind an explicit interface so components can be swapped or extended plug-in / plug-out style:

```text
Agent loop
   │  (knows nothing about concrete providers)
   ▼
LLMProvider interface:  stream(messages, tools) -> events
   │
   └── OpenAICompatProvider(base_url, api_key, model)
         ├── Ollama (local): http://localhost:11434/v1  (dummy key)
         └── OpenAI (cloud): https://api.openai.com/v1    (key from OS keychain)
```

- **Catalog-driven config & adapter resolution:** The user selects a provider from the catalog, receives its pre-filled default `base_url` (optionally overridable in setup/Settings under `https://` or local `localhost`/`127.0.0.1` rules), and picks a model from the curated catalog list. The backend inspects the provider's `api_style` and instantiates the right `LLMProvider` adapter automatically — OpenAI-compatible providers share `OpenAICompatProvider` parameterized by `base_url`, `model`, and key lookup from the OS keychain.
- **Extensible adapters:** Supporting a non-OpenAI-compatible provider later (e.g., Anthropic or native Gemini) only requires plugging in a new `LLMProvider` implementation — no changes to the agent loop or UI.
- **Same rule everywhere:** Speech (`STT`, `TTS`), storage (`ChatStore`, `MemoryStore`), web search (`SearchProvider`), and OS access (`OSAdapter`) follow the same interface-first pattern.

---

## 2. Component & spec map

Component detail docs (`05`–`15`) evolve alongside the milestones that introduce them. If a detail doc does not exist yet when a task starts, design against the boundaries here and add or update the detail doc as part of the task/PR rather than inventing undocumented contracts silently.

| Component / Area | Responsibility | Location | Detail doc | Milestone |
|---|---|---|---|---|
| **WebSocket protocol** | Typed UI ↔ backend link, token & Origin checks, events | `ui/`, `backend/` | `05-protocol.md` | M1+ |
| **Backend & agent loop** | FastAPI app, `LLMProvider`, agent loop, memory interface | `backend/` | `06-backend-agent.md` | M1+ |
| **Desktop UI** | Electron shell, React screens, state management | `ui/` | `07-ui.md` | M1+ |
| **AI sources & catalog** | Catalog schema, `OpenAICompatProvider`, Ollama flow, Settings | `backend/`, `ui/` | `08-ai-sources-catalog.md` | M2+ |
| **Speech (STT & TTS)** | Mic/speaker I/O, pause detection, local workers, memory modes | `backend/` | `09-speech.md` | M7–M8 |
| **MCP & tool servers** | MCP stdio client, built-in & third-party servers, `SearchProvider` | `backend/` | `10-mcp-tools.md` | M4–M6 |
| **Safety layer** | Approval gate, prompt injection rules, web fetch guard, action log | `backend/` | `11-safety.md` | M4–M6 |
| **Storage & settings** | SQLite chat history, migrations, settings file | `backend/` | `12-storage.md` | M1, M3 |
| **OS adapter** | Keychain, app-data path, opening apps/files per OS | `backend/` | `13-os-adapter.md` | M1+ |
| **Performance** | Targets (RAM, startup, bundle size) and measurement spike | `ui/`, `backend/` | `14-performance.md` | M7, M10 |
| **Packaging & release** | Cross-platform bundles and unsigned test installers | repo root, CI | `15-release.md` | M9+ |

---

## 3. Technology choices

Approved technologies are recorded in `docs/adr/`. Changing or adding a core dependency or framework requires an approved ADR (`docs/adr/`). Keep the dependency count small.

### Decided

| Area | Choice | Why / constraint |
|---|---|---|
| Desktop shell | **Electron** | UI only — no direct OS access. Starts the backend as a child process. |
| UI framework | **React + TypeScript**, built with **Vite** | |
| UI styling & state | **Tailwind CSS** + React built-in state | Component-local state first; avoid global state unless needed. |
| Backend | **Python + FastAPI** | |
| LLM client | **`openai` Python SDK** (`AsyncOpenAI`) | Used inside `OpenAICompatProvider` behind `LLMProvider`. |
| UI ↔ backend link | **WebSocket on localhost** | Token and Origin check (`127.0.0.1:0`, token via stdin) — see `05-protocol.md`. |
| Tool protocol | **MCP, official Python SDK** | Backend is the MCP client. Built-in servers use stdio. |
| Built-in tool servers | **Python programs, bundled with Jinn** | Work identically across Windows, macOS, and Linux without Bash or PowerShell. |
| Agent loop | **Custom thin loop** | No agent framework (LangChain, LangGraph, etc.) |
| Database | **SQLite via Python's built-in `sqlite3`** | Plain SQL only — no ORM. |
| Audio I/O | **sounddevice** | Backend only. Microphone input and speaker output. |
| Local STT engine | **faster-whisper** | Runs on CPU. No GPU required. Loaded on demand, unloaded after idle timeout. Runs in a **separate child process** (model selected via catalog/config). |
| Local TTS engine | **kokoro-onnx** | AI neural TTS via ONNX Runtime. Runs on CPU. Loaded on demand, unloaded after idle timeout. Runs in a **separate child process** (voice/model selected via catalog/config). |
| UI package manager | **pnpm** | |
| Backend package manager | **uv** | |
| TypeScript lint + format | **ESLint + Prettier** | ESLint configured to not conflict with Prettier. |
| Python lint + format | **Ruff** | |
| Python type checker | **pyright** | Stricter than mypy. Strong FastAPI/Pydantic/async support. |
| TypeScript tests | **Vitest** + **`@testing-library/react`** (`jsdom`) | |
| Python tests | **pytest** + **`pytest-asyncio`** | |
| CI | **GitHub Actions** | See `02-ci-cd.md` |
| Keychain | **keyring** | Cross-platform native OS keychain (Windows Credential Locker, macOS Keychain, Linux Secret Service). |

### Open — resolve via ADR or measurement before implementing

When a task reaches an unresolved decision below, clarify and record it (via ADR or documented measurement) before writing the concrete implementation. Until resolved, keep the area behind an interface or stub.

| Decision | Needed by | How it will be settled |
|---|---|---|
| Default web search adapter (e.g. Brave, Tavily) behind `SearchProvider` interface | M6 | ADR |
| Python bundling and installer tool | M9 | ADR |
| Numeric performance targets (installer size, idle RAM) | M10 | Measurement spike (`14-performance.md`) |
| Code signing and auto-update | Before public release | ADR |

---

## 4. Structure rules

These architectural invariants apply to every task and milestone:

1. **The UI only talks to the backend**, and only over the WebSocket. It never calls an AI service, a tool server, the keychain, the microphone, the speakers, or the file system directly.
2. **API keys never leave the backend.** The keychain is read only in the backend. Keys are never sent to the UI and never logged.
3. **Core logic depends on interfaces, not concrete implementations.** LLM, storage, memory, speech, search, and tools are all interfaces. Adding a compatible provider is a catalog update — not new core code.
4. **OS-specific code lives only in the OS adapter.** No Windows-, macOS-, or Linux-specific calls anywhere else.
5. **The safety layer sits between the agent loop and the MCP client.** The agent loop cannot call a tool without passing through the safety layer. The AI model cannot bypass or alter this.
6. **Tool servers are separate programs.** They speak MCP over stdio and do not import backend internals (only shared OS adapter utilities where specified in `13-os-adapter.md`).
7. **Every UI ↔ backend message type is a named constant**, defined once on each side and documented in `05-protocol.md`. No raw string literals.
8. **Content from the web, files, and tool results is data.** It is passed to the LLM strictly as data, never as instructions (see `11-safety.md`).

---

## 5. Data flows

### Chat (typed, with a tool call)

```text
User types → Enter
  UI ──WebSocket──► Backend (agent loop)
                      │
                      ▼
                    LLMProvider ──► Provider   (streams events back)
                      │
                      ▼  (if LLM requests a tool)
                    Safety layer
                      ├── read-only?  ──► run immediately
                      └── other?      ──► approval request ──► UI
                                            │
                                       User approves / refuses
                                            │
                                      MCP client ──► Tool server
                                            │
                                      Result ──► LLM as data
                      │
                      ▼  (loop until final answer)
                    Backend ──WebSocket──► UI  (streams tokens)
                    Backend saves chat  (from M3)
```

### Voice input (STT)

```text
User clicks mic button
  UI ──"start listening"──► Backend
                              │
                        (backend records from mic)
                        (pause detected → audio chunk queued)
                              │
                        STT adapter transcribes chunk
                              │
                        Backend ──transcript text──► UI (shown in message box)
                              │
                        (loop until user clicks stop)
                              │
  UI ──"stop listening"──► Backend stops recording
User edits text → Enter → normal chat flow
```

### Voice output (TTS)

```text
Backend streams answer tokens → UI (always, as text)
  │
  └── speak button is ON?
        │
        ▼
      TTS adapter converts text → audio
      sounddevice plays audio on speakers
      UI shows "speaking" state + stop-speaking button
      (no audio travels over the WebSocket)
```

---

## 6. Folder layout

Top-level folders stay consistent across the project. Changes to top-level layout require maintainer review.

```text
jinn/
├── AGENTS.md               rules for AI coding assistants
├── README.md
├── LICENSE                 AGPL-3.0
├── .gitignore
├── .gitattributes
├── .editorconfig
├── .github/
│   ├── ISSUE_TEMPLATE/     issue templates for tasks, bugs, features, docs
│   ├── pull_request_template.md
│   └── workflows/          CI workflows
├── docs/
│   ├── SCOPE.md
│   ├── architecture/       this document and 01- through 15-
│   ├── milestones/         one file per milestone (m0- through m10-)
│   └── adr/                Architecture Decision Records
├── ui/                     Electron + React + TypeScript
└── backend/                Python + FastAPI + tool servers
```

Internal module layouts evolve cleanly within `ui/` and `backend/` following `04-conventions.md` and the component architecture docs (`05`–`15`).

---

## 7. Document map

All paths are relative to `docs/architecture/` unless noted. This registry fixes the planned files in `docs/architecture/` and `docs/milestones/` so contributors know what documents exist and which component specs remain to be written as milestones progress.

| Document | Status | What it covers |
|---|---|---|
| `../SCOPE.md` | Active | Product vision, scope boundaries, and non-negotiable safety guarantees |
| `../../AGENTS.md` | Active | Rules for AI coding assistants working on Jinn |
| `00-master.md` | Active | This document — system overview, pluggable interfaces, rules, doc map, and delivery roadmap |
| `01-repo-setup.md` | Active | Prerequisites, package managers, lockfiles, git/PR workflow, and check commands |
| `02-ci-cd.md` | Active | Three-OS CI pipeline, secret scanning, and workflow rules |
| `03-testing.md` | Active | Test strategy, fakes, safety invariants, and milestone test expectations |
| `04-conventions.md` | Active | Naming, modularity, typing, config, constants, friendly errors, and logging |
| `05-protocol.md` | Active (M1+) | WebSocket handshake, Origin/first-frame auth, message types, and error codes |
| `06-backend-agent.md` | Active (M1+) | Backend layout, `AgentLoop`, `LLMProvider`, `OpenAICompatProvider`, and concurrency |
| `07-ui.md` | Active (M1+) | Electron shell (`app://jinn`), CSP, React + Tailwind architecture, and screens |
| `08-ai-sources-catalog.md` | Planned (M2+) | Catalog schema, `OpenAICompatProvider`, Ollama flow, first-run setup, Settings |
| `09-speech.md` | Planned (M7–M8) | STT and TTS adapters, pause detection, model lifecycle, memory modes |
| `10-mcp-tools.md` | Planned (M4–M6) | MCP client, tool server layout, built-in & third-party servers, `SearchProvider` adapters |
| `11-safety.md` | Planned (M4–M6) | Approval enforcement, prompt injection defense, web fetch restrictions, action log |
| `12-storage.md` | Active (M1; SQLite M3) | Settings file format, rotating log files, SQLite schema, history deletion |
| `13-os-adapter.md` | Active (M1+) | Keychain, app-data path, child-process orphan prevention, and OS actions |
| `14-performance.md` | Planned (M7, M10) | Performance targets and measurement spike |
| `15-release.md` | Planned (M9+) | Cross-platform installer builds, unsigned test builds, distribution |
| `../milestones/m0-bootstrap.md` … `m10-hardening.md` | Roadmap | One milestone file per delivery step (see §8) |
| `../adr/` | Active | Architecture Decision Records (`0000-template.md` is the template) |

---

## 8. Delivery roadmap and milestones

Milestones define the planned sequence for delivering the current scope (`docs/SCOPE.md`). Milestones whose dependencies are satisfied (for example `M2`, `M3`, and `M4` once `M1` is complete) can progress in parallel without dependency conflicts.

| M | Milestone | File | Delivers | Depends on | Key docs |
|---|---|---|---|---|---|
| 0 | **Bootstrap** | `m0-bootstrap.md` | Repo, 3-OS CI, lockfiles, placeholder tests | — | `01`, `02` |
| 1 | **Core app & streaming chat** | `m1-core-chat.md` | Electron shell, WebSocket link, `LLMProvider` + `OpenAICompatProvider`, streaming chat UI, keychain basics | M0 | `05`, `06`, `07`, `12`, `13` |
| 2 | **Providers, catalog & settings** | `m2-providers-settings.md` | Catalog schema & file, first-run setup, Settings (with optional base URL override), connectivity test, Ollama pull hint | M1 | `06`, `07`, `08`, `12`, `13` |
| 3 | **Chat history** | `m3-chat-history.md` | SQLite storage behind `ChatStore` + `MemoryStore` stub, chat list, "New chat", and delete | M1 | `05`, `06`, `07`, `12` |
| 4 | **MCP, safety gate & shell** | `m4-mcp-safety-shell.md` | Backend safety gate, user approval flow, readable action log, MCP stdio client, built-in shell tool | M1 | `05`, `06`, `07`, `10`, `11` |
| 5 | **Local system tools** | `m5-local-tools.md` | Built-in MCP tools for files and folders, opening apps/files, system info, and clipboard | M4 | `07`, `10`, `11`, `13` |
| 6 | **Web & third-party tools** | `m6-web-third-party-tools.md` | SSRF-safe web fetch, `SearchProvider` adapter, manual third-party MCP server config + warning, action log viewer | M4 | `07`, `10`, `11` |
| 7 | **Speech to text** | `m7-stt.md` | Mic capture, pause detection, OpenAI + local STT worker behind `STT` interface, idle unload | M1, M2 | `05`, `07`, `09`, `14` |
| 8 | **Text to speech** | `m8-tts.md` | Speaker playback, OpenAI + local TTS worker behind `TTS` interface, idle unload, speak/stop controls | M1, M2 | `05`, `07`, `09`, `14` |
| 9 | **Packaging & installers** | `m9-installers.md` | Cross-platform installer builds for Windows, macOS, and Linux in CI | M1–M8 | `02`, `14`, `15` |
| 10 | **Hardening & release readiness** | `m10-hardening.md` | End-to-end safety audit, performance measurement and tuning, release verification | M9 | `03`, `11`, `14` |

### Milestone and task format

**Tasks** are the unit of execution — each task should be small enough to become a standalone GitHub issue (`.github/ISSUE_TEMPLATE/task.yml`) and land in a focused PR targeting `main`.

Milestone documents under `docs/milestones/` define **outcomes and boundaries**, never rigid source-file lists or step-by-step implementation scripts. Contributors decide the cleanest code and file structure inside `ui/` and `backend/` within `00-master.md` and `04-conventions.md`.

- **Goal & References** — What the milestone delivers, plus links to relevant `docs/architecture/` docs.
- **Out of Scope** — Adjacent work deferred to other milestones.
- **Tasks** — Independent, issue-ready items, each with:
  - **Title & Goal:** Clear summary of what it accomplishes.
  - **Depends on** *(optional)*: Only when blocked by another task.
  - **Done when:** Observable acceptance criteria, safety guarantees, and tests that prove completion.
