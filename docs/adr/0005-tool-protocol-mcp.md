# ADR-0005: MCP for the tool protocol

**Status:** Accepted  
**Date:** 2026-11-18

## Context

Jinn needs a standard way for the agent to call tools (shell, files, web search, etc.) and for users to add their own tool servers later.

## Decision

We will use **MCP (Model Context Protocol) with the official Python SDK**. The backend is the MCP client. Built-in tool servers communicate over stdio.

## Reasons

- MCP is an open standard — third-party tool servers can be added by the user without changes to Jinn's code.
- The official Python SDK handles the protocol details, so we do not write our own tool-calling layer.
- stdio transport is simple, reliable, and works identically on all three operating systems.

## Trade-offs

The reliability of the MCP Python SDK's stdio transport on Windows must be verified in CI before M4. If it fails, an ADR will record the alternative. Remote tool servers (v2) would use Streamable HTTP instead of stdio.
