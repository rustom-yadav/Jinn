# ADR-0021: Tailwind CSS and React built-in state for the UI

**Status:** Accepted  
**Date:** 2026-12-03

## Context

The Electron + React UI needs a styling approach and a state management strategy as screens (chat, first-run setup, Settings, approval dialogs) are built in M1 and M2.

## Decision

We will use **Tailwind CSS** for styling and **React built-in state** (`useState`, `useReducer`, and targeted Context) for state management, avoiding global state libraries unless deep prop drilling makes one necessary later (in which case Redux Toolkit would be evaluated via ADR).

## Reasons

- Tailwind CSS enables fast, consistent, component-local UI styling without maintaining large separate CSS files.
- Keeping state local to components and passing props keeps data flow explicit and simple in a lightweight desktop app.
- Avoids introducing Redux or another global store upfront when only a few shared concerns (e.g., WebSocket connection state) exist.

## Trade-offs

Adds Tailwind CSS build tooling to `ui/`. If cross-screen state grows complex in later milestones, adopting Redux Toolkit will require a follow-up ADR.
