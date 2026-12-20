# Plandy Skills

Official **optional** agent skills for [Plandy](https://plandy.ru) — the on-demand task tracker and collaborative Docs planning layer for AI coding agents.

> **Optional helper:** `Plandy MCP` works out of the box once you add the HTTP MCP server configuration (`https://app.plandy.ru/mcp` + `Authorization: Bearer plandy_agt_<token>`). Installing this skill (`v1.0.0`) is not required — it gives your agent a ready-made planning checklist so you repeat fewer workflow instructions in prompts.

## Connect the MCP Server

1. Create a workspace on [app.plandy.ru/sign-up/](https://app.plandy.ru/sign-up/) (free start, no credit card required).
2. Open `https://app.plandy.ru/<workspaceSlug>/settings/agents`, create a `WorkspaceAgent`, grant `view` or `edit` per target project and Docs collection, and mint a `plandy_agt_*` token.
3. Add the HTTP MCP configuration to your client (`URL` + `Bearer` token — required for connecting):

```json
{
  "mcpServers": {
    "plandy": {
      "type": "http",
      "url": "https://app.plandy.ru/mcp",
      "headers": {
        "Authorization": "Bearer plandy_agt_<token>"
      }
    }
  }
}
```

## Install (Optional)

### Global install — recommended default (once per machine)

```bash
npx skills add plandy-ru/plandy-skills -g
```

Direct download (`curl`) without requiring GitHub or Node.js (Codex, Antigravity, Gemini CLI, Cursor via `~/.agents/skills/`, and Claude Code via `~/.claude/skills/`):

```bash
mkdir -p ~/.agents/skills/plandy ~/.claude/skills/plandy && curl -fsSL https://plandy.ru/skills/plandy/SKILL.md | tee ~/.agents/skills/plandy/SKILL.md > ~/.claude/skills/plandy/SKILL.md
```

### Project / team repository install

Commit `skills-lock.json` (no secrets inside) so teammates restore the skill with `npx skills install`:

```bash
npx skills add plandy-ru/plandy-skills
```

Keep `plandy_agt_*` tokens out of Git — store tokens only in your local/untracked MCP client config.

## Update

Live `Plandy MCP` operations update automatically on every `/mcp` handshake without updating this skill. When Plandy workflow guidance changes (check `metadata.version` in `SKILL.md`, currently `1.0.0`), update in one command:

```bash
# Global install (default)
npx skills update plandy -g

# Project / team repository install
npx skills update plandy
```

For `curl` installs, re-running the global `curl` command above overwrites `SKILL.md` in place.

Documentation: [Agent skill workflow & updates](https://docs.plandy.ru/en/agents-and-mcp/agent-skill/) · [MCP setup](https://docs.plandy.ru/en/agents-and-mcp/setup-and-clients/)

## License

MIT
