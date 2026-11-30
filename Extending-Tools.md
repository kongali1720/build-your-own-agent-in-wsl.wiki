# Extending Tools

To add a new tool handler:

1. Implement a deterministic, safe handler function taking `dict[str, Any]` and returning `str`.
2. Add the tool schema definition to `tools_schema`.
3. Register the handler name in `tool_handlers` passed to `run_agent_loop`.
4. Add unit tests in `tests/test_agent_core.py`.
