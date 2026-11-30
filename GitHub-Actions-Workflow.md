# GitHub Actions Workflow

Continuous integration in `.github/workflows/ci.yml` validates changes on `push` and `pull_request`.

- Checks Python syntax and bytecode compilation across `agent`, `tools`, `memory`, `examples`, and `tests`.
- Runs `pytest` so regressions in guardrails, memory, loop logic, or CLI flags are caught early.
