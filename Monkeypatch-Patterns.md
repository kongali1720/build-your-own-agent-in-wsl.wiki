# Monkeypatch Patterns

Deterministic tests in `tests/test_agent_core.py` rely on `pytest.MonkeyPatch`:

- Patch `tools.guard.subprocess.run` to simulate `subprocess.TimeoutExpired`.
- Patch `agent.cli.create_openai_client` to inject `_FakeClient` instances.
- Use `monkeypatch.setenv` to test environment variable handling cleanly.
