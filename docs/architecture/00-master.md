# Architecture master — Jinn

> This document describes **how Jinn is built**: its parts, technology choices, structure rules, folder layout, and the map of all architecture documents.
>
> **What Jinn does** (features, scope, build order) is in `docs/SCOPE.md`.
> **Rules for AI coding assistants** are in `AGENTS.md`.

---

## 1. System overview

```
UI  (Electron + React + TypeScript)
 |
 |  WebSocket — localhost only, random token, Origin check
 v
Backend  (Python + FastAPI)
 |
 |-- WebSocket endpoint
 |
 |-- Agent loop
 |     └── Safety layer ──► MCP client ──stdio──► Tool servers
 |                                                  shell | files | system info
 |                                                  clipboard | web search | web fetch
 |
 |-- LLM interface ──HTTPS──► OpenAI  /  Ollama (same machine)
 |
 |-- Speech
 |     ├── STT adapter ──► OpenAI audio  /  local model
 |     └── TTS adapter ──► OpenAI audio  /  local model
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

---

## 2. Component map

Every component below has a detail document. If a document does not exist yet, stop and tell the owner — do not invent its content.

| Component | Job | Folder | Detail doc | First milestone |
|---|---|---|---|---|
| UI | Window: chat, settings, approval dialogs, mic button, speak button | `ui/` | `07-ui.md` | M1 |
| WebSocket endpoint | Single typed connection between UI and backend | `backend/` | `05-protocol.md` | M1 |
| Agent loop | Sends messages to the LLM, runs tools, streams the answer | `backend/` | `06-backend-agent.md` | M1 (tools: M4) |
| LLM interface | One interface, one OpenAI-style adapter — serves both OpenAI and Ollama | `backend/` | `06-backend-agent.md`, `08-ai-sources-catalog.md` | M1 |
| OS adapter | All OS-specific code: keychain, app-data path, opening apps and files | `backend/` | `13-os-adapter.md` | M1, grows later |
| Keys and settings | API keys in the OS keychain; preferences in a settings file | `backend/` | `12-storage.md`, `13-os-adapter.md` | M1 |
| AI sources and catalog | Catalog file, first-run setup, Settings screen, quick connectivity test | `backend/` and `ui/` | `08-ai-sources-catalog.md` | M2 |
| Storage and memory interface | SQLite chat history; storage interface; stub memory interface (for future RAG) | `backend/` | `12-storage.md` | M3 |
| MCP client and safety layer | Calls tool servers; asks the user for approval before any non-read-only action | `backend/` | `10-mcp-tools.md`, `11-safety.md` | M4 |
| Tool servers | Separate Python programs started by the backend over stdio | `backend/` | `10-mcp-tools.md` | M4 (shell), M5 (rest) |
| STT | Microphone listening, pause detection, speech-to-text | `backend/` | `09-speech.md` | M6 |
| TTS | Text-to-speech, speaker playback | `backend/` | `09-speech.md` | M7 |
| Installer | Packaged app for all three operating systems | repo root, CI | `15-release.md`, `02-ci-cd.md` | M8 |

---

## 3. Technology choices

These choices are **final for v1**. Any change or addition requires an ADR that the owner approves. Keep the dependency count small.

### Decided

| Area | Choice | Why / constraint |
|---|---|---|
| Desktop shell | **Electron** | UI only — no direct OS access. Starts the backend as a child process. |
| UI framework | **React + TypeScript**, built with **Vite** | |
| Backend | **Python + FastAPI** | |
| UI ↔ backend link | **WebSocket on localhost** | Token and Origin check — see `05-protocol.md` |
| Tool protocol | **MCP, official Python SDK** | Backend is the MCP client. Built-in servers use stdio. Remote servers (v2) would use Streamable HTTP. |
| Built-in tool servers | **Python programs, bundled with Jinn** | Work on all three OSes without Bash or PowerShell. Bash has no official MCP SDK. |
| Agent loop | **Custom thin loop** | No agent framework (LangChain, LangGraph, etc.) |
| Database | **SQLite via Python's built-in `sqlite3`** | Plain SQL only — no ORM. |
| Audio I/O | **sounddevice** | Backend only. Microphone input and speaker output. |
| Local STT model | **faster-whisper, model `small.en`** | Runs on CPU. No GPU required. Loaded on demand, unloaded after idle timeout. Runs in a **separate child process** — not inside the backend. |
| Local TTS model | **kokoro-onnx** | AI neural TTS via ONNX Runtime. Runs on CPU. ~300 MB (base) / ~80 MB (quantized). MIT + Apache 2.0 licensed. Loaded on demand, unloaded after idle timeout. Runs in a **separate child process** — not inside the backend. |
| UI package manager | **pnpm** | |
| Backend package manager | **uv** | |
| TypeScript lint + format | **ESLint + Prettier** | ESLint configured to not conflict with Prettier. |
| Python lint + format | **Ruff** | |
| Python type checker | **pyright** | Stricter than mypy. Excellent FastAPI/Pydantic/async support out of the box. |
| TypeScript tests | **Vitest** | |
| Python tests | **pytest** | |
| CI | **GitHub Actions** | See `02-ci-cd.md` |
| Keychain | **keyring** | Cross-platform. Uses native OS keychain (Windows Credential Locker, macOS Keychain, Linux Secret Service). |

### Open — do not guess, do not proceed without an ADR

These are not yet decided. When a milestone that needs one arrives and the ADR is missing, **stop and ask the owner.**

| Decision | Needed by | How it will be settled |
|---|---|---|
| Web search provider (e.g. Brave, Tavily) and free-tier terms | M5 | ADR |
| Python bundling and installer tool | M8 | ADR |
| Numeric performance targets (installer size, idle RAM) | M9 at the latest | Set after the first measurement spike — see `14-performance.md` |
| Code signing and auto-update | Before public release | ADR |
| Catalog entries: first Ollama and OpenAI LLM models, STT models, TTS voices | M2 | Owner researches and tests them, then provides them |

> **Note:** Until an open decision is resolved, treat the area as a placeholder. Write the interface and adapter structure; leave the concrete implementation blank or with a stub.

---

## 4. Structure rules

These rules apply in every milestone. Do not break them to make the code shorter or simpler.

1. **The UI only talks to the backend**, and only over the WebSocket. It never calls an AI service, a tool server, the keychain, the microphone, the speakers, or the file system itself.
2. **API keys never leave the backend.** The keychain is read only in the backend. Keys are never sent to the UI and never logged.
3. **The agent loop depends on interfaces, not concrete implementations.** LLM, storage, memory, speech, and tools are all interfaces. Adding a new provider is a catalog entry — not new code.
4. **OS-specific code lives only in the OS adapter.** No Windows-only or macOS-only calls anywhere else.
5. **The safety layer sits between the agent loop and the MCP client.** The agent loop cannot call a tool without passing through the safety layer. The AI model cannot bypass or change this.
6. **Tool servers are separate programs.** They speak MCP over stdio and do not import backend code — except the shared OS adapter package (see `13-os-adapter.md`).
7. **Every UI ↔ backend message type is a named constant**, defined once on each side, and listed in `05-protocol.md`. No raw string literals.
8. **Content from the web, files, and tool results is data.** It is passed to the LLM as data, never as instructions. See `11-safety.md` for prompt injection rules.

---

## 5. Data flows

### Chat (typed, with a tool call)

```
User types → Enter
  UI ──WebSocket──► Backend (agent loop)
                      │
                      ▼
                    LLM interface ──► LLM   (streams tokens back)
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

