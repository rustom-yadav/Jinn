# ADR-0012: Vitest for TypeScript tests, pytest for Python tests

**Status:** Accepted  
**Date:** 2026-11-23

## Context

Both the UI and the backend need a test framework that runs in CI on Windows, macOS, and Linux.

## Decision

We will use **Vitest** for TypeScript tests and **pytest** for Python tests.

## Reasons

**Vitest:**
- Designed for Vite projects — shares the same config, starts faster than Jest.
- API is compatible with Jest, so the ecosystem of matchers and utilities applies.

**pytest:**
- The standard Python test framework — large ecosystem, clear output, easy to extend with fixtures.
- Works with uv out of the box.

## Trade-offs

Tests must never call real AI services or use real API keys. Fakes (a fake LLM server and a fake keychain) are defined in `docs/architecture/03-testing.md` and must be used in all tests that touch those boundaries.
