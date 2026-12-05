# Nikbot-MCP-Skills

> **Legacy execution architecture — superseded for new work (2026-12-06).**
> Native OpenMausBot MCP is the preferred orchestration interface for new tasks.
> NikBot's original execution system is retained for historical recovery and
> unresolved work, not as a competing default scheduler. This decision does
> not certify that every former capability has migrated or authorize shutdown.

Reusable skills and protocols for coordinating Claude Code, Codex CLI and
Antigravity through supported execution interfaces.

- [Architecture decision and compatibility matrix](docs/MAUSBOT-MIGRATION.md)
- [Portable native-MCP caller skill](skills/using-mausbot-mcp/SKILL.md)
- [Original November 2026 execution directive](prompts/NIKBOT_MCP_UNIFIED_EXECUTION_DIRECTIVE_2026-11-11.md) (historical requirements baseline)
- [Existing terminal launcher](tools/sam-menu/README.md) (preserved)

Provider credentials, project-specific context, queue records, internal bot
identifiers, deployment paths and operator approvals are deliberately excluded.
Existing skill branches remain intact.
