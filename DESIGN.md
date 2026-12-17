# puqaw design notes

These design notes explain why puqaw keeps its sign watch report sorted, small and free of runtime dependencies.

Goals: sign watch for Git repositories, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Commit dates and author dates differ after a rebase, so the parser treats that case explicitly.
