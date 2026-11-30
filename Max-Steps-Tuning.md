# Max Steps Tuning

`--max-steps` controls how many tool-calling iterations the agent may perform per run.

- Values less than `1` are clamped to `1`.
- Lower step counts (`2` to `3`) prevent runaway loops on simple inspection prompts.
- Higher step counts suit multi-step diagnostic workflows.
