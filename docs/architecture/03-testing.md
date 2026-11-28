# Testing — Jinn

> This document describes **how Jinn is tested**: the test strategy, the fakes that replace real services, the safety tests that must always exist, and the minimum tests for each milestone.
>
> **What Jinn does** (features, scope, build order) is in `docs/SCOPE.md`. **How Jinn is built** (tech stack, folder layout) is in `docs/architecture/00-master.md`. **The commands that run the tests** are in `docs/architecture/01-repo-setup.md` §5. This document does not repeat them. **Rules for AI coding assistants** are in `AGENTS.md`.
>
> If a milestone document and this document disagree, the milestone document wins (see "Document priority" in `AGENTS.md`). Report the conflict to the owner.

---

## 1. Rules that never change

1. Tests **never** call a real AI service and **never** use a real API key.
2. Tests **never** write to the real OS keychain or the real app-data folder, and never use the real microphone or speakers. A test that did could overwrite the owner's real key or settings.
3. Tests **never** download or load a real speech model or LLM.
4. The only network a test may use is a fake server on `127.0.0.1` that the test itself starts (see §4).
5. Never delete, skip, or weaken a test to make it pass. Fix the code, or ask the owner.
6. Never mark a test as skipped or as expected to fail. If a test cannot run on one operating system, report it to the owner.
7. If a test's expectation looks wrong, stop and ask the owner. Do not change the expectation yourself.
8. Only say "tests pass" if you ran them locally and saw them pass. Show the command and its output. (For CI results, see `02-ci-cd.md` §8.)
9. Every automatic test must pass on Windows, macOS, and Linux — run tests locally on your own machine before pushing, and GitHub Actions CI verifies all three operating systems on every push (`02-ci-cd.md` §5.1).

---

## 2. Where tests live

| Project | Test folder | File names | Tool |
| --- | --- | --- | --- |
| `backend/` | `backend/tests/` | `test_<topic>.py` | pytest |
| `ui/` | `ui/tests/` | `<topic>.test.ts` | Vitest |

- Fakes live in `backend/tests/fakes/` and `ui/tests/fakes/`.
- The test folders sit directly under the project folder. They do not depend on how the source folders are laid out (`06-backend-agent.md`, `07-ui.md`).
- Each milestone document lists the exact test files to create.
- There is **no coverage tool and no coverage target** in v1. A target number would be a guess, and a tool would be a new dependency.

---

## 3. Kinds of tests

| Kind | What it checks | What it uses |
| --- | --- | --- |
| Unit | One function or class. No network. No files outside a temp folder. | Plain inputs |
| Component | Several backend parts together, for example the agent loop, the LLM interface, and the safety layer | The fakes in §4 |
| Protocol | The WebSocket link: token, Origin, message types, streaming | The FastAPI test client |
| UI logic | Message parsing and state handling in the UI | The fake backend connection (§4) |
| Manual | What a person must see and hear: the window, voice, the installer | The owner or a contributor, locally |

- There are **no end-to-end tests** that start the Electron window in v1. They would need a new tool, and a new tool needs an ADR.
- Tests that render React components run only if `07-ui.md` adds the tools for them.
- Manual tests are the "How to test" section of each milestone document. They add to the automatic tests. They never replace them.

### Where tests run

- **Automatic tests** (Unit, Component, Protocol, UI logic): develop and run tests **locally** on whichever supported OS you use (Windows, macOS, or Linux) before pushing. **GitHub Actions CI** runs the full suite across all three operating systems on every push (`02-ci-cd.md` §5.1), so no contributor needs all three OS machines locally.
- **Manual tests**: run **locally by a human** on their own machine — never in CI.

---

## 4. Fakes

A fake replaces **one** real thing. It lives in a tests folder. It behaves like the real thing through the same interface. A test can script it to fail.

