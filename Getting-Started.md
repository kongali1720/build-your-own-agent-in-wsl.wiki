# Getting Started

Set up the workspace, virtual environment, and environment variables in WSL:

```bash
cd ~/build-your-own-agent-in-wsl
source .venv/bin/activate
export OPENAI_API_KEY="your-api-key"
export OPENAI_BASE_URL="[https://api.openai.com/v1](https://api.openai.com/v1)"
export OPENAI_MODEL="gpt-4o-mini"
```

Verify the CLI entry point and test suite:

```bash
wsl-agent --help
PYTHONPATH=. python3 -m pytest tests/test_agent_core.py -v
```
