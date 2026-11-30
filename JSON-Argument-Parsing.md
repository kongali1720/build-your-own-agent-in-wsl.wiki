# JSON Argument Parsing

Tool calls returned by chat completion models arrive as JSON strings in `function.arguments`.

- Parse arguments with `json.loads` inside `agent/loop.py`.
- Ensure the decoded payload is a dictionary (`dict`) before passing it to a tool handler.
- Return a descriptive `Error: invalid JSON arguments...` tool observation when parsing fails so the model can recover.
