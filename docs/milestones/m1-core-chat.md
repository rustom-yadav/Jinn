# M1 — Core App & Streaming Chat

> **Status:** Planned

## Goal & References

Deliver a working end-to-end desktop application skeleton: an Electron window connected to the Python FastAPI backend over an authenticated localhost WebSocket, storing an API key safely in the OS keychain and streaming text chat responses through the `LLMProvider` interface.

- **References:** `docs/architecture/00-master.md`, `docs/architecture/01-repo-setup.md`, `docs/architecture/03-testing.md`, `docs/architecture/04-conventions.md`, `docs/architecture/05-protocol.md`, `docs/architecture/06-backend-agent.md`, `docs/architecture/07-ui.md`, `docs/architecture/12-storage.md`, `docs/architecture/13-os-adapter.md`

---

## Out of Scope

- Bundled provider catalog UI, Ollama setup flow, and full Settings screen (M2).
- SQLite chat history persistence, chat list sidebar, and delete (M3).
- MCP client, safety approval gate, and tool servers (M4–M6).
- Speech-to-text and text-to-speech (M7–M8).

---

## Tasks

### Task 1: Backend OS adapter, settings store, and core modules

**Goal:** Build the backend's `config`, `constants`, `errors`, `OSAdapter` (keychain + cross-platform app-data path), `SettingsStore` (`settings.json`), and `stderr` + rotating technical logging foundation.

**Done when:**
- [ ] `OSAdapter` saves, reads, and deletes API keys via `keyring`, resolves cross-platform app-data paths using `pathlib`, and provides child-process orphan prevention (Windows Job Object `KILL_ON_JOB_CLOSE` / POSIX cleanup) (`13-os-adapter.md`).
- [ ] `SettingsStore` reads and atomically writes validated `settings.json` without ever storing secrets (`12-storage.md`).
- [ ] Technical logging writes only to `stderr` (never `stdout`) and rotating log files, and never logs API keys or user message text (`04-conventions.md` §9).
- [ ] Unit tests using `FakeOSAdapter` and `tmp_path` pass, including scripted keychain failure cases returning friendly errors.

### Task 2: Backend `LLMProvider`, `OpenAICompatProvider`, and cancellable agent loop

**Goal:** Implement the provider-agnostic `LLMProvider` dataclass contract (`Message`, `ToolSpec`, `ToolCall`, `StreamEvent`), `OpenAICompatProvider` using `AsyncOpenAI`, `ConversationStore` (`InMemoryConversationStore`), and a protocol-agnostic, cancellable agent loop emitting domain events.

**Depends on:** Task 1

**Done when:**
- [ ] `LLMProvider` defines normalized immutable dataclasses (`Message`, `ToolSpec`, `ToolCall` with optional `raw_arguments_error`, `TextDeltaEvent`, `ToolCallEvent`, `DoneEvent(finish_reason: ProviderFinishReason)`) without leaking OpenAI shapes (`06-backend-agent.md` §2).
- [ ] `OpenAICompatProvider` configures `AsyncOpenAI` with `max_retries=0` and granular `httpx.Timeout` (short `connect`, generous `read` covering cold-start load, no total timeout), reads `base_url`/optional key from settings + `OSAdapter`, normalizes tool-call quirks (indexed fragments, `""` → `{}`, unique fallback IDs, malformed JSON → `raw_arguments_error`, `"stop"` with tool calls → `"tool_calls"`), and closes its HTTP stream cleanly on cancellation (`06-backend-agent.md` §3).
- [ ] Errors map strictly by SDK exception class and `error.code` (covering 400 `CONTEXT_TOO_LONG`/`INVALID_REQUEST`, 401 `AUTH_FAILED`, 403 `ACCESS_DENIED`, 404 `MODEL_NOT_FOUND`, 429 `QUOTA_EXCEEDED`/`RATE_LIMITED`, `APITimeoutError` → `PROVIDER_TIMEOUT`, `APIConnectionError` → `PROVIDER_UNREACHABLE`, and 5xx/stream `PROVIDER_ERROR`), logging only safe metadata without `str(exc)` (`06-backend-agent.md` §3).
- [ ] `AgentLoop` manages conversation turns via `InMemoryConversationStore` + `DEFAULT_SYSTEM_PROMPT`, executes inside a cancellable task with `MAX_AGENT_ITERATIONS` (`AgentFailed(MAX_ITERATIONS_REACHED)`), trims middle history without dropping `system` or latest `user`, enforces 1:1 `ToolCall` → `tool` `Message` integrity & explicit-only approval semantics (`RunChannel` seam), applies `"cancelled"`/`"failed"` partial-text retention policies, and emits domain events without protocol coupling or SDK imports (`06-backend-agent.md` §4).
- [ ] A shared parameterized `LLMProvider` contract test suite passes on both `FakeProvider` and `OpenAICompatProvider` (via fake FastAPI LLM server on `127.0.0.1`), plus tests for slow cold-start first token & long active streams within `read` timeout, `PROVIDER_TIMEOUT`, tool-call quirks, stream cancellation, `MAX_ITERATIONS_REACHED`, trimmer invariants, mid-stream disconnect, and every mapped error code (`06-backend-agent.md` §5).

