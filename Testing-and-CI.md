# Testing and CI

Run compilation checks and unit tests locally:

```bash
python3 -m compileall -q agent tools memory examples tests
PYTHONPATH=. python3 -m pytest tests/test_agent_core.py -v
```

GitHub Actions runs `compileall` and `pytest` automatically on pushes and pull requests via `.github/workflows/ci.yml`.
