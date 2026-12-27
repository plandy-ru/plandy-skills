# Plandy Skills

Official **optional** agent skills for [Plandy](https://plandy.ru) — the task tracker and collaborative Docs planning layer for AI coding agents.

> **Optional helper:** `Plandy MCP` works out of the box once you connect via browser OAuth 2.1 (`PKCE S256`, `plandy_oat_*`) or add a workspace-scoped HTTP MCP server configuration (`https://app.plandy.ru/mcp` + `Authorization: Bearer plandy_agt_<token>`). Installing this skill (`v2.2.3`) is not required — it gives your agent a ready-made planning checklist so you repeat fewer workflow instructions in prompts.

## Connect the MCP Server

1. Create a workspace on [app.plandy.ru/sign-up/](https://app.plandy.ru/sign-up/) (free start, no credit card required). This applies to both options below (`POST https://app.plandy.ru/mcp`, `/mcp`-only with `0 s` revocation; PATs `X-Api-Key: plandy_api_*` stay `/api/v1/`-only):
   - **OAuth 2.1 (`PKCE S256`, no token copy):** Enter `https://app.plandy.ru/mcp` in ChatGPT, Claude, or another OAuth-capable MCP client, sign in in the browser, pick a workspace, scope, and optional project/collection limits (`plandy_oat_*`). Manage active grants under `https://app.plandy.ru/<workspaceSlug>/settings/integrations` or `/settings/profile/integrations`.
   - **Workspace agent token (`plandy_agt_*`):**
     1. Open `https://app.plandy.ru/<workspaceSlug>/settings/agents`, create an agent, grant `view` or `edit` per target project and Docs collection, and mint a `plandy_agt_*` token.
     2. Add the HTTP MCP configuration to a **workspace-scoped** client file and add that file to `.gitignore` because `plandy_agt_*` is bound to a single workspace. The JSON below goes into `.mcp.json` (Claude Code, VS Code), `.cursor/mcp.json` (Grok Build, formerly Cursor), `.agents/mcp_config.json` (Antigravity) or `.devin/mcp_config.local.json` (Devin Desktop, formerly Windsurf). Codex uses TOML: see [client setup in Plandy Help](https://docs.plandy.ru/en/agents-and-mcp/setup-and-clients/).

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

### Project / team repository install

Commit `skills-lock.json` (no secrets inside) so teammates restore the skill with `npx skills install`:

```bash
npx skills add plandy-ru/plandy-skills
```

Keep `plandy_agt_*` tokens out of Git — store tokens only in your local gitignored workspace MCP config:

```gitignore
.agents/mcp_config.json
.mcp.json
.cursor/mcp.json
.devin/mcp_config.local.json
.codex/config.toml
```

## Update

New `Plandy MCP` operations appear on the server: nothing to update on your side. When Plandy workflow guidance changes (check `metadata.version` in `SKILL.md`, currently `2.2.3`), update in one command:

```bash
# Global install (default)
npx skills update plandy -g

# Project / team repository install
npx skills update plandy
```

Plandy Help: [Agent skill workflow & updates](https://docs.plandy.ru/en/agents-and-mcp/agent-skill/) · [MCP setup](https://docs.plandy.ru/en/agents-and-mcp/setup-and-clients/)

## License

MIT
