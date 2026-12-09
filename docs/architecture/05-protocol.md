# WebSocket Protocol — Jinn

> This document defines the **local communication contract between UI and backend**: startup handshake, crash-safe process lifecycle, Origin validation, first-frame authentication, message envelope, typed constants, and error format.
>
> - **Related:** `docs/architecture/00-master.md` §4, `docs/architecture/04-conventions.md` §7–§8

---

## 1. Startup, port binding, and lifecycle handshake

The UI (Electron main process) spawns the Python backend as a child process on `127.0.0.1`.

1. **Token generation:** Electron generates a cryptographically random per-session token in memory (minimum 32 random bytes, URL-safe string).
2. **Private token handoff (`stdin` kept open):** Electron writes a single JSON line (`{"token": "<session_token>"}` — plus optional `"dev_origin": "http://localhost:<vite_port>"` only when running unpackaged under Vite) to the backend's `stdin`, flushes it, and **keeps `stdin` open** for the lifetime of the app. Tokens are never passed via CLI arguments or environment variables.
3. **Parent-crash watcher (thread-safe on Windows):** After reading line 1 from `stdin`, the backend monitors `stdin` on a **dedicated daemon thread** using blocking reads (avoiding unreliable `asyncio` pipe reads on Windows) and notifies the event loop via `loop.call_soon_threadsafe(...)` on EOF. When Electron exits or crashes (`stdin` pipe closes), the backend initiates clean shutdown and terminates all spawned child processes (with Windows Job Object `KILL_ON_JOB_CLOSE` / POSIX cleanup in `13-os-adapter.md` §3 guarding against hard-kill orphans).
4. **Pre-bound ephemeral port:** The backend creates and binds a TCP socket on `127.0.0.1:0`, reads the OS-assigned port, and passes that bound socket to the Uvicorn server.
5. **Readiness signal (`stdout` after app startup):** Only **after** FastAPI/Uvicorn application startup has completed and the server is actively accepting connections (e.g., via lifespan/post-startup hook), the backend writes a single JSON line (`{"port": <int>}\n`) to `stdout` and flushes it.
6. **Strict `stdout` / `stderr` isolation:** `stdout` is reserved exclusively for that single readiness JSON line. Configure Uvicorn with `access_log=False` and an explicit `log_config` routing all output to `sys.stderr`. Spawned child processes (MCP servers, local speech workers) must never inherit backend `stdout`.
7. **WebSocket endpoint:** The UI connects to `ws://127.0.0.1:<port>/ws` — never include the session token in the WebSocket URL query string.

---

## 2. Origin checks, authentication, and server hardening

Every WebSocket connection must pass strict Origin validation and first-frame authentication:

