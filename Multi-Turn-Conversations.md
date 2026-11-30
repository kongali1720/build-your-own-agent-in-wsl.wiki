# Multi-Turn Conversations

Multi-turn continuity combines `MemoryStore` with `run_with_memory` in `examples/05_memory.py`.

1. Load existing turns from the JSON store.
2. Format recent prior turns into the system context.
3. Execute `run_agent_loop` for the new user prompt.
4. Append the new `user` and `assistant` turns and save back to disk.
