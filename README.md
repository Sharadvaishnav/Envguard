# envguard

[![CI](https://github.com/dharashvaish75-cell/envguard/actions/workflows/ci.yml/badge.svg)](https://github.com/dharashvaish75-cell/envguard/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)](pyproject.toml)
[![Zero Dependencies](https://img.shields.io/badge/dependencies-zero-brightgreen.svg)](#installation)

**`envguard`** is a fast, zero-dependency Python CLI and library for linting `.env` files, validating environment variables against typed JSON schemas, catching drift against `.env.example`, and scanning for accidental secret leaks in CI/CD pipelines.

## Why envguard?

Misconfigured `.env` files cause silent production bugs—missing keys, invalid port numbers, unclosed quotes, or real API keys accidentally committed to `.env.example`. `envguard` catches these issues locally and in CI with **zero third-party runtime dependencies**.

## Features

- **Syntax & Style Linting:** Detects missing `=`, invalid variable names, unclosed quotes, duplicate keys, and non-`UPPER_SNAKE_CASE` keys.
- **Template Diffing (`diff`):** Flags missing required keys, empty values, and undocumented keys compared against `.env.example`.
- **Typed Schema Validation (`check --schema`):** Validates `string`, `int`, `float`, `bool`, `port`, `url`, and `email` types, plus `required`, `choices`, `min_length`, and regex `pattern` constraints.
- **Secret Leak Scanner (`scan`):** Flags high-confidence credential patterns (AWS keys, GitHub tokens, OpenAI keys, Stripe live keys, private key headers) and unreplaced placeholder values.
- **Schema Generator (`init`):** Scaffolds a starter `envguard.json` schema automatically from your `.env.example`.
- **CI-Ready Output:** Supports `--strict` mode and machine-readable `--json` output with clean exit codes (`0` pass, `1` validation failure, `2` file error).

## Installation

```bash
git clone https://github.com/dharashvaish75-cell/envguard.git
cd envguard
pip install -e .
```

Or run directly without installing:

```bash
PYTHONPATH=src python -m envguard.cli --help
```

## Quick Start

```bash
# 1. Generate a starter schema from your .env.example
envguard init examples/.env.example -o envguard.json

# 2. Lint and validate .env against both template and schema
envguard check .env --example examples/.env.example --schema envguard.json

# 3. Compare .env against .env.example
envguard diff .env examples/.env.example --strict

# 4. Scan template files for accidentally committed secrets
envguard scan examples/.env.example
```

## Python API

```python
from envguard import parse_env_file, validate_schema, scan_secrets

entries, parse_issues = parse_env_file(".env")
secret_issues = scan_secrets(entries)
```

## Running Tests

```bash
PYTHONPATH=src python -m unittest discover -s tests -v
```

## Contributing

Contributions are welcome! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## Security

Please report security issues responsibly as described in [SECURITY.md](SECURITY.md).

## License

MIT License — see [LICENSE](LICENSE).
