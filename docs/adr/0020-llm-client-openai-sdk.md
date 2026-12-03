# ADR-0020: Official OpenAI Python SDK for OpenAI-compatible LLM calls

**Status:** Accepted  
**Date:** 2026-12-03

## Context

`OpenAICompatProvider` needs to call OpenAI-compatible chat-completions endpoints (such as OpenAI cloud and local Ollama) with streaming responses and tool calls. We must choose between the official `openai` Python SDK and implementing raw HTTP/SSE parsing over `httpx`.

## Decision

We will use the official **`openai` Python SDK** (`AsyncOpenAI` configured with `base_url`, `api_key`, and `model`) inside `OpenAICompatProvider`, sitting behind the `LLMProvider` interface.

## Reasons

- Handles streaming SSE chunks, tool-call delta assembly, timeouts, and retries reliably out of the box.
- Supports both OpenAI (`https://api.openai.com/v1`) and local Ollama (`http://localhost:11434/v1`) through `base_url` parameterization without duplicating client code.
- Keeps the dependency isolated behind `LLMProvider` so non-OpenAI-compatible providers can plug in separately later.

## Trade-offs

Adds the `openai` package as a backend dependency instead of a raw `httpx` client. This is accepted to avoid maintaining fragile custom SSE and tool-call stream parsing logic.
