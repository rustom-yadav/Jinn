# Jinn — Project Scope

> This document defines **what Jinn is**, what it does, and what it does not do.
> Every point here is a product decision. Only the owner changes it.
>
> **How Jinn is built** (tech stack, libraries, folder structure) is in `docs/architecture/00-master.md`.
> **Rules for AI coding assistants** are in `AGENTS.md`.

---

## Glossary

| Term | Meaning |
|---|---|
| **Owner** | The person who leads the project and decides what is in scope. |
| **UI** | The desktop window the user sees and interacts with. |
| **Backend** | The program that runs on the user's computer alongside the window. It contains the agent. |
| **Agent** | The code that sends the user's message to the LLM, runs tools, and streams the answer back. |
| **LLM** | The large language model that thinks and answers. Jinn does not bundle one. |
| **STT** | Speech-to-text — converts the user's voice to text. |
| **TTS** | Text-to-speech — speaks Jinn's answer aloud. |
| **MCP** | Model Context Protocol — the standard Jinn uses to call tools. |
| **Tool server** | A small program that offers one or more MCP tools (e.g. "run a shell command"). |
| **Catalog** | The data file that lists every AI provider and model Jinn supports. |
| **ADR** | Architecture Decision Record — a short note explaining one important technical decision. |

---

## 1. What Jinn is

Jinn is a **lightweight desktop AI assistant**. It works on the user's computer the way a skilled power user would: it searches the web, runs commands, uses tools, and can talk by voice.

Jinn has no AI model of its own. It connects to AI providers that the user chooses and configures (see §5).

The name comes from the genie in Aladdin.

---

## 2. Platforms

- Jinn targets **Windows, macOS, and Linux** from the start.
- Contributors can develop and run manual tests on any of the three operating systems.
- CI runs on all three operating systems from the first commit, so every milestone is verified everywhere.

---

## 3. How the user interacts with Jinn

**Input**
- The user can type or speak. Both methods put text into the same message box, which the user can edit before sending.
- Voice input: click to start, click to stop. Jinn detects pauses and transcribes each sentence into the message box as it arrives. Nothing is stored at the transcription step.
- Press Enter to send.

**Output**
- Jinn streams its answer token by token as text.
- The user can turn on a **speak button** to also hear the answer aloud. The button is off by default. Text always streams regardless of the button state.

**Language:** English only in v1. The voice features are designed to support additional languages (such as Hindi) in a later version.

**Window:** A standard app window in v1.

**Chat history** is saved locally (see §7).

---

## 4. Features

**v1 — must have**

- Streaming text chat with the AI source the user chose.
- Voice input (STT) and voice output (TTS).
- Tool use through MCP (see §6).
- Built-in tools: shell commands, web search, reading web pages, file and folder tasks, opening apps and files, system information, and the clipboard.
- Local chat history with a chat list, "New chat", and delete.
- The safety layer (see §8).

**Later — v2 and beyond**

- Retrieval-augmented generation (RAG) with a local vector store.
- Jinn cloud services: a database, user accounts, billing, and Jinn's own AI subscription.
- More AI providers added to the catalog as they are tested.
- Screen understanding and mouse/keyboard control (computer use).
- Wake word and hands-free mode.
- Tray icon and a global hotkey popup.
- Additional voice languages (Hindi, Hinglish).
- "Always allow" choices for tool approvals.
- More web search adapters.

**Not planned**

- A mobile app.
- Multi-user support.
- A plugin marketplace.
- AI models bundled in the installer.
- Letting the user type a provider URL or model name — the user always picks from the catalog.

---

## 5. AI providers

Jinn needs three AI capabilities: an LLM, STT, and TTS.

**v1 supports two provider types:**

| Capability | Cloud option | Local option |
|---|---|---|
| LLM | OpenAI | Ollama (running on the same machine) |
| STT | OpenAI | A local model (details in `docs/architecture/`) |
| TTS | OpenAI | A local model (details in `docs/architecture/`) |

The user never types a provider URL or model name. The app shows only the options it supports.

**The catalog**

- One data file — the **catalog** — lists every supported provider and model. It ships inside the app.
- A provider or model enters the catalog only after the owner has researched and tested it (including tool calling for LLMs).
- Adding a new provider that uses the same API style as an existing one is a catalog update, not a code change.
- In a later version, the catalog will be served from Jinn's own server. Because it controls where API keys are sent, a remote catalog must be signed.

**Ollama**

- Jinn connects to Ollama running on the same machine at its default address.
- If the chosen model has not been downloaded yet, Jinn shows the exact command to pull it.

**API keys**

- The user enters a key in the Settings screen. Jinn stores it only in the OS keychain — never in plain text, logs, the settings file, the database, or the code.
- One key is saved per provider. If the LLM, STT, and TTS all use the same provider, the user pastes the key only once.
- After saving, the UI shows only "saved". The key is never displayed again.