### Task 3: Backend FastAPI WebSocket server, transport mapping, and startup handshake

**Goal:** Expose the hardened localhost WebSocket endpoint with pre-bound `127.0.0.1:0` port reporting, threaded `stdin` crash-watch lifecycle (and child process termination), strict `Origin` checks, first-frame `auth`, Pydantic wire models, thin `AgentEvent` → WS mapping, and concurrency/cancellation enforcement.

**Depends on:** Task 2

**Done when:**
- [ ] Startup reads the session token JSON from `stdin`, watches `stdin` on a dedicated daemon thread (`call_soon_threadsafe` on EOF) to shut down cleanly and terminate child processes (`13-os-adapter.md` §3), pre-binds `127.0.0.1:0`, and emits `{"port": ...}` to `stdout` only after app startup completes — with Uvicorn logs (`log_config`) strictly on `stderr` (`05-protocol.md` §1).
- [ ] FastAPI disables `/docs`, `/redoc`, `/openapi.json`, and `access_log`; WebSocket rejects missing/`null` or non-exact `Origin` headers before `accept()`, and closes with `1008` on non-`auth` first frames, invalid/missing tokens (`secrets.compare_digest` on UTF-8 bytes), or `AUTH_TIMEOUT_SECONDS` timeout (`05-protocol.md` §2).
- [ ] Enforces single active WebSocket and single active chat run (returning `BUSY` for concurrent `chat.send`), cancels the active run via `chat.cancel` or disconnect, and validates/serializes all WS frames via canonical Pydantic models (`05-protocol.md` §3 & §6).
- [ ] `key.save` stores keys only in `OSAdapter`; `key.status_get` returns `is_saved` boolean only; transport maps `AgentTextDelta` → `chat.delta`, `AgentCompleted` → `chat.done` (with `outcome`), and `AgentFailed` → `error` (without emitting `chat.done` mid-stream).
- [ ] Protocol, contract, and safety tests verify `Origin`/`auth` rejection (including non-ASCII tokens), `BUSY`, `chat.cancel`, mid-stream disconnect, shared WS contract fixtures, and zero API key, session token, or `str(exc)` leaks in logs, `settings.json`, or WebSocket frames.

### Task 4: Electron shell, preload bridge, and UI WebSocket client

**Goal:** Set up Electron (`app://jinn` custom scheme, strict CSP), React, TypeScript, Vite, Tailwind CSS, secure preload bridging, child-process backend lifecycle management, and the typed UI WebSocket client.

**Depends on:** Task 3

**Done when:**
- [ ] Electron main spawns the Python backend, writes the random session token to `stdin` while keeping `stdin` open, reads the listening port from `stdout`, and terminates the backend cleanly on quit (`07-ui.md` §1).
- [ ] Packaged renderer loads via `app://jinn` (never `file://`) with strict CSP, `contextIsolation: true`, `nodeIntegration: false`, `sandbox: true`, and preload exposes `{ port, token }` strictly in memory (never `localStorage` or `sessionStorage`).
- [ ] UI `config`, `constants`, `errors`, and WebSocket client send `auth` as the first frame, wait for `auth.ok`, and handle reconnect/disconnect friendly errors and message parsing (`07-ui.md` §2–§3).
- [ ] Vitest tests verify cross-language WS contract fixtures (message types, error codes, and payload shapes matching `05-protocol.md`) and WebSocket client auth/message parsing/error handling using a fake backend connection.

### Task 5: M1 streaming chat UI and minimal API key setup

**Goal:** Build the M1 React UI for minimal API key entry and safe streaming text chat.

**Depends on:** Task 4

**Done when:**
- [ ] When no API key is saved, the UI prompts for the key, sends `key.save`, and shows `"Saved"` once confirmed — never storing or re-displaying the raw key (`07-ui.md` §3).
- [ ] Submitting a message sends `chat.send`, disables concurrent sends while streaming, provides a Stop button sending `chat.cancel`, renders incremental `chat.delta` tokens safely as React text (no `dangerouslySetInnerHTML` or raw HTML injection), finalizes on `chat.done` (`completed`/`truncated`/`cancelled`, keeping cancelled partial text visible), and on mid-stream `error` keeps partial text visible marked incomplete alongside the friendly error banner (`07-ui.md` §3).
- [ ] Component tests with `@testing-library/react` and `jsdom` verify key-saved state, streaming message updates, stop/cancel flow, safe text rendering, and error rendering against the fake backend connection (`03-testing.md` §7).
