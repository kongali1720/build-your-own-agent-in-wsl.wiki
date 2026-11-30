# Fake Client Testing

`tests/test_agent_core.py` uses scripted fake response objects and `monkeypatch` to test without live API calls.

- Script multi-step tool calls followed by a final assistant message.
- Inspect `client.chat.completions.calls` to verify exact messages sent at each turn.
- Patch `create_openai_client` and `run_safe_wsl_command` for isolated CLI tests.
