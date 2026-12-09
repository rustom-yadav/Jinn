# Backend and Agent Loop — Jinn

> This document defines the **backend architecture, provider-agnostic `LLMProvider` contract, `OpenAICompatProvider`, cancellable agent loop, conversation ownership, and concurrency rules**.
>
> - **Related:** `docs/architecture/00-master.md` §1 & §4, `docs/architecture/04-conventions.md`, `docs/architecture/05-protocol.md`, `docs/architecture/12-storage.md`, `docs/architecture/13-os-adapter.md`

---

## 1. Module responsibilities and type strategy

The backend lives as an installable Python package under `backend/` (e.g., `backend/jinn/`). Internal module names follow `04-conventions.md` (one job per file; no generic names like `utils`, `helpers`, `common`, `misc`, `manager`, or `data`).

### Dataclasses vs Pydantic

- **Internal domain types:** Use immutable `@dataclass(frozen=True, slots=True)` models (`Message`, `ToolSpec`, `ToolCall`, `StreamEvent`, `AgentEvent`, `ApprovalRequest`) for lightweight, zero-overhead streaming inside the agent loop and provider interface.
- **External boundary schemas:** Use **Pydantic `BaseModel`** only at trust boundaries (`05-protocol.md` WebSocket frames, `settings.json`, and M2 `catalog.json`) for strict input validation and shared contract verification.

### Required shared modules (`04-conventions.md` §6–§8)

- **`config`:** Developer-tuned constants only (`AUTH_TIMEOUT_SECONDS`, `MAX_AGENT_ITERATIONS`, granular `httpx.Timeout` values, `LLM_MAX_RETRIES = 0`, `DEFAULT_SYSTEM_PROMPT`, log rotation limits, allowed local origins, and initial M1 default provider/model/URL constants). Pass values in rather than reading globals deep inside functions.
- **`constants`:** Named constants for WebSocket message types (`05-protocol.md` §4), error codes (`05-protocol.md` §5), provider turn finish reasons (`stop`, `tool_calls`, `length`), agent run outcomes (`completed`, `truncated`, `cancelled`), and shared setting/keychain identifiers.
- **`errors`:** Specific domain exception classes (`KeychainError`, `StorageError`, `ProviderError`, `ProtocolError`) and mapping from each error code to the canonical friendly user message (`05-protocol.md` §5).

Core domain boundaries:
- Thin FastAPI & WebSocket transport layer (`05-protocol.md`): disables `/docs`, `/redoc`, `/openapi.json`, and `access_log` with Uvicorn `log_config` on `sys.stderr`; pre-binds `127.0.0.1:0` and writes `stdout` readiness JSON only after startup completes; validates `Origin` and first-frame `auth` (`secrets.compare_digest` on UTF-8 bytes); watches `stdin` on a dedicated daemon thread (`call_soon_threadsafe` on EOF) to shut down cleanly and terminate all spawned child processes (backed by `13-os-adapter.md` §3 Windows Job Object `KILL_ON_JOB_CLOSE` / POSIX cleanup against hard kills); translates `AgentEvent`s ↔ WebSocket JSON frames.
- `LLMProvider` interface + `OpenAICompatProvider`
- Thin, cancellable `AgentLoop` (protocol-agnostic — emits domain events only)
- `ConversationStore` (`InMemoryConversationStore` in M1; SQLite `ChatStore` in M3 per `12-storage.md`), `SettingsStore` (`12-storage.md`), and `OSAdapter` (`13-os-adapter.md`)

---

## 2. `LLMProvider` interface and normalized types

The agent loop depends solely on `LLMProvider` and domain dataclasses — it never imports provider SDKs or constructs OpenAI-shaped dicts (`00-master.md` §1 & §4 Rule 3):

### Input dataclasses

- **`Message`:** `role` (`"system" | "user" | "assistant" | "tool"`), `content: str`, optional `tool_calls: tuple[ToolCall, ...]`, and optional `tool_call_id: str`.
- **`ToolSpec`:** `name: str`, `description: str`, and `parameters_schema: dict[str, Any]` (JSON Schema).
- **`ToolCall`:** `id: str`, `name: str`, and `arguments: dict[str, Any]` (plus optional `raw_arguments_error: str | None = None` when upstream tool JSON fails parsing so the loop can feed a tool error result back to the model instead of killing the run).

### Streaming method and events

