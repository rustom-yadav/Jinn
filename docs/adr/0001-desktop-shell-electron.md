# ADR-0001: Electron as the desktop shell

**Status:** Accepted  
**Date:** 2026-11-16

## Context

Jinn needs a cross-platform desktop window that works on Windows, macOS, and Linux without requiring the user to install a runtime separately.

## Decision

We will use **Electron** as the desktop shell.

## Reasons

- Ships its own runtime — no separate install needed for the user.
- Mature ecosystem with strong cross-platform support.
- Allows the UI to be built with standard web technologies (React + TypeScript).
- Electron is restricted to the UI only — it has no direct OS access. The backend handles all OS-level work.

## Trade-offs

Electron adds to the installer size and idle RAM compared to a native app. These costs are accepted and will be measured in M9 (hardening). Numeric limits are set after the first measurement — see `docs/architecture/14-performance.md`.
