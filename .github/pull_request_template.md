## Summary

<!-- What does this PR do, and why? Keep it to 1-3 sentences. -->

## Related

<!-- Milestone (e.g. M0 — Bootstrap) or issue link (e.g. Closes #12). -->

## Checks

<!-- Run the checks from docs/architecture/01-repo-setup.md §5 before opening the PR. -->

- [ ] **UI** checks pass, or UI was not changed: `pnpm run format:check`, `pnpm run lint`, `pnpm run typecheck`, `pnpm run test`
- [ ] **Backend** checks pass, or backend was not changed: `uv run ruff format --check .`, `uv run ruff check .`, `uv run pyright`, `uv run pytest`

## Checklist

**Commits**

- [ ] Commits are small and focused, written as `type(scope): summary`
- [ ] Lockfiles are updated if dependencies changed

**Code**

- [ ] One job per function and per file; no generic names (`utils`, `helpers`, `common`, `misc`, `manager`, `data`)
- [ ] Dependencies are passed in (no hidden global state); core logic depends on interfaces, not concrete classes
- [ ] OS-specific code lives only in the OS adapter
- [ ] Types and docstrings are added
- [ ] No magic numbers, raw message strings, `print`, `console.log`, `TODO`s, or disabled lint rules

**Errors and tests**

- [ ] User-facing errors explain what happened and what to do next
- [ ] Tests use fakes only (no real AI calls, real keys, or real keychain/audio)

**Security**

- [ ] No secrets, API keys, `.env` files, model files, or build output are committed
