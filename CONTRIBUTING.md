# Contributing to envguard

Thank you for contributing to `envguard`!

## Development Setup

```bash
git clone https://github.com/dharashvaish75-cell/envguard.git
cd envguard
PYTHONPATH=src python -m unittest discover -s tests -v
```

## Guidelines

1. **Zero Runtime Dependencies:** Keep the core package dependent only on the Python 3.9+ standard library.
2. **Test Everything:** Add unit tests in `tests/test_envguard.py` for every new rule, parser fix, or CLI option.
3. **Clear Pull Requests:** Reference related issues and include example `.env` inputs and expected outputs.
