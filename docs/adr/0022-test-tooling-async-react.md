# ADR-0022: pytest-asyncio and React Testing Library for async and UI component tests

**Status:** Accepted  
**Date:** 2026-12-03

## Context

Backend tests need to run async tests for the WebSocket server, `LLMProvider` streaming, and MCP client, and UI tests need to verify rendered React components (chat, Settings, approval dialogs) in Vitest.

## Decision

We will use **`pytest-asyncio`** for async Python tests and **`@testing-library/react` with `jsdom`** for React component tests in Vitest.

## Reasons

- `pytest-asyncio` is the standard pytest plugin for testing `async def` functions and async fixtures.
- `@testing-library/react` + `jsdom` tests components through user-facing DOM behavior without coupling to internal implementation details or launching Electron.

## Trade-offs

Adds `pytest-asyncio` to `backend/` dev dependencies and `@testing-library/react` + `jsdom` to `ui/` dev dependencies. Both are dev-only and add zero runtime overhead.
