# Adding New Examples

Create new runnable scripts under `examples/` to showcase specific workflows.

- Load `.env` safely without overriding already-set shell environment variables.
- Guard live API calls behind an `OPENAI_API_KEY` check.
- Add corresponding unit tests in `tests/test_agent_core.py` when introducing reusable helpers.
