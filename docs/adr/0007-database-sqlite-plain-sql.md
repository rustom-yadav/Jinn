# ADR-0007: SQLite with plain SQL — no ORM

**Status:** Accepted  
**Date:** 2026-11-18

## Context

Jinn needs local storage for chat history. The data is simple: conversations and messages, owned entirely by the backend.

## Decision

We will use **SQLite through Python's built-in `sqlite3` module with plain SQL**. No ORM.

## Reasons

- SQLite requires no separate database process — it is a file on disk, which fits the "lightweight, local" design goal perfectly.
- Python's `sqlite3` module is built in — zero extra dependency.
- The schema is simple enough that plain SQL is clearer and shorter than ORM code.

## Trade-offs

Schema changes must be handled with hand-written migration scripts (versioned). An ORM would handle this automatically, but the added complexity is not worth it for a schema this small. Migration rules are in `docs/architecture/12-storage.md`.
