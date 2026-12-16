# Contributing to rest-api-php

Thank you for helping. This repository follows one fixed branch flow; please read it before opening a PR.

## Branch flow (enforced by the `branch-flow-guard` check)
```
<type>/<issue>-<slug>  →  test  →  preview  →  main
dependabot/* | renovate/*  →  preview
```
- Every change starts with an **issue**. Branch name: `<type>/<issue-number>-<short-slug>`, where `<type>` is one of
  `feat fix chore docs test refactor perf ci build style security`.
- Open the PR against **`test`**, with `Closes #<issue>` in the description. It is squash-merged when all checks are green.
- `test → preview` and `preview → main` are release PRs made by the maintainer with merge commits.
- Never push directly to `test`, `preview` or `main`, and never force-push them.

## Commits
[Conventional Commits](https://www.conventionalcommits.org/): `feat(scope): …`, `fix: …`, `docs: …`.

## Before you open a PR
- Run the build, linters and tests locally (in Docker where the repo provides a compose file).
- Add or update tests for behaviour you change, and update the docs and `CHANGELOG.md` (Unreleased section).
- Keep PRs small and focused on one issue.

## Reporting bugs and security issues
Bugs: open an issue with the bug form. Security vulnerabilities: **do not** open a public issue; see [SECURITY.md](SECURITY.md).

By contributing you agree that your contributions are licensed under the repository's license and that you follow the
[Code of Conduct](CODE_OF_CONDUCT.md).
