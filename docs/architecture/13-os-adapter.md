# OS Adapter — Jinn

> This document defines the **single isolation boundary for all OS-specific behavior** across Windows, macOS, and Linux.
>
> - **Related:** `docs/architecture/00-master.md` §4 Rule 4, `docs/architecture/03-testing.md` §4.2

---

## 1. Rule and boundary

All OS-dependent behavior in `backend/` (and built-in tool servers) goes through the `OSAdapter` interface. No other module may branch on `sys.platform` / `os.name` or call `keyring`, platform app-data conventions, or OS launch commands directly.

---

## 2. `OSAdapter` interface (M1)

M1 requires two capabilities from `OSAdapter`:

### 2.1 Keychain secret storage

- Backed in production by **`keyring`** using a fixed service name constant (e.g., `"jinn"`).
- Operations:
  - `save_api_key(provider_id: str, api_key: str) -> None`
  - `get_api_key(provider_id: str) -> str | None`
  - `delete_api_key(provider_id: str) -> None`
- Raise a specific named `KeychainError` when the OS keychain is locked or unavailable. Never include secret values in error messages or logs.

### 2.2 App-data directory resolution

- Operation:
  - `get_app_data_path() -> Path`
- Resolves a platform-standard directory using `pathlib.Path` (and ensures the directory exists):
  - **Windows:** `%APPDATA%\Jinn` (fallback `Path.home() / "AppData" / "Roaming" / "Jinn"`)
  - **macOS:** `~/Library/Application Support/Jinn`
  - **Linux:** `$XDG_DATA_HOME/jinn` (fallback `~/.local/share/jinn`)

---

## 3. Child process lifecycle & orphan prevention

When the backend spawns child processes (MCP servers in M4+, local speech workers in M7–M8):

- Child processes must never inherit the backend's `stdout` pipe (`05-protocol.md` §1).
- `OSAdapter` provides cross-platform child process tracking/termination so a hard-kill of the backend does not leave orphaned children consuming RAM:
  - **Windows:** Assign spawned child processes to a **Windows Job Object** configured with `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE` so closing/killing the backend automatically terminates all descendants.
  - **macOS / Linux:** Track spawned child process groups and terminate them cleanly on shutdown.

---

## 4. Future `OSAdapter` extensions (M5)

When M5 introduces local system tools, `OSAdapter` expands cleanly with:
- Opening files or applications safely (`open_target`) using argument-list process launches (`04-conventions.md` §3).
- Clipboard read/write behind explicit interface methods so tests can inject fakes (`03-testing.md` §4).

---

## 5. Test doubles

Automated tests **never** touch the real OS keychain or the user's real app-data folder (`03-testing.md` §1). Tests inject a fake `OSAdapter` backed by:
- An in-memory dictionary for secrets (with scripted failure support and call recording).
- pytest's `tmp_path` for `get_app_data_path()`.
