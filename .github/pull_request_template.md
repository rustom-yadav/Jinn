## Summary

<!-- Short summary of the changes in this pull request -->

## Milestone or issue

<!-- Milestone number/name (e.g. M0 — Bootstrap) or issue link -->

## Checks run

<!-- List the checks from docs/architecture/01-repo-setup.md §5 and their results -->

- UI (`pnpm run format:check`, `pnpm run lint`, `pnpm run typecheck`, `pnpm run test`):
- Backend (`uv run ruff format --check .`, `uv run ruff check .`, `uv run pyright`, `uv run pytest`):

## Checklist

- [ ] Small, focused commits (`type(scope): summary`) with updated lockfiles if dependencies changed
- [ ] One job per function and per file; no generic names (`utils`, `helpers`, `common`, `misc`, `manager`, `data`)
- [ ] Dependencies passed in (no hidden global state); core logic depends on interfaces, not concrete classes
- [ ] OS-specific code lives only in the OS adapter
- [ ] Type hints/types and docstrings added; no magic numbers, raw message strings, `print`, `console.log`, `TODO`s, or disabled lint rules
- [ ] User-facing errors explain what happened and what to do next
- [ ] Tests use fakes only (no real AI calls, real keys, or real keychain/audio)
- [ ] No secrets, API keys, `.env` files, model files, or build output committed
- [ ] All checks pass
