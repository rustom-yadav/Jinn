# ADR-0015: pyright as the Python type checker

**Status:** Accepted  
**Date:** 2026-11-24

## Context

The project needs a Python type checker to catch type errors at development time and in CI. The backend uses FastAPI, Pydantic, and async code — all heavily typed. The type checker must work well with Ruff (the linter/formatter) and catch mistakes made by AI coding agents.

## Decision

We will use **pyright** as the Python type checker.

## Reasons

- Faster than mypy — runs in milliseconds, keeps CI fast.
- Excellent support for FastAPI, Pydantic, and async types out of the box — no plugins needed.
- Stricter by default — catches more errors that AI coding agents commonly make.
- Installs via uv (`uv add --dev pyright`) — no extra toolchain required.

## Trade-offs

pyright is Node.js-based internally, but the pip/uv package bundles everything — no separate Node.js install needed. Some older Python libraries have incomplete type stubs; for those, we use inline `# type: ignore` only when genuinely needed, with a comment explaining why.
