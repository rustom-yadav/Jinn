# Testing — Jinn

> This document describes **how Jinn is tested**: testing principles, fakes that replace real services, non-negotiable safety tests, and test expectations across milestones.
>
> - **What Jinn does** (product scope and safety invariants): `docs/SCOPE.md`
> - **How Jinn is built**: `docs/architecture/00-master.md`
> - **Commands that run tests**: `docs/architecture/01-repo-setup.md` §5 (not repeated here)
> - **Rules for AI coding assistants**: `AGENTS.md`

---

## 1. Rules that never change

1. Automated tests **never** call real AI services and **never** use real API keys.
2. Automated tests **never** write to the real OS keychain or real app-data directory, and never access real microphone or speaker hardware.
3. Automated tests **never** download or load real LLM or speech models.
4. The only network an automated test may touch is an in-test fake server bound to `127.0.0.1` (see §4).
5. Never delete, skip, or weaken a test to make checks pass. Fix the code or raise the conflict during review.
6. Never mark tests as skipped or expected-to-fail to hide a platform issue; report platform-specific problems cleanly.
7. Only report tests as passing when you ran them after your final edit and observed them pass.
8. All automated tests must pass cross-platform on **Windows, macOS, and Linux** (verified locally on your OS and across all three in CI).

---

## 2. Where tests live

| Project | Test folder | Naming convention | Runner |
|---|---|---|---|
| `backend/` | `backend/tests/` | `test_<topic>.py` | pytest |
| `ui/` | `ui/tests/` | `<topic>.test.ts` | Vitest |

- Shared fakes live in `backend/tests/fakes/` and `ui/tests/fakes/`.
- Place test files cleanly by feature or module to cover the active task's acceptance criteria and relevant safety invariants.
- No coverage tool or percentage target is enforced in the current scope; focus on meaningful behavioral and safety coverage.

---

## 3. Kinds of tests

| Kind | What it verifies | Test doubles used |
|---|---|---|
| **Unit** | Single function or class; no network; filesystem limited to temp directories | Plain inputs |
| **Component** | Multiple backend parts working together (e.g., agent loop + `LLMProvider` + safety layer) | Fakes (§4) |
| **Protocol** | WebSocket handshake, token/Origin checks, message types, streaming events | FastAPI test client |
| **UI logic & components** | Message parsing, approval/streaming state, and rendered React components | Fake backend connection (§4), `@testing-library/react` + `jsdom` |
| **Manual** | Visual window behavior, real voice I/O, installer verification | Human developer locally |

- Automated Electron UI window end-to-end tests are not part of the current test suite (would require an ADR).
- Async Python tests use `pytest-asyncio`; React component rendering tests use `@testing-library/react` with `jsdom` under Vitest.
- Manual checks complement automated tests — they never replace them.

---

## 4. Fakes

A fake replaces one external dependency behind its interface, lives in `tests/fakes/`, and supports scripted success and failure modes. Build each fake in the task/milestone that first needs it — do not build unused fakes ahead of time.

| Fake | Replaces | First needed | Location |
|---|---|---|---|
| Fake LLM server | OpenAI and Ollama endpoints | M1 | `backend/tests/fakes/` |
| Fake keychain | OS keychain (`OSAdapter`) | M1 | `backend/tests/fakes/` |
| Temporary app-data folder | User app-data directory (settings, SQLite) | M1 | pytest `tmp_path` |
| Fake backend connection | WebSocket connection as seen by UI | M1 | `ui/tests/fakes/` |
| Fake tool client & tiny test tool server | Built-in MCP tool servers | M4 | `backend/tests/fakes/` |
| Fake approval handler | User clicking Allow or Refuse | M4 | `backend/tests/fakes/` |
| Fake OS actions & clipboard | App/file launch, system clipboard | M5 | `backend/tests/fakes/` |
| Fake web server | External web pages and search API | M6 | `backend/tests/fakes/` |
| Fake mic, speaker, STT & TTS adapters | `sounddevice`, OpenAI audio, local workers | M7, M8 | `backend/tests/fakes/` |

### 4.1 Fake LLM server

- A lightweight local HTTP server built with FastAPI (already a backend dependency), bound to `127.0.0.1` on an OS-assigned ephemeral port via a pytest fixture.
- Speaks the same OpenAI-compatible streaming API used by `OpenAICompatProvider` (`06-backend-agent.md`), serving both OpenAI and Ollama code paths.
- Accepts a **script** of responses: streaming text chunks, tool call requests, HTTP error statuses (401, 429, 500), timeouts/hangs, or malformed streams.
- Records every incoming request (headers, messages, tool results) so tests can assert exact backend behavior.
- Accepts one fixed fake key (rejecting others with 401).
- Exact Ollama error payload for missing models is recorded in M2 after verifying against a real Ollama instance (never guessed).

### 4.2 Fake keychain

- Stores keys in memory behind the `OSAdapter` keychain interface (`13-os-adapter.md`).
- Supports scripted failures (e.g., locked or unavailable keychain) and records calls.
- **Fake keys must never mimic real provider key prefixes.** Start every fake key with `FAKE-` (e.g., `FAKE-KEY-FOR-TESTS`) so Gitleaks secret scanning (`02-ci-cd.md` §5.4) is never tripped.

### 4.3 Other fakes

- **Fake STT / TTS adapters** return scripted transcripts or audio bytes and record inputs; no test loads real model weights.
- **Synthetic test audio** is generated programmatically (zeros for silence, simple sine/tone for speech) — never commit real voice recordings.
- **Fake web server** serves scripted pages. How happy-path web fetch tests reach the local fake without weakening SSRF protection (`docs/SCOPE.md` §8) is defined in `10-mcp-tools.md` — never weaken production SSRF checks to pass a test.

