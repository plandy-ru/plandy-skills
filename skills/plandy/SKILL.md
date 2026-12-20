---
name: plandy
description: Use when planning, reading, creating, updating, or triaging projects, work items, cycles, modules, or Docs pages in a Plandy workspace, or when connecting an AI agent to Plandy via MCP or REST API.
metadata:
  version: "1.1.0"
---

# Plandy

Plandy (`https://app.plandy.ru`) is the planning and Docs layer for human and AI-agent delivery. Match the workspace language in work items, comments, and Docs.

## Connection & Credential Isolation

Use the configured `plandy` HTTP MCP server (`https://app.plandy.ru/mcp`, `Authorization: Bearer plandy_agt_<token>`) and its live tool definitions. Never mix credentials:

- Agent tokens (`plandy_agt_*`): `POST https://app.plandy.ru/mcp` only (`0 s` revocation cache).
- Human PATs (`X-Api-Key: plandy_api_*`): `https://app.plandy.ru/api/v1/` only.

If disconnected, ask the user to open `https://app.plandy.ru/<workspaceSlug>/settings/agents`, create a `WorkspaceAgent`, grant `view` or `edit` per project and Docs collection, and mint a `plandy_agt_*` token.

## Execution Recipe

1. **Fetch context in one call.** Call `GET /workspaces/{slug}/projects/{project_id}/summary/` for `counts`, `web_url`, `states` (`backlog`, `unstarted`, `started`, `completed`, `cancelled`), `labels`, active `cycles`, and `modules`. Read relevant Docs pages too.
2. **Use returned identifiers and URLs.** Never hardcode state names or UUIDs. Read `identifier` (`PROJ-12`) and `web_url` (`https://app.plandy.ru/<workspaceSlug>/browse/<PROJ-12>/`, `https://app.plandy.ru/<workspaceSlug>/docs/<pageId>/`) from responses.
3. **Store specs in Docs.** Save PRDs, architecture specs, and summaries in Docs rather than chat or task comments. Rapid `save`/`append` edits by the same author fold within the folding window; `PUT /workspaces/{slug}/pages/{page_id}/content/` creates a separate non-foldable snapshot.
4. **Write Markdown and batch steps.** Send `description_markdown` (plus optional `cycle_id`, `module_ids`) on work items and `comment_markdown` on comments. Validate IDs before mutating — live writes do not roll back automatically.
5. **Close with proof.** Move the item to a `started` state when starting. Before `completed`, post a `comment_markdown` note with changes, check/test output, and commit or PR link.

## `401` and `403` Errors

- **`403 Forbidden`:** Agents have zero implicit access (even public projects need an explicit grant; `view` rejects writes). Stop immediately — do not probe `/api/v1/` or switch to a PAT. Ask a Workspace Admin for a grant in `https://app.plandy.ru/<workspaceSlug>/settings/agents`.
- **`401 Unauthorized`:** Token is missing, expired, or revoked. Ask a Workspace Admin to mint a new `plandy_agt_*` token.

## Common Mistakes

| Mistake | Fix |
| -- | -- |
| Guessing `"In Progress"` or a state UUID | Pick the ID from `/summary/` `states` by group (`started`, etc.) |
| Probing `/api/v1/` after `403` | Stop and request an explicit grant in `Settings -> Agents` |
| Keeping specs only in chat or comments | Save them in Docs with version snapshots |
| Assuming failed writes roll back | Record created IDs and report succeeded vs failed steps |
