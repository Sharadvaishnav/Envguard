# Changelog

## [1.0.0] - 2026-12-25

### Added
- `.env` parser and syntax linter (`parse_env_text`, `parse_env_file`).
- Template comparison (`diff`) against `.env.example`.
- Typed JSON schema validation (`string`, `int`, `float`, `bool`, `port`, `url`, `email`, `choices`, `min_length`, `pattern`).
- Secret leak and placeholder scanner (`scan`).
- Starter schema generator (`init`) and full CLI with `--strict` and `--json` flags.
- Automated unit test suite and GitHub Actions CI matrix (Python 3.9–3.12).
