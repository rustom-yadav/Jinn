# ADR-0016: keyring for OS keychain access

**Status:** Accepted  
**Date:** 2026-11-24

## Context

Jinn stores API keys only in the OS keychain — never in plain text, config files, or the database. The keychain access must work on Windows, macOS, and Linux with a single interface, fitting the OS adapter pattern.

## Decision

We will use the **keyring** Python library for all keychain operations.

## Reasons

- Cross-platform with one API: `set_password()`, `get_password()`, `delete_password()`.
- Uses the native OS keychain on each platform — Windows Credential Locker, macOS Keychain, Linux Secret Service / KWallet.
- Well-maintained, battle-tested in thousands of production projects.
- Fits the OS adapter pattern naturally — keyring handles OS detection internally, so the OS adapter needs only a thin wrapper.

## Trade-offs

On some Linux distributions without a graphical keyring daemon, keyring falls back to a plaintext file. The app must detect this fallback and warn the user to install a keyring backend. This is documented in the setup guide.