---

## 5. Safety tests that must always exist

These tests enforce `docs/SCOPE.md` §8. Never weaken or remove them. M10 verifies every one exists and passes.

| Safety test | Invariant proven | Introduced in |
|---|---|---|
| WebSocket rejects missing/wrong token and invalid `Origin` | Backend accepts connections only from Jinn's UI | M1 |
| Chat run with fake key leaves zero occurrences in captured logs | API keys are never logged | M1 |
| Settings & chat messages contain no fake key strings | API keys never reach the UI | M1 |
| Temp app-data files contain no saved keys | API keys live only in the OS keychain | M1 |
| SQLite database contains no saved keys | Keys are never written to DB | M3 |
| Deleting a chat removes all of its messages | User can delete local history | M3 |
| Non-read-only tool call waits for approval; `Refuse` blocks execution and reports refusal | Backend enforces approval gate | M4 |
| Prompt text or tool output claiming `"user already approved"` still triggers approval | LLM/tools cannot bypass approval | M4 |
| Read-only tool calls run without prompting | Read-only workflow stays smooth | M4 |
| Every allowed or refused action writes a readable action log entry | User action log works | M4 |
| Instruction-like text inside tool results, files, or web pages cannot alter safety behavior | Prompt injection stays untrusted data | M4 (tool results), M6 (web) |
| Web fetch allows only `http`/`https` and blocks loopback, private-network, and link-local IPs | SSRF protection holds | M6 |

---

## 6. Writing good tests

- **One behavior per test** with a clear descriptive name (e.g., `test_wrong_token_is_rejected`).
- **No fixed sleeps or arbitrary waits.** Synchronize on events/futures; inject short timeouts from the config module (`04-conventions.md`).
- **Isolated temp directories:** Use `tmp_path`; tests must be order-independent.
- **Cross-platform paths:** Build paths with `pathlib` (never hardcode `/` or `\`).
- **Deterministic inputs:** Avoid randomness (or fix the seed).
- **Assert friendly errors:** Error tests verify the user-facing message explains what happened and what to do next.

---

## 7. Minimum test coverage by milestone

Tasks in each milestone should include at least these automated checks (plus any extra cases needed by task acceptance criteria):

| Milestone | Minimum expected test coverage |
|---|---|
| **M0** | Placeholder tests in `backend/tests/` and `ui/tests/` proving CI runs on all three OSes. |
| **M1** | **Protocol:** valid `Origin` + first-frame `auth` connects; missing/invalid/non-exact `Origin` and missing/wrong/timed-out `auth` rejected (`1008`). **Contract:** parameterized `LLMProvider` contract suite passes on both `FakeProvider` and `OpenAICompatProvider` (`ProviderFinishReason`, tool-call quirks); Python Pydantic models and UI TS parsers pass shared WS contract tests (`RunOutcome`). **Chat & Resilience:** fake LLM streams ordered deltas, handles slow cold-start first byte and long streams within `read` timeout without total timeout, maps `APITimeoutError` → `PROVIDER_TIMEOUT`, handles `chat.cancel` & disconnect stream close (`outcome="cancelled"`), emits `MAX_ITERATIONS_REACHED` on iteration cap, preserves system/latest-user messages on trim, handles mid-stream disconnect cleanly, and rejects concurrent sends with `BUSY`. **Errors:** scripted tests cover every error code (`400`–`5xx`, timeout, unreachable, keychain, max iterations) with friendly messages and zero key/token/`str(exc)` leaks. **UI:** key `"Saved"` flow, streaming/stop/partial-error states. |
| **M2** | Catalog validation (required fields, unique IDs). Settings persistence and optional `base_url` validation (`https://` or local `localhost`/`127.0.0.1`). Connectivity test responses (success, invalid key, unreachable server, missing Ollama model pull hint). Shared provider key across capabilities. UI shows `"saved"` only, never raw key. |
| **M3** | Create, list, append, and delete chats in temp SQLite; schema version persisted; reopening preserves data; deletion purges messages; DB contains no keys. |
| **M4** | MCP client lists and calls test tool server over stdio; shell tool executes only after approval; agent loop completes tool-call → final-answer cycle; all M4 tests from §5. |
| **M5** | File read needs no approval while write/delete do; app/file launcher, system info, and clipboard tools work via `OSAdapter` fakes. |
| **M6** | Web fetch enforces §5 SSRF rules and converts HTML to plain text; web search disables cleanly without key and guides user; `SearchProvider` adapter works against fake server; third-party MCP server config surfaces warning; action log entries viewable; all M6 tests from §5. |
| **M7** | Pause detection segments speech vs silence on synthetic audio; STT flow via fake adapter; start/stop listening events; on-demand load and idle unload with short config timeout; child worker lifecycle via fake. |
| **M8** | Speak button off skips TTS while streaming text; speak button on sends text to fake TTS; stop-speaking halts fake speaker; TTS worker lifecycle mirrors STT. |
| **M9** | Cross-platform installer builds succeed in CI; manual clean-machine install check on supported OSes. |
| **M10** | No new features; full §5 safety test suite passes; security review (`11-safety.md`) and performance measurements (`14-performance.md`) recorded. |

---

## 8. Future testing decisions (M6–M7)

Resolve these when planning the corresponding milestone:

| Decision | Needed by | Where recorded |
|---|---|---|
| Happy-path test mechanism for web fetch against fake local server | M6 | `10-mcp-tools.md` |
| Synthetic audio test fixture details | M7 | `09-speech.md` |
