# Memory Store

`MemoryStore` in `memory/store.py` persists conversation messages to a JSON file and enforces `max_messages`.

- `save(messages)` — Keeps only the most recent `max_messages` entries and writes JSON to disk.
- `load()` — Reads stored messages safely when the file exists, or returns an empty list otherwise.
