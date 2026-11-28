# ADR-0004: WebSocket for UI-to-backend communication

**Status:** Accepted  
**Date:** 2026-11-17

## Context

The UI and the backend run as separate processes on the same machine. They need to exchange messages in both directions, including streaming tokens and real-time voice events.

## Decision

We will use a **WebSocket on localhost**, secured with a random token and an Origin check.

## Reasons

- WebSocket is bidirectional — the backend can push tokens and events to the UI without polling.
- Streaming (token-by-token answers, voice transcripts) is natural over a WebSocket.
- Localhost-only with a token and Origin check ensures no other process on the machine can connect.

## Trade-offs

A single persistent WebSocket connection means the UI must handle reconnection if the backend restarts. This is acceptable for a desktop app. Message types are defined as named constants to keep the protocol explicit — see `docs/architecture/05-protocol.md`.
