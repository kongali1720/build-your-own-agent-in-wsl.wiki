# History Trimming Policy

`MemoryStore` in `memory/store.py` bounds stored history with `max_messages`.

- Trimming keeps the most recent `max_messages` entries so disk state stays compact.
- `examples/05_memory.py` injects recent prior turns into the system prompt before invoking `run_agent_loop`.
