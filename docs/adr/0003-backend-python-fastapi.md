# ADR-0003: Python + FastAPI for the backend

**Status:** Accepted  
**Date:** 2026-11-16

## Context

The backend runs the agent loop, calls AI providers, manages storage, and handles speech. It needs to be a local process started by Electron.

## Decision

We will use **Python with FastAPI**.

## Reasons

- Python has the best ecosystem for AI, speech, and audio libraries — the three main areas Jinn depends on.
- FastAPI provides async support, WebSocket handling, and clear request/response typing out of the box.
- Python is cross-platform and runs on Windows, macOS, and Linux without changes.

## Trade-offs

Python adds a runtime to the installer. This is accepted — the AI and speech libraries we need are Python-first, so another language would require wrappers or FFI bridges that add more complexity than the runtime cost.