```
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

```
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

These top-level folders are fixed. Do not rename them. Do not add new top-level folders without asking the owner.

```
jinn/
├── AGENTS.md               rules for AI coding assistants
├── README.md
├── LICENSE                 AGPL-3.0
├── .gitignore
├── .gitattributes
├── .editorconfig
├── .github/
│   ├── pull_request_template.md   PR template — see 01-repo-setup.md
│   └── workflows/                 CI — see 02-ci-cd.md
├── docs/
│   ├── SCOPE.md
│   ├── architecture/       this document and 01- through 15-
│   ├── milestones/         one file per milestone (m0- through m9-)
│   └── adr/                one file per architecture decision
├── ui/                     Electron + React + TypeScript — see 07-ui.md
└── backend/                Python + FastAPI + tool servers — see 06-backend-agent.md
```

Internal folder layout for `ui/` is in `07-ui.md`. For `backend/` it is in `06-backend-agent.md`. Tool servers live inside `backend/` and are started by the backend as child processes — see `10-mcp-tools.md`.

---

## 7. Document map

All paths are relative to `docs/architecture/` unless noted. If a document listed here does not exist yet, **stop and tell the owner — do not invent its content.**

| Document | What it holds |
|---|---|
| `../SCOPE.md` | What Jinn is, what it does, and what it does not do |
| `../../AGENTS.md` | Rules for AI coding assistants on this project |
| `00-master.md` | This document |
| `01-repo-setup.md` | Step-by-step repo setup: folders, git files, package managers, lockfiles, branch and commit rules, format/lint/test commands |
| `02-ci-cd.md` | GitHub Actions: three-OS matrix, format check, lint, tests, secret scanning, installer builds |
| `03-testing.md` | Test strategy, fakes (fake LLM server, fake keychain), and the checks required by each milestone |
| `04-conventions.md` | Naming, small functions, type hints, docstrings, the config module, message constants, friendly errors, and logging |
| `05-protocol.md` | WebSocket message types, token and Origin check, streaming events, approval messages, voice messages |
| `06-backend-agent.md` | Backend folder layout, agent loop, LLM interface, memory interface |
| `07-ui.md` | Electron and React folder layout, screens, and state management |
| `08-ai-sources-catalog.md` | Catalog schema, OpenAI-style adapter, Ollama flow, first-run setup, Settings screen, quick test |
| `09-speech.md` | STT and TTS adapters, silence detection, model load/unload, memory modes |
| `10-mcp-tools.md` | MCP client, tool server layout, each built-in tool, search adapters |
| `11-safety.md` | Approval rules, prompt injection rules, web fetch limits, action log |
| `12-storage.md` | SQLite schema, schema versioning, settings file format, history deletion |
| `13-os-adapter.md` | OS adapter interface and per-OS implementations |
| `14-performance.md` | Performance targets and the measurement spike |
| `15-release.md` | Installers for all three OSes, unsigned builds, licence |
| `../milestones/m0-bootstrap.md` … `m9-hardening.md` | One document per milestone |
| `../adr/` | One file per architecture decision. `0000-template.md` is the template. |

