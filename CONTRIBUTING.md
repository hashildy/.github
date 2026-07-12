# Contributing

Thanks for your interest! These defaults apply across my repositories.

## Workflow

1. **Open an issue first** for anything non-trivial, so the approach can be agreed on.
2. **Work on a feature branch** — never commit directly to `main`.
3. **Open a pull request** using the PR template. Keep PRs focused and small.
4. **CI must pass** (lint, type checks, tests) before merge.

## Local checks

**Python**

```bash
uv run ruff check .
uv run ruff format --check .
uv run mypy .
uv run pytest
```

**Go**

```bash
go build ./...
go vet ./...
golangci-lint run
go test -race ./...
```

## Commit messages

Conventional-commit style is appreciated but not required — e.g.
`fix: handle empty input`, `feat: add export command`.

## Branch protection (maintainer note)

Recommended settings for `main` on each repo:

- Require a pull request before merging
- Require status checks to pass (the `CI` workflow)
- Require branches to be up to date before merging
