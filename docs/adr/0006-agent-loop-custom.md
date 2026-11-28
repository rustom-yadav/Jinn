# ADR-0006: Custom thin agent loop — no agent framework

**Status:** Accepted  
**Date:** 2026-11-23

## Context

The backend needs an agent loop that sends messages to the LLM, calls tools when asked, and streams the answer back. Several agent frameworks exist (LangChain, LangGraph, etc.).

## Decision

We will write a **custom thin agent loop**. No agent framework will be used.

## Reasons

- Jinn's loop is simple: send message → stream tokens → if tool call, run safety check → call tool → repeat. This does not need a framework.
- Agent frameworks add significant dependencies, abstraction layers, and version-churn risk.
- A custom loop gives full control over the safety layer — the safety check cannot be bypassed by a framework's internal routing.

## Trade-offs

We write and maintain the loop ourselves. For a loop this simple, this is less work than keeping a framework dependency up to date.
