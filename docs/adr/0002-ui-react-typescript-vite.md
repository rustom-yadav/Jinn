# ADR-0002: React + TypeScript + Vite for the UI

**Status:** Accepted  
**Date:** 2026-11-16

## Context

The UI runs inside Electron and needs a component framework, a type system, and a build tool.

## Decision

We will use **React with TypeScript**, built with **Vite**.

## Reasons

- React is the most widely used UI framework — large ecosystem, easy to hire for, well-documented.
- TypeScript catches interface mismatches between the UI and the backend at compile time, not at runtime.
- Vite is fast to start and build, and integrates cleanly with Electron.

## Trade-offs

We do not use Next.js or any server-side rendering framework — Jinn is a desktop app, not a web app. SSR adds complexity with no benefit here.
