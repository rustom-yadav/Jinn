# ADR-0011: ESLint + Prettier for TypeScript, Ruff for Python

**Status:** Accepted  
**Date:** 2026-11-23

## Context

Consistent code style and static analysis must be enforced automatically in CI so that all contributors (human and AI) produce uniform code.

## Decision

We will use **ESLint + Prettier** for TypeScript and **Ruff** for Python.

## Reasons

**ESLint + Prettier:**
- Prettier handles formatting (no arguments about style).
- ESLint handles code-quality rules. It is configured to disable any rules that conflict with Prettier.
- This is the standard pairing for TypeScript projects.

**Ruff:**
- Replaces flake8, isort, and black in one tool — faster, fewer dependencies.
- Written in Rust — runs in milliseconds even on large codebases.
- Configuration lives in `pyproject.toml` alongside other Python project metadata.

## Trade-offs

ESLint configuration can be complex. The initial config is kept minimal — only rules that catch real bugs, nothing opinionated beyond what Prettier already handles.
