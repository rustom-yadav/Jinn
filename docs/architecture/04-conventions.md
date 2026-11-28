# Conventions — Jinn

> This document describes **how code is written in Jinn**: naming, small functions, type hints, docstrings, the config module, message constants, friendly errors, and logging.
>
> **What Jinn does** (features, scope, build order) is in `docs/SCOPE.md`. **How Jinn is built** (tech stack, folder layout, structure rules) is in `docs/architecture/00-master.md`. **Formatting** (indentation, quotes, line length) is done by the formatter, not by hand. The commands are in `docs/architecture/01-repo-setup.md` §5. **Rules for AI coding assistants** are in `AGENTS.md`.

---

## 1. The main ideas

1. **Simple beats clever.** Write the plainest code that works.
2. **Small functions, one job each.** One job per file.
3. **Good names.** A new reader should understand the code without a comment.
4. **Pass things in.** No hidden global state.
5. **Errors are for people.** The user gets a friendly message. The log gets the technical detail.

---

## 2. Naming

| Thing | Python | TypeScript |
| --- | --- | --- |
| Files | `snake_case.py` | React components: `PascalCase.tsx`. Hooks: `useName.ts`. Everything else: `camelCase.ts`. |
| Folders | `snake_case` | `kebab-case` |
| Functions and variables | `snake_case` | `camelCase` |
| Classes, types, interfaces, components | `PascalCase` | `PascalCase` |
| Constants | `UPPER_SNAKE_CASE` | `UPPER_SNAKE_CASE` |
| Helper used only in its own file | `_leading_underscore` | Not exported |
| Test files | See `03-testing.md` §2 | See `03-testing.md` §2 |

Rules:

- A name says what a thing is or does: `load_catalog`, not `process` or `handle_data`.
- A boolean starts with `is`, `has`, `can`, or `should`: `is_listening` in Python, `isListening` in TypeScript.
- A number with a unit has the unit in its name: `timeout_seconds`, `max_bytes`.
- No abbreviations, except these: `id`, `url`, `api`, `llm`, `stt`, `tts`, `mcp`, `ui`, `db`, `os`.
- Use the words of the glossary in `docs/SCOPE.md`. Say "tool server", "catalog", and "backend". Do not invent other words for them.
- Never name a file or folder `utils`, `helpers`, `common`, `misc`, `manager`, or `data`. Name it after its job.

---

## 3. Size and layout

- A function does one job. If you cannot say what it does in one short sentence, it does too much. Split it.
- A file does one job and is named after that job.
- Keep code small and clean. Prefer a few short functions with clear names to one long function. Never split code only to make it shorter: every helper needs a name that says what it does.
- If a function takes many parameters, group the related ones into one typed object.
- No circular imports. Dependencies point one way. The agent loop depends on interfaces, not on concrete classes (`00-master.md` §4, rule 3).
- Pass dependencies in, through the constructor or a parameter. Do not read them from global state. Tests then give the code a fake (`03-testing.md` §4).
- OS-specific code lives only in the OS adapter (`00-master.md` §4, rule 4).

### Cross-platform habits

- Build paths with `pathlib`. Never join paths as strings. Never hard-code `/` or `\`.
- Open every text file with `encoding="utf-8"`. The Windows default is different.
- Start a child process with an **argument list**, never a command string. The only place a command string from the LLM runs is the shell tool, and only after approval (`11-safety.md`).
- Write SQL as plain SQL with placeholders. Never put a value into a SQL string by string formatting.

---

## 4. Types

- **Python:** a type hint on every parameter and every return value. pyright must pass. Do not use `Any` unless there is no other way, and then add a comment that says why.
- **TypeScript:** no `any`. Strict TypeScript settings are on.
- **Avoid ignore comments** (`# type: ignore`, `# noqa`, `// @ts-ignore`, `// @ts-expect-error`, `// eslint-disable`) — fix the code first, or ask the owner (`AGENTS.md` §5). Only add one when genuinely needed (such as incomplete third-party stubs or standard React/TypeScript edge cases), with an inline comment explaining why, and report it under **"Questions or assumptions"** in the milestone report.
- Data that comes from outside has a declared type and is **checked when it arrives**. This covers WebSocket messages, files, the settings file, the catalog, LLM output, and tool results. Never trust its shape.

---

## 5. Docstrings and comments

- **Python:** every module, public class, and public function has a docstring. The first line is one sentence that says what it does and ends with a full stop. Add parameter and return notes only when they are not obvious.
- **TypeScript:** every exported function, type, and component has a short `/** ... */` comment.
- A comment explains **why**, not what.
- Write comments in English.
- No commented-out code.
- No `TODO` or `FIXME` in code. If a step is not finished, say so in the milestone report (`AGENTS.md` §1).

---

## 6. The config module

There is one config module in `backend/` and one in `ui/`. Their paths are in `06-backend-agent.md` and `07-ui.md`.

### Where each kind of value lives