- **Method:** `stream(messages: Sequence[Message], tools: Sequence[ToolSpec] | None = None) -> AsyncIterator[StreamEvent]`
- **`StreamEvent` union (normalized dataclasses):**
  1. **`TextDeltaEvent(text: str)`** — Incremental text chunk of the assistant response.
  2. **`ToolCallEvent(tool_call: ToolCall)`** — One **complete, assembled** tool call (`id`, `name`, parsed `arguments` or `raw_arguments_error`). Providers must never leak partial tool-call streaming fragments to the loop.
  3. **`DoneEvent(finish_reason: ProviderFinishReason)`** where `ProviderFinishReason = Literal["stop", "tool_calls", "length"]` — Signals the end of a single provider response turn (`"length"` indicates model output hit the token cap). Provider finish reasons are strictly distinct from agent run outcomes (§4).
- **Cancellation contract:** Cancelling the consuming `asyncio.Task` or closing the async iterator (`aclose()`) must immediately close the underlying HTTP stream (`httpx` / SDK stream context) so no upstream tokens or sockets linger.
- **Extensibility:** Any future non-OpenAI-compatible provider implements this same interface and plugs in without modifying the agent loop or UI.

---

## 3. `OpenAICompatProvider`

- Uses the official `openai` Python SDK (`AsyncOpenAI`) configured with `base_url`, `api_key`, `model`, `max_retries=LLM_MAX_RETRIES` (`0` — disabling silent SDK retries so `RATE_LIMITED` and latency remain explicit), and `httpx.Timeout(None, connect=..., read=..., write=..., pool=...)`.
  - **Why granular `httpx.Timeout` with no total timeout:** `read` timeout covers waiting for the first byte after sending a prompt as well as idle gaps between streamed chunks. Cold-starting a local Ollama model on an 8 GB CPU-only laptop can take tens of seconds before the first token arrives, and long streaming responses must not be killed mid-stream while tokens continue arriving. Setting `read` longer than cold-start load time, keeping `connect` short, and leaving total timeout unset (`None`) prevents premature cutoffs.
- **Settings-driven `base_url` and optional key:** `base_url` and optional `api_key` always come from configuration/settings and `OSAdapter` (never hardcoded to `localhost` inside the adapter — `http://localhost:11434/v1` is only the catalog/config default for local Ollama, and a dummy key is used only when a provider requires no key and none is stored).
- **Ollama `/v1` context-window note:** Ollama's OpenAI-compatible `/v1/chat/completions` endpoint relies on Ollama's server/model context default (typically 4096 tokens unless configured via `OLLAMA_CONTEXT_LENGTH` or a `Modelfile`), and standard OpenAI payloads do not guarantee per-request `num_ctx`. Long chats or large tool outputs can silently truncate from the front upstream (evicting the system prompt first) — the agent loop enforces explicit history trimming (§4) to protect critical context.
- **Tool-call normalization (fragment assembly and local-model quirks):**
  - OpenAI streams tool calls as indexed fragments (`index`, `id`, `function.name`, partial JSON `function.arguments`). `OpenAICompatProvider` buffers fragments by index and emits a single complete `ToolCallEvent` per call once the turn finishes.
  - **Empty arguments (`""`):** Treat empty or whitespace-only arguments (common on no-arg tools) as `{}`.
  - **Missing or duplicate `id`s:** Generate unique fallback `id`s whenever an endpoint omits or duplicates tool call IDs within a turn.
  - **Malformed tool JSON:** Do **not** abort the run with `ProviderError`; record `raw_arguments_error` on `ToolCall` so the agent loop returns a tool error `Message` allowing the model to self-correct.
  - **Misreported `finish_reason`:** Some OpenAI-compatible servers emit `"stop"` even when returning tool calls; if one or more tool calls were assembled in the turn, normalize `DoneEvent` to `DoneEvent("tool_calls")`.
- **Exception/code-based error mapping (never substring-matching error messages):**

| SDK exception / condition | Mapped `ErrorCode` (`05-protocol.md` §5) |
|---|---|
| `AuthenticationError` (401) | `AUTH_FAILED` |
| `PermissionDeniedError` (403) | `ACCESS_DENIED` |
| `NotFoundError` (404) | `MODEL_NOT_FOUND` |
| `BadRequestError` (400) with `error.code == "context_length_exceeded"` | `CONTEXT_TOO_LONG` |
| Other `BadRequestError` (400) | `INVALID_REQUEST` |
| `RateLimitError` (429) with `error.code == "insufficient_quota"` | `QUOTA_EXCEEDED` |
| Other `RateLimitError` (429) | `RATE_LIMITED` |
| `APITimeoutError` | `PROVIDER_TIMEOUT` |
| `APIConnectionError` | `PROVIDER_UNREACHABLE` |
| `InternalServerError` (5xx) / other `APIStatusError` / broken stream | `PROVIDER_ERROR` |

