# Contributing to Focus

Thanks for your interest in improving Focus!

## Branch Naming

Use short, descriptive branch names:

- `feat/<topic>` — new features
- `fix/<topic>` — bug fixes
- `chore/<topic>` — maintenance, CI, docs, dependencies

`main` is the default branch and should stay in a releasable state.

## Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/) where practical:

```text
feat: add focus timer state machine
fix: handle empty schedule gracefully
chore(ci): cache Python dependencies
docs: describe local development setup
```

## Pull Requests

1. Keep changes focused and describe the motivation in the PR template.
2. Make sure CI passes before requesting review.
3. Link related issues with `Fixes #123` or `Refs #123`.
4. Never commit API keys, tokens, private endpoints, or personal data.

## Local Testing

Tests are wired into CI. Run the equivalent commands locally before pushing:

- Python: `pytest -q`
- Node.js: `npm test`
- Rust: `cargo test`
- Go: `go test ./...`
- Swift: `swift test`

Once the project stack is finalized, update this section and the CI workflow
in `.github/workflows/ci.yml` with exact setup commands.

## Reporting Bugs

Use the repository issue templates. For security vulnerabilities, follow
[SECURITY.md](SECURITY.md) instead of opening a public issue.
