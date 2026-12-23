---
name: plandy
description: Use when planning, reading, creating, updating, or triaging projects, work items, cycles, milestones, or docs in a Plandy workspace, or when connecting an AI agent to Plandy via MCP or REST API.
metadata:
  version: "2.0.2"
---

# Plandy

Plandy (`https://app.plandy.ru`) is the planning and Docs layer for human and AI-agent delivery. Match the workspace language in work items, comments, and Docs.

## Connection & Secret Hygiene

Use a workspace-scoped, gitignored MCP config (`.mcp.json` for Claude Code and VS Code, `.cursor/mcp.json`, `.agents/mcp_config.json`, `.devin/mcp_config.local.json`, or `.codex/config.toml`) pointing to `https://app.plandy.ru/mcp` with `Authorization: Bearer plandy_agt_<token>` — never store agent tokens globally or commit them to Git. Never mix credentials:

- Agent tokens (`plandy_agt_*`): `POST https://app.plandy.ru/mcp` only (`0 s` revocation cache).
- Human PATs (`X-Api-Key: plandy_api_*`): `https://app.plandy.ru/api/v1/` only.

If disconnected, direct the user to `https://app.plandy.ru/<workspaceSlug>/settings/agents` to create an agent, grant `view` or `edit` per project and Docs collection, and mint a `plandy_agt_*` token.

## Execution Recipe

1. **Fetch context in one call.** Call `GET /workspaces/{slug}/projects/{project_id}/summary/` for `counts`, `web_url`, `states`, `labels`, `cycles` that are not archived (find the current one by `start_date` and `end_date`), and `milestones` (all with `updated_at`). Read relevant docs too.
2. **Use returned IDs and URLs.** Never guess state names or UUIDs. Read `identifier` (`PROJ-12`) and `web_url` from responses.
3. **Store specs in Docs.** Rapid `append/` and `insert/` edits fold into one version; `PUT /workspaces/{slug}/docs/{doc_id}/content/` creates a separate one.
4. **Use optimistic locking and Markdown.** Send `description_markdown` (plus optional `cycle_id`, `milestone_ids`) and `comment_markdown`. Pass `expected_updated_at` on `PATCH`, `DELETE`, doc moves and locks, and archiving, and 64-char `version` on Docs `PUT /content/`, `insert/`, and `restore/` (optional on `append/`). A missing value returns `428` (`400` on `PUT /content/`); a stale one returns `409` with `current` / `current_version` — merge concurrent edits before retrying, never overwrite blindly.
5. **Look for children before `DELETE`.** A doc takes every nested doc along, other people's public ones too; a work item takes the sub-work items you created. Nothing restores them, and the record itself does not list them. Find rows with this `parent` in `collections/{collection_id}/docs/?archived=true` or `work-items/`, name them to the user, and delete only after a yes.
6. **Close with proof.** Move to `started` when starting. Before `completed`, post a `comment_markdown` note with changes, check/test output, and commit or PR link.

## `400`, `401`, `403`, `404`, and `410` Errors

- **`403 Forbidden`, or `404` on a project:** Zero implicit access (even public projects require an explicit grant). Stop immediately — do not probe `/api/v1/` or switch to a PAT. Ask a Workspace Admin for a grant in `Settings -> Agents`.
- **`403` despite `edit`, or `400 DOC_OWNER_OR_ADMIN_REQUIRED`:** Only admins define states and labels, delete others' records (except links), edit others' comments and intake items, and move or archive others' docs. Ask a project admin (workspace collections: a workspace admin).
- **`401 Unauthorized`:** Token missing, expired, or revoked. Request a new `plandy_agt_*` token.
- **Old names:** `410 ENDPOINT_RENAMED` and `400 FIELD_RENAMED` name the replacement; use it and retry once.