- **Safe logging:** Log only structured metadata (`error_code`, `status_code`, `request_id`, exception class) — **never** log `str(exc)`, API keys, authorization headers, or raw request/response payloads (OpenAI 401 exception messages contain masked key prefixes/suffixes).

---

## 4. Cancellable agent loop, conversation ownership, and concurrency

The agent loop is protocol-agnostic, bounded, and structured from M1 for M3/M4 growth without interface rewrites:

### Conversation state and system prompt

- **`ConversationStore` seam:** Conversation history for a `chat_id` lives in a `ConversationStore` interface (backed by `InMemoryConversationStore` in M1 and swapped for SQLite `ChatStore` in M3 per `12-storage.md`), never an ad-hoc list inside the transport layer.
- **System prompt:** Built from `DEFAULT_SYSTEM_PROMPT` in `config` (extended in M4 with tool-use and untrusted-data boundaries) and placed as the leading `system` `Message` when assembling LLM context.
- **History-trimming invariants:** Before calling `LLMProvider.stream(...)`, the context trimmer trims oldest middle turns to stay within the configured context budget and **must never drop** the `system` message or the latest `user` message (nor split an assistant `tool_calls` message from its matching `tool` responses).

### Loop lifecycle and tool/approval invariants

1. Each run executes inside a dedicated, cancellable `asyncio.Task` tracked by `request_id`.
2. Loads prior completed turns for `chat_id` from `ConversationStore`, prepends the system prompt, appends the new `user` message, and trims context.
3. Loops up to `MAX_AGENT_ITERATIONS` (from `config`):
   - Calls `LLMProvider.stream(trimmed_messages, tools)`, emitting domain event `AgentTextDelta(request_id, text)` for each `TextDeltaEvent` and collecting `ToolCallEvent`s and assistant text.
   - Reads `DoneEvent.finish_reason` (`ProviderFinishReason`):
     - If `"tool_calls"` and a `ToolExecutor` / safety gate is attached (M4+): appends the assistant `Message`, then **for every `ToolCall` in `assistant.tool_calls`**, always appends a matching `Message(role="tool", tool_call_id=call.id, content=...)` — whether approved and executed, malformed JSON (`raw_arguments_error`), failed, timed out, or denied (`"Tool call denied by user."` / `"Approval timed out."`). Never leave an unmatched `tool_call_id` in conversation history.
     - If `"stop"`, appends the completed assistant `Message` (`"completed"`) to `ConversationStore` and finishes with `AgentCompleted(request_id, outcome="completed")`.
     - If `"length"`, appends the truncated assistant `Message` (`"truncated"`) to `ConversationStore` and finishes with `AgentCompleted(request_id, outcome="truncated")`.
4. **Strict approval rules (M4+):**
   - `ApprovalRequest` carries `approval_id: str`, `tool_name: str`, and the **exact parsed `ToolCall.arguments`** (never a model-authored summary or description).
   - **Explicit approve only:** Only an explicit user approval resolves `request_approval(...)` as `True`. Timeout, cancellation, or WebSocket disconnect all resolve as deny (`False`).
5. **Iteration cap reached:** If the loop exhausts `MAX_AGENT_ITERATIONS` without a final `"stop"` or `"length"` completion, it emits `AgentFailed(request_id, error_code=MAX_ITERATIONS_REACHED)` (never `AgentCompleted`).
6. **Cancellation & mid-stream failure partial-text policy:**
   - **On cancellation (`chat.cancel` / disconnect):** Closes the provider stream, emits `AgentCompleted(request_id, outcome="cancelled")` (when the socket is still open), and records any partial assistant text in `ConversationStore` only with `"cancelled"` display status — excluding incomplete `"cancelled"` turns (and any incomplete tool-call turn) from completed LLM history sent on subsequent turns.
   - **On mid-stream error:** Emits `AgentFailed(request_id, error_code)` (never `AgentCompleted`) and records any partial text only with `"failed"` display status — excluding failed partial turns from completed LLM history.

### Thin transport mapping & bidirectional `RunChannel`

