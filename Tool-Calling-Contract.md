# Tool Calling Contract

`TOOLS_SCHEMA` in `agent/cli.py` defines `run_wsl_command` expecting a JSON object with a `command` string field.

If the model returns malformed JSON arguments, `run_agent_loop` sends a tool error observation back to the conversation instead of crashing.