| Place | What it holds | Who changes it |
| --- | --- | --- |
| Config module | Values developers tune, the same for every user: timeouts, the idle unload time, pause length, chunk sizes, limits | The code, through a milestone |
| Settings file | The user's choices: providers, models, speak button, memory mode (`docs/SCOPE.md` §7) | The user, in Settings |
| Catalog | The supported providers and models (`08-ai-sources-catalog.md`) | The owner |
| OS keychain | API keys, and nothing else | The user, in Settings |

### Rules

- **No magic numbers and no magic strings.** A number or string whose meaning is not obvious on the spot goes into the config module with a clear name, for example `IDLE_UNLOAD_SECONDS`. `0`, `1`, `-1`, and the empty string are fine.
- Config values are constants in code. They are not environment variables.
- **Pass config values in.** Hand each value to the class or function that uses it. Do not read the config module deep inside a function. Tests then pass short values (`03-testing.md` §6).
- Values only the owner can supply are **never typed from memory**: default addresses, provider names, model names, voices, and versions. They come from the catalog or a project document (`AGENTS.md` §2).

---

## 7. Message type constants

This rule comes from `00-master.md` §4, rule 7.

- Every UI ↔ backend message type is a **named constant**, defined **once on each side**. Each side keeps its constants in one file that holds constants and nothing else.
- No raw string for a message type anywhere else, in code or in tests. The one exception is the constants test in `03-testing.md` §7.
- The same rule holds for any string that identifies something in more than one place: setting keys, keychain item names, and error codes.
- The naming pattern and string format of message types are in `05-protocol.md`. The file paths are in `06-backend-agent.md` and `07-ui.md`.

---

## 8. Friendly errors

Every message the user sees must say two things: **what happened**, in plain words, and **what to do next**.

| Good | Bad |
| --- | --- |
| "Jinn could not reach Ollama. Start Ollama and try again." | `ConnectionError: [Errno 111] Connection refused` |
| "The API key was not accepted. Check the key in Settings." | `401 Unauthorized` |

Rules:

- Never show a stack trace, an exception name, a code path, raw text from a provider, or a key.
- Error codes are named constants (§7). One errors module on each side maps each code to its friendly text.
- Code raises specific, named error types. Never raise a bare `Exception`.
- Catch only what you can handle. No bare `except:`. No `except Exception: pass`. When you catch an error, either handle it, or log it (§9) and show the friendly message.
- The fields of an error message on the WebSocket are in `05-protocol.md`.

---

## 9. Logging

- **Backend:** use Python's standard `logging` module. Each module has `logger = logging.getLogger(__name__)`. Never use `print`.
- **UI:** no `console.log` in committed code. Use `console.warn` and `console.error` only for real problems.

| Level | Use it for |
| --- | --- |
| DEBUG | Details that help a developer. Off by default. |
| INFO | Normal events: the app started, a chat was saved, a tool was called (by name). |
| WARNING | A problem Jinn recovered from. |
| ERROR | A failure the user will notice. |

### Never log

- API keys.
- Request headers or request bodies of calls to AI providers. They hold the key and the chat.
- The text of chat messages, files, web pages, the clipboard, or voice transcripts.

Log ids, counts, sizes, tool names, and durations instead.

### The action log is separate

The action log is a readable record, for the user, of what Jinn did on their computer (`docs/SCOPE.md` §8, `11-safety.md`). It is not the technical log. Do not write action details to the technical log, and do not use the technical log as the action log.

Whether Jinn writes a log file, and where, is decided in `12-storage.md`. Until then, logs go to the console only.

---

## 10. Checklist before a milestone report

Check every line. Then run all checks (`01-repo-setup.md` §5).

- [ ] No magic numbers or magic strings.
- [ ] No raw message type strings.
- [ ] Every function has type hints (Python) or types (TypeScript), and a short docstring or comment.
- [ ] Every function and every file does one job. Nothing is split only to make it shorter.
- [ ] No `print`, no `console.log`.
- [ ] No ignore comments, no `TODO`, no commented-out code.
- [ ] Every message the user can see says what happened and what to do next.
- [ ] No key, chat text, or file text in any log call.
- [ ] No OS-specific code outside the OS adapter.
- [ ] No file or folder named `utils`, `helpers`, `common`, `misc`, `manager`, or `data`.

---

## 11. Decided later

These are not decided yet. When the milestone that needs one arrives and the answer is missing, **stop and ask the owner.**

| Decision | Decided in |
| --- | --- |
| The naming pattern and string format of message types | `05-protocol.md` |
| The file paths of the config module, the constants file, and the errors module, on each side | `06-backend-agent.md`, `07-ui.md` |
| Whether Jinn writes a log file, where, and how it rotates | `12-storage.md` |

---

## 12. Changing this document

- Only the owner changes a rule here.
- If you find a mistake or a gap, report it under "Questions or assumptions" in the milestone report. Do not fix it yourself.