- `AgentLoop` accepts a typed `RunChannel` interface (`emit(event: AgentEvent) -> Awaitable[None]` and `request_approval(request: ApprovalRequest) -> Awaitable[bool]` for M4+) and emits **domain events** (`AgentTextDelta`, `AgentCompleted(request_id, outcome: RunOutcome)` where `RunOutcome = Literal["completed", "truncated", "cancelled"]`, and `AgentFailed`) only — never WebSocket frame strings.
- The WebSocket transport layer maps `AgentEvent`s to `05-protocol.md` wire messages (`chat.delta`, `chat.done`, `error`).

### Concurrency rules

- **One active run at a time:** Reject concurrent `chat.send` requests while a run is active with `error` (`code: "BUSY"`).
- **One active UI WebSocket:** A newly authenticated connection supersedes and closes any stale previous WebSocket, cancelling any leftover active run cleanly (`05-protocol.md` §6).
- **Clean cancellation:** `chat.cancel` or WebSocket disconnect cancels the active run task, closing the `OpenAICompatProvider` stream immediately.

### Must-not rules

- **Must not** import `openai` or any provider SDK inside `AgentLoop` or the WebSocket transport layer.
- **Must not** store mutable session/provider state in module-level globals (pass `LLMProvider`, `ConversationStore`, `OSAdapter`, `SettingsStore`, and `RunChannel` explicitly).
- **Must not** expose raw protocol strings inside `AgentLoop` (domain events map in the transport layer).
- **Must not** log `str(exc)`, API keys, or WebSocket session tokens, or match upstream error strings by substring.
- **Must not** leave an assistant `tool_calls` message without 1:1 matching `tool` `Message`s, treat timeout/disconnect as approval, or treat failed/cancelled partial text as completed LLM context.

---

## 5. Testing (`03-testing.md`)

- Tests inject `FakeOSAdapter`, `tmp_path`, `InMemoryConversationStore`, `FakeProvider` / `FakeRunChannel`, and a FastAPI fake LLM server bound to `127.0.0.1` on an ephemeral port.
- Async tests use `pytest-asyncio`.
- Required M1 test scenarios:
  - **Shared `LLMProvider` contract suite:** Parameterized contract tests running identically against both `FakeProvider` and `OpenAICompatProvider` (via fake LLM server) verifying text streaming, tool-call fragment assembly, empty `""` arguments → `{}`, missing/duplicate ID normalization, `"stop"` with tool calls → `DoneEvent("tool_calls")`, malformed tool JSON → `raw_arguments_error` (not run crash), `ProviderFinishReason`, and stream cancellation.
  - **Granular timeouts (`httpx.Timeout`):** Fake server delays first byte longer than a short overall/read fixture threshold while within `LLM_READ_TIMEOUT_SECONDS` (plus multi-chunk stream whose total runtime exceeds `LLM_READ_TIMEOUT_SECONDS` with short inter-chunk gaps), proving no total timeout cuts off slow cold starts or active streams, while exceeding `read` timeout maps `APITimeoutError` → `PROVIDER_TIMEOUT`.
  - **Cancellation & iteration cap:** `chat.cancel` and WebSocket disconnect cancel the active run task, verify the fake server observes closed upstream connection, and emit `outcome="cancelled"`; exhausting `MAX_AGENT_ITERATIONS` emits `AgentFailed(MAX_ITERATIONS_REACHED)`.
  - **Trimmer & partial-turn invariants:** Trimmer never drops `system` or latest `user` message; `"cancelled"` and `"failed"` partial assistant turns are retained for display only and excluded from subsequent completed LLM history.
  - **Mid-stream disconnect / broken stream:** Partial deltas followed by disconnect/error emit `AgentFailed` / `error` (never `chat.done`).
  - **Complete error-code coverage:** Scripted fake server + `FakeOSAdapter` tests covering every error code (`INVALID_MESSAGE`, `BUSY`, `KEY_MISSING`, `AUTH_FAILED`, `ACCESS_DENIED`, `MODEL_NOT_FOUND`, `CONTEXT_TOO_LONG`, `INVALID_REQUEST`, `QUOTA_EXCEEDED`, `RATE_LIMITED`, `PROVIDER_UNREACHABLE`, `PROVIDER_TIMEOUT`, `PROVIDER_ERROR`, `MAX_ITERATIONS_REACHED`, `KEYCHAIN_ERROR`) and asserting zero key/token/`str(exc)` leaks in logs.