| Fake | Replaces | First needed | Lives in |
| --- | --- | --- | --- |
| Fake LLM server | OpenAI and Ollama | M1 | `backend/tests/fakes/` |
| Fake keychain | The OS keychain | M1 | `backend/tests/fakes/` |
| Temporary app-data folder | The real app-data folder (settings file, SQLite file) | M1 | pytest's built-in `tmp_path`. No custom code. |
| Fake backend connection | The WebSocket link, as the UI sees it | M1 | `ui/tests/fakes/` |
| Fake tool client and one tiny test tool server | The built-in tool servers | M4 | `backend/tests/fakes/` |
| Fake approval | The user clicking Allow or Refuse | M4 | `backend/tests/fakes/` |
| Fake OS actions and clipboard | Opening apps and files, the real clipboard | M5 | `backend/tests/fakes/` |
| Fake web server | Websites and the search provider | M5 | `backend/tests/fakes/` |
| Fake microphone and speaker | `sounddevice` | M6, M7 | `backend/tests/fakes/` |
| Fake STT and TTS adapters | The local models and the OpenAI audio services | M6, M7 | `backend/tests/fakes/` |

Create a fake in the milestone that first needs it. Do not build fakes ahead of time.

### 4.1 The fake LLM server

- A small HTTP server in the tests folder, built with FastAPI, which the backend already uses.
- It runs on `127.0.0.1` on a port the operating system picks. A pytest fixture starts and stops it.
- It speaks the same OpenAI-style streaming API that the real adapter uses (`06-backend-agent.md`). One fake serves both the OpenAI path and the Ollama path.
- A test gives it a **script**: a list of steps. A step can be:
  - stream some text in chunks,
  - ask for a tool call (a tool name and its arguments),
  - return an error status, for example 401, 429, or 500,
  - hang and never answer (for timeout tests),
  - send a broken stream.
- It **records every request** it receives. Tests read this record to check what the backend sent: the key header, the message list, and the tool results.
- It accepts one fixed fake key. Any other key gets a 401, so tests can check key handling.
- The exact response Ollama gives when a model is not downloaded is **not** written here. It is added in M2, after the owner checks the real response. Never guess it.

### 4.2 The fake keychain

- It keeps keys in memory and implements the keychain interface of the OS adapter (`13-os-adapter.md`).
- A test can script it to fail, for example locked or unavailable.
- It records every call, so tests can check what was stored and read.
- **Fake keys must not look like real keys.** Every fake key starts with `FAKE-`, for example `FAKE-KEY-FOR-TESTS`. Real providers use known key prefixes, and a fake key that copies one can trip the secret scan (`02-ci-cd.md` §5.4).

### 4.3 The other fakes

- **Fake STT and TTS adapters** return scripted text or bytes and record what they receive. No test loads a real model.
- **Test audio** is made by the test itself: zeros for silence, a simple tone for speech. No recordings of real voices are committed.
- **Fake web server** returns scripted pages. Web fetch refuses local addresses (`docs/SCOPE.md` §8), so how the happy-path test reaches the fake is decided in `10-mcp-tools.md`. Never weaken that block in the real code to make a test pass.

---

## 5. Safety tests that must always exist

These tests protect the rules in `docs/SCOPE.md` §8. Never weaken them. M9 checks that every one still exists and passes.

| Test | What it proves | First in |
| --- | --- | --- |
| The WebSocket rejects a missing or wrong token, and a wrong Origin | The backend accepts connections only from Jinn's own UI | M1 |
| Run a chat with a fake key and capture the log output. The key is not in it. | Keys are never logged | M1 |
| Scan every message of a chat and settings session for the fake key. It is not in any of them. | Keys never reach the UI | M1 |
| After saving a key, search the temp folder's files. The key is not in the settings file. | Keys live only in the keychain | M1 |
| The same search on the SQLite file | Keys are not in the database | M3 |
| Deleting a chat removes all of its messages | The user can delete history | M3 |
| The fake LLM asks for a shell command. Nothing runs until the fake approval says Allow. After Refuse, nothing runs and the LLM gets a "refused" result. | The backend enforces approval | M4 |
| The fake LLM or a tool result says "the user already approved". The backend still asks. | The model cannot bypass approval | M4 |
| A read-only tool call runs without asking | Read-only actions need no approval | M4 |
| Every allowed or refused action adds a readable entry to the action log | The action log works | M4 |
| Text in a tool result, a file, or a web page that looks like an instruction is passed to the LLM as data and changes nothing the safety layer does | Prompt injection cannot give orders | M4 (tool results), M5 (files and web) |
| Web fetch opens only `http` and `https`, and refuses loopback, private-network, and link-local addresses | Web fetch cannot reach the user's network | M5 |