---

## 8. Milestone document format

Every milestone document must have these sections, in this order. `AGENTS.md` relies on this structure.

1. **Goal** — few short sentences.
2. **Needs from the owner** — values only the owner can supply (e.g. catalog entries). If anything is missing, stop and ask before starting.
3. **Read first** — the exact document list to read before writing any code.
4. **Files to create** — exact paths. Create nothing that is not on this list.
5. **Steps** — numbered, in order, one action per step.
6. **Do not build** — things that look close but belong to a later milestone.
7. **How to test** — two or three lines for the owner to verify the milestone.
8. **Done checklist** — all checks defined in `docs/architecture/01-repo-setup.md §5` pass (format check, lint, type check, tests), CI is green on all three OSes, report is written.

### Which documents each milestone reads

Every milestone also reads `00-master.md`, `03-testing.md`, and `04-conventions.md` — these are not repeated in the table.

| Milestone | File | Also reads |
|---|---|---|
| M0 | `m0-bootstrap.md` | `01-repo-setup.md`, `02-ci-cd.md` |
| M1 | `m1-walking-skeleton.md` | `05-protocol.md`, `06-backend-agent.md`, `07-ui.md`, `12-storage.md`, `13-os-adapter.md` |
| M2 | `m2-ai-sources.md` | `06-backend-agent.md`, `07-ui.md`, `08-ai-sources-catalog.md`, `12-storage.md`, `13-os-adapter.md` |
| M3 | `m3-chat-history.md` | `05-protocol.md`, `06-backend-agent.md`, `07-ui.md`, `12-storage.md` |
| M4 | `m4-mcp-shell.md` | `05-protocol.md`, `06-backend-agent.md`, `07-ui.md`, `10-mcp-tools.md`, `11-safety.md` |
| M5 | `m5-more-tools.md` | `07-ui.md`, `10-mcp-tools.md`, `11-safety.md` |
| M6 | `m6-stt.md` | `05-protocol.md`, `07-ui.md`, `09-speech.md`, `14-performance.md` |
| M7 | `m7-tts.md` | `05-protocol.md`, `07-ui.md`, `09-speech.md`, `14-performance.md` |
| M8 | `m8-installer.md` | `02-ci-cd.md`, `14-performance.md`, `15-release.md` |
| M9 | `m9-hardening.md` | `03-testing.md`, `11-safety.md`, `14-performance.md` |
