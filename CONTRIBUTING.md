# Contributing

Contributions are welcome, especially portability fixes, validation
improvements, and documentation corrections tied to official Claude Code
documentation.

## Development

1. Fork and clone the repository.
2. Keep changes credential-free and machine-independent.
3. Run the checks from the README's Validation section; at minimum
   `python3 scripts/validate.py`, which prints
   `claude-agent-config validation: PASS` on success.
4. Explain the delegation, ownership, or permission impact of policy changes
   in the pull request.

Do not commit credentials, conversations, session histories, local settings
(`settings.local.json`), prompts containing private task data, or
user-specific paths. Validation must not require Claude Code or API keys.

Changes should preserve these invariants:

- the main session owns the outer goal, integration, and the completion verdict;
- one active edit-capable stream per worktree;
- every agent definition keeps the seven goal-contract headings in order and
  grants no external-action authority;
- the per-role model and effort map in the README, `settings.example.json`,
  `agents/`, and `scripts/validate.py` changes together in the same pull
  request;
- the main session inherits the user's model and effort selection;
- the shipped hook stays read-only and starts no service.

By contributing, you agree that your contribution is licensed under the MIT
License in this repository.