- **Origin check (before `accept()`):**
  - Reject connections with a missing or `null` `Origin` header.
  - Match `Origin` using **exact equality** against an allowed set (`origin in allowed_origins`) — never `startswith()` or prefix matching.
  - Packaged / default mode: allows **only** `"app://jinn"` (served via Electron's custom scheme; never `file://` or `localhost`).
  - Dev mode (only when Electron passes a validated `http://localhost:<port>` / `http://127.0.0.1:<port>` `dev_origin` in the `stdin` startup JSON): adds that single exact Vite origin for the session.
- **First-frame `auth` handshake:**
  - Immediately after connecting, the client must send `{"type": "auth", "token": "<session_token>"}` as its very first frame within `AUTH_TIMEOUT_SECONDS`.
  - The backend compares tokens as UTF-8 `bytes` using `secrets.compare_digest(received.encode("utf-8"), expected.encode("utf-8"))` (constant-time, safe against `TypeError` on non-ASCII inputs).
  - If the first frame is not `type == "auth"`, contains malformed JSON, has a missing/invalid token, or times out, the backend immediately closes the connection with close code `1008` (Policy Violation).
- **Server hardening:**
  - Disable FastAPI interactive docs endpoints (`docs_url=None`, `redoc_url=None`, `openapi_url=None`), set `access_log=False`, and route Uvicorn logs to `sys.stderr`.
  - Automated tests verify that neither API keys nor the WebSocket session token appear in logs.

---

## 3. Message envelope and typed constants

All WebSocket frames are UTF-8 JSON objects with a required `"type"` field:

```json
{
  "type": "<MESSAGE_TYPE>",
  "...": "payload fields"
}
```

- **Named constants only (`04-conventions.md` §7):** Every `"type"` string and `"code"` string is defined as a named constant once in `backend/` and once in `ui/`. Never scatter raw string literals in application code.
- **Cross-language contract tests (`03-testing.md` §7):** Backend defines canonical Pydantic v2 wire models for every WebSocket message. Both `pytest` and `Vitest` run contract tests against shared JSON fixtures (or exported schema checks) verifying exact parity of message types, payload fields, and error codes so Python and TypeScript types never drift apart.
- **Boundary validation:** Incoming JSON payloads on both sides are parsed and validated against typed schemas before handling. Unknown or malformed messages return a structured `error` frame without crashing the connection.

---

## 4. M1 message types

### UI → Backend

| Constant | Wire value | Payload fields | Purpose |
|---|---|---|---|
| `AUTH` | `"auth"` | `token: str` | Authenticate the newly opened WebSocket connection (must be first frame) |
| `CHAT_SEND` | `"chat.send"` | `request_id: str`, `content: str` | Send a user chat message for streaming response |
| `CHAT_CANCEL` | `"chat.cancel"` | `request_id: str` | Cancel an in-flight streaming response |
| `KEY_SAVE` | `"key.save"` | `provider: str`, `api_key: str` | Save provider API key to the OS keychain |
| `KEY_STATUS_GET` | `"key.status_get"` | `provider: str` | Ask whether a key is currently saved (never returns the key) |

### Backend → UI

| Constant | Wire value | Payload fields | Purpose |
|---|---|---|---|
| `AUTH_OK` | `"auth.ok"` | — | Confirm WebSocket authentication succeeded |
| `CHAT_DELTA` | `"chat.delta"` | `request_id: str`, `delta: str` | Stream one incremental text chunk of the assistant answer |
| `CHAT_DONE` | `"chat.done"` | `request_id: str`, `outcome: str` | Signal run completion (`"completed"`, `"truncated"`, or `"cancelled"`) |
| `KEY_STATUS` | `"key.status"` | `provider: str`, `is_saved: bool` | Report whether a key is stored in the OS keychain |
| `ERROR` | `"error"` | `request_id: str \| None`, `code: str`, `message: str` | Report a friendly, actionable error |

---

## 5. Error payloads and codes

Every `error` message sent to the UI must explain **what happened** and **what to do next** (`04-conventions.md` §8) — never raw stack traces, exception names, local file paths, or API keys.

Initial M1 error codes (defined as constants on both sides; every user-facing message explains what happened and what to do next):

| Error code | When it happens | User-facing message |
|---|---|---|
| `INVALID_MESSAGE` | Malformed JSON or unknown WebSocket message type | `"Jinn received an invalid message from the interface. Try the action again or restart the app."` |
| `BUSY` | A chat run is already in progress on the session | `"A response is already in progress. Wait for it to finish or stop it before sending another message."` |
| `KEY_MISSING` | Selected provider requires an API key that is not stored | `"No API key is saved for this provider. Enter your API key in Settings to continue."` |
| `AUTH_FAILED` | Provider rejected the API key (HTTP 401) | `"The API key was not accepted. Check your key in Settings and try again."` |
| `ACCESS_DENIED` | Key lacks access to the model or upstream proxy blocked it (HTTP 403) | `"Access to this model or endpoint was denied. Check your account permissions or provider settings."` |
| `MODEL_NOT_FOUND` | Requested model or endpoint was not found (HTTP 404) | `"The selected model was not found. Choose another model or verify it is installed on your provider."` |
| `CONTEXT_TOO_LONG` | Prompt/history exceeded context limit (HTTP 400 `context_length_exceeded`) | `"This conversation is too long for the model's context limit. Start a new chat or shorten your message."` |
| `INVALID_REQUEST` | Provider rejected request parameters or tool schema (HTTP 400) | `"The provider could not process this request. Check your model configuration and try again."` |
| `QUOTA_EXCEEDED` | Provider billing/usage quota exhausted (HTTP 429 `insufficient_quota`) | `"Your API quota has been reached. Check your provider billing or switch to another provider."` |
| `RATE_LIMITED` | Temporary upstream rate limit (HTTP 429) | `"Too many requests were sent too quickly. Wait a moment and try again."` |
| `PROVIDER_UNREACHABLE` | Network/connection failure reaching provider (`APIConnectionError`) | `"Jinn could not reach the AI provider. Check your internet connection or local provider and try again."` |
| `PROVIDER_TIMEOUT` | Provider did not respond or stalled within `read` timeout (`APITimeoutError`) | `"The AI provider took too long to respond (a local model may still be loading). Wait a moment and try again."` |
| `PROVIDER_ERROR` | Upstream server error (5xx) or unexpected stream failure | `"The AI provider encountered an error. Wait a moment and try again."` |
| `MAX_ITERATIONS_REACHED` | Agent loop hit `MAX_AGENT_ITERATIONS` without a final response | `"Jinn stopped after reaching the maximum number of steps. Try breaking your request into smaller parts."` |
| `KEYCHAIN_ERROR` | OS keychain is locked or unavailable | `"Jinn could not access your OS keychain. Unlock your system keychain and try again."` |

---

## 6. Concurrency, cancellation, and mid-stream failures

- **Single active WebSocket:** Jinn runs one desktop window, so only one authenticated WebSocket session is active at a time. If a new authenticated connection opens, any stale previous connection is closed and its active run is cancelled cleanly.
- **Single active chat run (`BUSY`):** Only one chat run executes at a time. If `chat.send` arrives while another run is active, the backend rejects the new request with an `error` frame (`code: "BUSY"`) rather than queuing or interleaving streams.
- **Cancellation:** Receiving `chat.cancel` for the active `request_id` or losing the WebSocket connection immediately cancels the running task, closes the upstream provider stream, and emits `chat.done` with `outcome: "cancelled"` (when the socket is still open). Any partial text already streamed remains visible in the UI marked as cancelled.
- **Mid-stream failure policy:** If an error occurs after one or more `chat.delta` chunks were sent, the backend emits `error` (carrying the same `request_id`) without emitting `chat.done`. The UI keeps already-received partial text visible marked as incomplete alongside the error banner, rather than erasing text mid-read.

---

## 7. Future protocol extensions

New message types are added here as later milestones arrive:
- **M2:** Catalog listing, provider/model selection, `base_url` override, and quick connectivity test.
- **M3:** Chat history list, load, create, and delete events.
- **M4:** Tool approval request and allow/refuse response events.
- **M7–M8:** Speech-to-text listening controls/transcripts and text-to-speech playback controls.
