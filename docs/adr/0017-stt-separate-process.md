# ADR-0017: Local STT runs in a separate process

**Status:** Accepted  
**Date:** 2026-11-24

## Context

Local STT uses faster-whisper with the `small.en` model (ADR-0009), which loads ~500 MB into RAM. The backend also serves chat, tools, and TTS. The question is whether the STT model runs inside the backend process or in a separate child process.

## Decision

Local STT will run in a **separate child process**, started and managed by the backend.

## Reasons

- **Memory isolation.** When voice is off or the model is unloaded, killing the process fully frees ~500 MB of RAM. In-process unloading is less reliable.
- **Crash isolation.** If faster-whisper crashes on unexpected audio, only the STT process dies — the backend and chat remain stable. The user sees "STT restarting", not a full app crash.
- **"Save memory" mode becomes natural.** Unload = kill the process. Reload = start a new one. Clean and predictable for the 8 GB RAM minimum target.
- **Consistent with Jinn's architecture.** Tool servers already run as separate child processes over stdio. STT follows the same pattern.

## Trade-offs

A separate process adds IPC overhead and process management complexity. The overhead is acceptable because STT works in sentence-sized batches — each batch is hundreds of milliseconds of audio, so a few milliseconds of IPC latency is negligible. The backend manages the STT process lifecycle (start, health check, restart, kill) using the same patterns as tool server management.
