# OpenAI Client Setup

Configure the OpenAI-compatible client for `agent/cli.py` and `examples/05_memory.py`.

- Set `OPENAI_API_KEY` in `.env` or your WSL shell.
- Override `OPENAI_BASE_URL` when routing to a compatible gateway or local endpoint.
- Choose `OPENAI_MODEL` (default `gpt-4o-mini`) to balance latency and tool-calling accuracy.