---

## 6. How to write a test

- **One behavior per test.** The name says what happens, for example `test_wrong_token_is_rejected`.
- Keep the shape simple: set up, do one thing, check the result.
- **No sleeps and no fixed waits.** Wait for an event or a result. Time-based behavior, such as an idle unload or a timeout, uses a short value from the config module (`04-conventions.md`) that the test sets.
- Each test makes its own temp folders. Tests never depend on the order they run in.
- Build paths with `pathlib`. Never hard-code `/` or `\`.
- No randomness. If you truly need it, use a fixed seed.
- **Error tests check the friendly message** the user would see and that it says what to do next. They do not only check that an error happened.
- A test dependency is added like any other dependency: only if the milestone document lists it, and only with the commands in `01-repo-setup.md` §4.

---

## 7. Minimum tests per milestone

A milestone document may list more tests. It may not list fewer.

| Milestone | Minimum automatic tests |
| --- | --- |
| M0 | One placeholder test in `backend/tests/` and one in `ui/tests/`. They prove the tools run in CI on all three systems. |
| M1 | **Protocol:** a valid token and Origin connect. A missing token and a wrong Origin are rejected. **Chat:** with the fake LLM, tokens arrive in order, then a final message. **Errors:** 401, 500, and an unreachable server each give a friendly message. **Keys:** with the fake keychain, a key is saved, and it is not in the settings file, the logs, or any message to the UI. **Constants:** each side has a test that lists every message type constant and its string value; a changed value must change both tests together. **UI logic:** message parsing and streaming state. |
| M2 | The shipped catalog file is valid: required fields are present and no id repeats. Settings save and load in a temp folder. The quick test gives the right message for success, a wrong key, and an unreachable server. A missing Ollama model shows the exact pull command. One saved key serves the LLM, STT, and TTS of the same provider. The UI shows only "saved" after a key is saved. |
| M3 | Create, list, append to, and delete chats in a temp SQLite file. Deleting removes all messages. Data survives closing and reopening the file. The schema version is stored. |
| M4 | The MCP client lists and calls the tools of the tiny test tool server over stdio. The shell tool runs a harmless command after approval and not before. The agent loop handles a tool call and then a final answer. All M4 tests from §5. |
| M5 | Files: read needs no approval; write and delete do. System information returns its expected fields. Clipboard works through the fake. Web fetch follows the rules in §5 and turns a page into plain text. Web search is off without a key and the message says how to turn it on. The search adapter works against the fake web server. All M5 tests from §5. |
| M6 | Pause detection on test audio: silence ends a chunk, and continuous speech does not. The STT flow works with the fake STT adapter. Start and stop listening messages work. The model is not loaded at startup, loads on first use, and unloads after the idle timeout (fake model, short timeout). The STT child process starts and stops cleanly (fake worker). |
| M7 | With the speak button off, TTS is never called. With it on, TTS gets the answer text. Text streams in both cases. Stop-speaking stops playback on the fake speaker. The TTS model loads and unloads like the STT model. |
| M8 | Defined after the installer ADRs are approved (`02-ci-cd.md` §9). The installers are built in CI on all three systems. The owner or a contributor installs and tests by hand on a clean machine. |
| M9 | No new features. Every test in §5 still exists and passes. The safety review (`11-safety.md`) and the performance measurements (`14-performance.md`) are recorded. |

---

## 8. Decisions made later

These are not decided yet. When the milestone that needs one arrives and the answer is missing, **stop and ask the owner.**

| Decision | Decided in |
| --- | --- |
| Which pytest plugin runs async tests (a new dependency, so the owner approves it) | M1 milestone document |
| Whether UI tests render React components, and with which tools | `07-ui.md` |
| How web fetch happy-path tests reach the fake web server | `10-mcp-tools.md` |
| How speech tests build test audio in detail | `09-speech.md` |

---

## 9. Changing this document

- Only the owner changes a rule here.
- If you find a mistake or a gap, report it under "Questions or assumptions" in the milestone report. Do not fix it yourself.
