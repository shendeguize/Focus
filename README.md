<div align="center">

# Focus

**Project repository — freshly initialized.**

[![CI](https://github.com/shendeguize/Focus/actions/workflows/ci.yml/badge.svg)](https://github.com/shendeguize/Focus/actions/workflows/ci.yml)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache%202.0-475569.svg)](LICENSE)

</div>

## Overview

Focus is currently a clean project baseline. Product code, architecture notes, and
usage documentation will land here as the project takes shape.

## Getting Started

```bash
git clone git@github.com:shendeguize/Focus.git
cd Focus
```

## Continuous Integration

[CI](.github/workflows/ci.yml) runs on every push to `main`, `feat/**`, `fix/**`,
and `chore/**`, on pull requests, and on manual dispatch.

The workflow validates repository hygiene, then auto-detects and tests the stacks
present in the repo:

| Stack | Detected by | Checks |
| --- | --- | --- |
| Python | `pyproject.toml` / `requirements*.txt` / `setup.py` | dependency install, `pytest` |
| Node.js | `package.json` | `npm test` / `npm run lint` (when present) |
| Rust | `Cargo.toml` | `cargo test` |
| Go | `go.mod` | `go test ./...` |
| Swift | `Package.swift` | `swift build` + `swift test` |

No secrets or external services are required for the default checks.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

## Security

Please report vulnerabilities privately as described in [SECURITY.md](SECURITY.md).

## License

Licensed under the [Apache License 2.0](LICENSE).
