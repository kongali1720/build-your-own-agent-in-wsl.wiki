# Error Handling Guide

The agent handles failures gracefully at each boundary:

- Empty or disallowed commands return structured string messages instead of crashing the loop.
- Malformed tool JSON arguments produce a tool error message so the model can retry.
- Reaching `max_steps` returns a clear step-limit notice.
