# Agent Loop

`run_agent_loop` in `agent/loop.py` executes iterative tool-calling turns up to `max_steps` (clamped to at least `1`).

## Execution Flow

1. Initialize `messages` with `system` and `user` prompts.
2. Call `client.chat.completions.create(...)` with `model`, `messages`, and `tools_schema`.
3. Append the assistant message and return `msg.content` immediately when no `tool_calls` are present.
4. Parse each tool call's JSON arguments, invoke the matching handler, and append a `tool` observation message.
5. Return a step-limit message if `max_steps` is reached without a final answer.
