# Security policy

## Supported versions

Security fixes target the latest release. This project is pre-1.0; review each
upgrade before installing it.

## Reporting a vulnerability

Please use [GitHub private vulnerability reporting](https://github.com/coredo-eu/claude-agent-config/security/advisories/new).
Do not open a public issue containing credentials, private transcripts,
personal data, machine-specific paths, or exploit details.

If that channel is unavailable, keep the report private and contact the
maintainer through the identity shown on the GitHub repository.

Include the affected version, impact, minimal reproduction, and any suggested
mitigation. Never include live tokens or full Claude session state.

## Security boundaries

This package is configuration, not an operating system sandbox. The
permission rules in `settings.example.json` are a shared safety baseline, not
a guarantee: Claude Code, the shell, installed hooks, project instructions,
MCP servers, and the target repository remain part of the trusted computing
base. Agent definitions never grant external-action authority. Review
`CLAUDE.md`, `agents/`, `settings.example.json`, and `hooks/` before
installing them.
