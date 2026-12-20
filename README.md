# Plandy Skills

Official agent skills for [Plandy](https://plandy.ru) — the on-demand task tracker and collaborative Docs planning layer for AI coding agents.

## Install

### Using `npx skills`

```bash
npx skills add plandy-ru/plandy-skills
```

### Direct download (`curl`)

Installs the skill for Codex, Antigravity, Gemini CLI, Cursor (`.agents/skills/`), and Claude Code (`.claude/skills/`) without requiring GitHub access:

```bash
mkdir -p .agents/skills/plandy .claude/skills/plandy && curl -fsSL https://plandy.ru/skills/plandy/SKILL.md | tee .agents/skills/plandy/SKILL.md > .claude/skills/plandy/SKILL.md
```

## Connect the MCP Server

1. Create a workspace on [app.plandy.ru/sign-up/](https://app.plandy.ru/sign-up/) (free start, no credit card required).
2. Open `https://app.plandy.ru/<workspaceSlug>/settings/agents`, create a `WorkspaceAgent`, grant `view` or `edit` per target project and Docs collection, and mint a `plandy_agt_*` token.
3. Configure your HTTP MCP client:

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

Documentation: [docs.plandy.ru](https://docs.plandy.ru/en/agents-and-mcp/setup-and-clients/)

## License

MIT
