# Persistent Memory Example

`examples/05_memory.py` provides `run_with_memory(...)` to load prior turns from `MemoryStore`, inject recent history into the system context, run `run_agent_loop(...)`, and persist the new user and assistant turns.
