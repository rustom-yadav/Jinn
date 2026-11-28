# ADR-0019: gitleaks/gitleaks-action for secret scanning in CI

**Status:** Accepted  
**Date:** 2026-11-25

## Context

Every push to the repository must be scanned for leaked API keys or other secrets (`docs/architecture/02-ci-cd.md` §1). Jinn is a public open-source project hosted under a personal GitHub account, and CI must not require paid tiers or custom repository secrets.

## Decision

We will use **`gitleaks/gitleaks-action`** in the CI `secrets` job to scan the repository's Git history on every push.

## Reasons

- **Fast local scanning.** Gitleaks runs regex and entropy checks locally inside the runner without making external API calls.
- **MIT-licensed.** Fully open source and free to use on personal public GitHub repositories with zero paid setup.
- **No manual repository secrets required.** Uses GitHub's built-in automatic `GITHUB_TOKEN`; no `GITLEAKS_LICENSE` secret is needed on personal repositories.
- **Full-history coverage.** Paired with `actions/checkout` (`fetch-depth: 0`), it catches secrets anywhere in the commit history, not just the latest commit.

## Trade-offs

Gitleaks does not verify whether a detected key is active, so test placeholders that look like real keys could trigger false positives. This is avoided by prefixing all test keys with `FAKE-` (`docs/architecture/03-testing.md` §4.2). If the repository is ever moved to a GitHub Organization, a `GITLEAKS_LICENSE` secret (or a switch to another scanner via a new ADR) will be required.
