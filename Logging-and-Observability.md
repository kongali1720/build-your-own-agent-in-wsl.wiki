# Logging and Observability

Inspecting conversation turns and tool outputs helps diagnose unexpected model behavior.

- Review `messages` passed into `client.chat.completions.create` during testing.
- Keep `max_steps` conservative during debugging.
- Check `state/memory.json` (or custom store paths) to verify persisted turns.
