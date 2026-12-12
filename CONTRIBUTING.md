# Contributing

Thanks for your interest. Most repositories in this organization are private
client or product work; public repositories accept issues and pull requests.

## How we work

- `main` is always deployable. Work happens on short-lived branches:
  `feat/…`, `fix/…`, `chore/…`, `docs/…`; agents use `claude/…`.
- Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/)
  (`feat: …`, `fix: …`, `docs: …`).
- Every change goes through a pull request. Pull requests are squash-merged and
  the branch is deleted afterwards.
- A human always merges. AI agents may open pull requests but never merge them.
  The only exception: Dependabot patch updates with green checks may auto-merge.
- Code, commits, pull requests and repository docs are written in English.

## Pull requests

Fill in the pull request template, including whether an AI agent contributed.
Keep pull requests small and focused.
