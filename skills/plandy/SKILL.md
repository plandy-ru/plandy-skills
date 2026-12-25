---
name: plandy
description: Use when planning, reading, creating, updating, or triaging projects, work items, cycles, milestones, releases, or docs in a Plandy workspace, or when connecting an AI agent to Plandy via MCP or REST API.
metadata:
  version: "2.1.0"
---

# Plandy

Plandy (`https://app.plandy.ru`) plans and documents delivery by people and AI agents. Write in the workspace language.

## Connection & Secrets

Keep the MCP config workspace-scoped and gitignored (`.mcp.json`, `.cursor/mcp.json`, `.agents/mcp_config.json`, `.devin/mcp_config.local.json`, or `.codex/config.toml`), pointing to `https://app.plandy.ru/mcp` with `Authorization: Bearer plandy_agt_<token>`; never global or committed. Do not mix:

- Agent tokens (`plandy_agt_*`): `POST https://app.plandy.ru/mcp` only.
- Human PATs (`X-Api-Key: plandy_api_*`): `https://app.plandy.ru/api/v1/` only.

If disconnected, send the user to `https://app.plandy.ru/<workspaceSlug>/settings/agents` for an agent, grants, and a token.

## Execution Recipe

1. **Fetch context in one call:** `GET /workspaces/{slug}/projects/{project_id}/summary/` gives `counts`, `web_url`, `states`, `labels`, `milestones`, and unarchived `cycles` (current one: by dates), with `updated_at`. Read its docs.
2. **Use returned IDs and URLs.** Never guess state names or UUIDs. Read `identifier` (`PROJ-12`) and `web_url`.
3. **Store specs in Docs.** Rapid `append/` and `insert/` edits fold into one version; `PUT .../docs/{doc_id}/content/` writes a separate one.
4. **Lock and write Markdown.** Send `description_markdown` (optional `cycle_id`, `milestone_ids`) and `comment_markdown`. Pass `expected_updated_at` on `PATCH`, `DELETE`, doc moves and locks, and archiving; 64-char `version` on Docs `PUT /content/`, `insert/`, `restore/` (optional on `append/`). Missing: `428` (`400` on `PUT /content/`). Stale: `409` with `current` / `current_version`; merge before retrying, never overwrite blindly.
5. **Look for children before `DELETE`.** A doc takes all nested docs, other people's public ones too; a work item takes the sub-work items you created. Nothing restores them. Find them by `parent` in `collections/{collection_id}/docs/?archived=true` or `work-items/`, name them, delete only after a yes.
6. **Close with proof.** Set `started` when you start. Before `completed`, comment changes, test output, and commit or PR link.

## Commits & Releases

- **Put the work item number (`PROJ-12`) in every commit message**: releases find commits by it. Except a merge of the main branch into a work branch: keep Git's `Merge branch 'main' into …`, a number written otherwise goes to main's commits.
- **Read a release in order** (project paths): `releases/?version=1.5.0`; its `work-items/` with hashes; `?expand=description`, a few at a time; code at GitHub or GitLab from `start_hash` to `current_hash`, with your own access. After a fix: `commits/?repository_id=…&from=<checked hash>`.
- **Lists come in parts.** Compare `repositories[].current_hash` and the total between parts; if either differs, read again.

## Errors

- **`403`, or `404` on a project:** even public projects need an explicit grant. Stop; do not probe `/api/v1/` or switch to a PAT. Ask a Workspace Admin in `Settings -> Agents`.
- **`403` despite `edit`, or `400 DOC_OWNER_OR_ADMIN_REQUIRED`:** only admins define states and labels, reopen releases, delete others' records (except links), edit others' comments and intake items, move or archive others' docs. Ask a project admin (workspace collections: workspace admin).
- **`401`:** token missing, expired, or revoked. Request a new one.
- **`410 ENDPOINT_RENAMED`, `400 FIELD_RENAMED`:** use the named replacement, retry once.