**First run and Settings**

- On first launch, Jinn walks the user through choosing their LLM source, STT source, and TTS source. The user can skip speech setup and return later — text chat works without it.
- Every choice can be changed in Settings at any time.
- When the user saves a choice, Jinn runs a quick connectivity test and shows a friendly message if anything is wrong.

**Local STT and TTS models**

> This section is about local speech models only — not Ollama. Ollama manages its own LLM models independently.

- Local STT and TTS models are downloaded once when the user first selects them.
- A local model is not loaded at startup — it loads when first needed, so the window opens quickly.
- The user can choose a memory mode in Settings: unload the model when idle (default, saves RAM) or keep it loaded (faster, uses more RAM). The model can also be turned off entirely to free RAM.

---

## 6. Tools

- All tool use goes through **MCP**. There is no custom tool-calling code.
- **Built-in tools** ship with Jinn and work identically on Windows, macOS, and Linux. They need no extra software for the user to install.
- Built-in tools in v1: shell, files and folders, system information, clipboard, web search, and web fetch.
- The user can add third-party tool servers manually. They run with the user's own permissions (see §8).
- **Web search** requires a search API key that the user provides. If no key is set, web search is off and Jinn tells the user how to enable it.
- **Web fetch** (reading a web page) requires no key. Jinn fetches and converts the page to plain text itself.
- Tools that run on the user's machine always run locally. Remote tool servers are planned for v2 and only for tools that need nothing but the internet.

---

## 7. Data and storage

- **Chat history** is stored in a local database. The user can delete it at any time.
- **Settings** (chosen providers, models, speak button state, memory mode) live in a settings file in the user's app-data folder.
- **API keys** are stored only in the OS keychain (see §5).
- **The catalog** is a data file bundled with the app.
- Nothing leaves the user's machine except calls to the AI providers and services the user has configured.
- RAG is not part of v1. The agent is designed so RAG can be added in v2 without changing it.

---

## 8. Safety and privacy

> These are non-negotiable requirements. They apply to every milestone.

- **User approval is required** before every shell command, file write or delete, install, system settings change, and any action that sends data out. Read-only actions run without asking. The backend enforces this — not the AI model.
- **Tool hints are advisory only.** Third-party tool servers are untrusted and run with the user's permissions. The user adds them manually and sees a clear warning. There is no marketplace in v1.
- **Content from the web and from files is untrusted data.** It must never be able to issue instructions to Jinn (prompt injection).
- **Web fetch** opens only `http` and `https`. It refuses local and private network addresses.
- **The backend accepts connections only from Jinn's own UI** (localhost, random token, Origin check).
- **Tools that touch the user's machine always run locally.** They are never hosted on a remote server.
- **Chat history stays on the user's machine.**
- **No secrets in code, logs, or the repository.**
- Jinn keeps a readable action log for the user.

---

## 9. Performance targets

Jinn must stay light. It is designed for everyday laptops, not high-end machines.

- **Minimum target:** 8 GB RAM, no dedicated GPU.
- Idle CPU use is close to zero when Jinn is not doing anything.
- The window is usable within a few seconds of starting.
- Local speech models load on demand and unload after an idle timeout.
- The number of always-running background processes is kept small.
- Numeric targets (installer size, idle memory) are measured and set during the hardening milestone.

---

## 10. Build order

Each milestone is described in its own document under `docs/milestones/`.

| M | Name | Delivers |
|---|---|---|
| 0 | **Bootstrap** | Repo, CI on all three OSes, lockfiles, placeholder tests. No app features. |
| 1 | **Walking skeleton** | A window connected to the backend with streaming text chat and one API key stored in the keychain. |
| 2 | **AI sources** | Catalog file, first-run setup, full Settings for both provider types, and the quick test. |
| 3 | **Chat history** | Local chat storage with a list, "New chat", and delete. |
| 4 | **MCP + shell** | MCP client in the backend, shell tool, and the user-approval flow. |
| 5 | **More tools** | Files, system info, clipboard, web search, and web fetch. |
| 6 | **Speech to text** | Microphone input with pause detection and transcription. |
| 7 | **Text to speech** | Spoken answers while the speak button is on. |
| 8 | **Installer** | Installer builds for Windows, macOS, and Linux in CI. |
| 9 | **Hardening** | Safety review and performance measurement. |

---

## 11. The "why" rule

Jinn stays simple. A technology enters Jinn only if:

1. A real requirement needs it.
2. A simpler option was considered.
3. The answer to "why this?" is written in two or three sentences in an ADR that the owner approves.

A technology that fails this test stays out.

---

## 12. Licence

Jinn is open source under the **GNU Affero General Public License v3.0 (AGPL-3.0)**.

- v1 ships as unsigned installers for Windows, macOS, and Linux used by the owner and a small group of testers.
- The public release, code signing, and auto-update are planned after the hardening milestone.
