# Harness Targets

Where each kind of harness change goes, per client. Check which clients the repository serves first (look for `.claude/`, `CLAUDE.md`, `.github/copilot-instructions.md`, `.github/agents/`, `.github/hooks/`, `AGENTS.md`). Formats differ between clients: never copy a file from one column to another unchanged. Verified against the client documentation in December 2026; re-check it before a large change.

| Layer | Claude Code | GitHub Copilot (CLI, app, VS Code Copilot harness) |
| :--- | :--- | :--- |
| Project instructions | `CLAUDE.md` or `.claude/CLAUDE.md` (reads `AGENTS.md` when no `CLAUDE.md` exists) | `AGENTS.md` (root and nested) or `.github/copilot-instructions.md`. Does **not** read `CLAUDE.md` |
| Path-scoped rules | `.claude/rules/*.md` with `paths:` | `.github/instructions/**/*.instructions.md` with `applyTo:` |
| Skills | `.claude/skills/<name>/SKILL.md` | `.github/skills/<name>/SKILL.md` or `.agents/skills/<name>/SKILL.md` |
| Custom agents | `.claude/agents/*.md` | `.github/agents/*.agent.md` |
| Reusable prompts | `.claude/commands/*.md` | Skills only; `*.prompt.md` is not loaded by the Copilot harness |
| Hooks | `hooks` in `.claude/settings.json` (PascalCase events such as `PreToolUse`; decisions under `hookSpecificOutput`) | `.github/hooks/*.json` with `"version": 1` (camelCase events such as `preToolUse`; stdin fields `toolName`, `toolArgs`, `toolResult`; top-level `permissionDecision`, `permissionDecisionReason`, `modifiedArgs`; `timeoutSec`) |
| MCP servers | `.mcp.json` | `.mcp.json` (environment-variable references such as `${NAME}`; no `${input:...}` prompts) |

## Rules

- **One instruction source when both clients are served.** Put shared rules in `AGENTS.md` and leave `CLAUDE.md` absent (Claude Code then reads `AGENTS.md`), or make `CLAUDE.md` import it (`@AGENTS.md`). Two hand-maintained copies drift.
- **Hooks run once.** Copilot also reads inline hooks from the repository's `.claude/settings.json`. When a guard exists in both formats, make sure each client runs exactly one of them.
- **Convert hooks by contract, not by renaming.** Rewrite the script's input and output with the configuration, stage the new file as `*.json.disabled`, and test allow, deny, error and timeout paths before enabling it. Exit codes and timeouts do not mean the same thing in both clients.
- **Enforcement lives in the runtime.** A rule that must always hold needs a hook, a permission rule or the Copilot sandbox, not only instruction text.
