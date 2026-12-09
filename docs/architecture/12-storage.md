# Storage and Settings — Jinn

> This document defines **local persistent storage**: user settings, technical log files, and SQLite chat history.
>
> - **Related:** `docs/SCOPE.md` §7–§8, `docs/architecture/04-conventions.md` §6 & §9, `docs/architecture/13-os-adapter.md`

---

## 1. Storage layout inside app-data

All user-scoped persistent files live inside the directory returned by `OSAdapter.get_app_data_path()` (`13-os-adapter.md`):

| Item | Path (relative to app-data dir) | Introduced | Purpose |
|---|---|---|---|
| Settings file | `settings.json` | M1 | User preferences (providers, models, optional base URL overrides, UI/speech flags) |
| Log files | `logs/jinn.log` | M1 | Rotating technical log (no secrets or user content) |
| Chat database | `jinn.db` | M3 | Local SQLite chat history |

API keys are **never** written to any file here — they live exclusively in the OS keychain (`13-os-adapter.md`).

---

## 2. Settings file (`settings.json`)

- **Format:** UTF-8 JSON (`encoding="utf-8"`), written atomically (write to temporary sibling file, then replace) to prevent partial writes on crash.
- **Validation:** Parsed through a typed Pydantic model on load. Missing file initializes defaults in memory; invalid JSON or schema mismatch raises a specific named `StorageError` with a friendly message.
- **M1 initial fields:**
  - `schema_version` (`int`, starts at `1`)
  - `active_provider` (`str`, e.g., `"openai"`)
  - `active_model` (`str | None`)
  - `base_url_override` (`str | None`, validated to `https://` or local `http://localhost` / `127.0.0.1`)
- **M3+ `ChatStore` & assistant turn statuses:** `InMemoryConversationStore` (`06-backend-agent.md` §4) provides the initial M1 conversation store seam, which SQLite `ChatStore` replaces in M3 behind the same interface. Stored assistant turns track explicit completion status (`"completed" | "truncated" | "cancelled" | "failed"`) so partial text from cancelled or failed runs stays visible to the user while being excluded from completed LLM context.
- **M2+ extensions:** Additional fields (STT/TTS source choices, memory mode, speak button default) extend the schema cleanly while preserving backward compatibility via `schema_version`.

---

## 3. Technical log files

Per `04-conventions.md` §9:

- Logs always write to `sys.stderr` (never `stdout`, which is reserved for the startup readiness line per `05-protocol.md` §1) and, when file logging is initialized in `<app_data_dir>/logs/jinn.log`, use `logging.handlers.RotatingFileHandler` with max file size and backup count constants from the backend config module.
- Never log API keys, auth headers, WebSocket session tokens, raw provider bodies, chat messages, file contents, or transcripts.

---

## 4. SQLite chat history (planned for M3)

- Implemented behind the `ChatStore` interface using Python's built-in `sqlite3` with plain parameterized SQL (`04-conventions.md` §3).
- Uses `PRAGMA user_version` (or an explicit migrations check) to track schema version cleanly.
- Deleting a chat deletes all of its associated messages cleanly (`03-testing.md` §5).
- Exact table definitions and query contracts are finalized when M3 starts.
