# Frequently Asked Questions

- **Why is `max_steps` clamped to at least `1`?** So the agent always gets at least one iteration when invoked.
- **Where is conversation history saved?** In the JSON path passed to `MemoryStore` (for example `state/memory.json`).
- **Can I test without calling a live LLM API?** Yes—use a fake client returning scripted response objects as shown in `tests/test_agent_core.py`.
