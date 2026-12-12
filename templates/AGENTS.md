# AGENTS.md

Rules for every AI agent (Claude Code, Copilot, others) and every human working
in this repository. Keep it short and current; update it in the same pull
request that changes a convention.

## Project

- What this is: <!-- one sentence -->
- Stack: <!-- languages, frameworks, runtime -->
- Entry points: <!-- main modules / apps -->

## Commands

```bash
# install
# build
# test
# lint / format
```

Run tests and lint before opening a pull request.

## Conventions (alwicon standard)

- English for code, comments, commits, pull requests and docs.
- Conventional Commits. Small, focused pull requests.
- Branches: `feat/…`, `fix/…`, `chore/…`, `docs/…`; agents use `claude/…`.
- Never push to `main`. Never merge your own pull request: a human merges.
- Never commit secrets, tokens, `.env` files or customer data.
- Do not add new dependencies without stating why in the pull request.
- If requirements are unclear, ask in the issue instead of guessing.

## Project-specific rules

<!-- Anything an agent must know: architecture boundaries, generated code, no-go areas. -->
