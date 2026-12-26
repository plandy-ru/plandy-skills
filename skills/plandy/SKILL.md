---
name: plandy
description: Use when planning, reading, creating, updating, or triaging projects, work items, signals, cycles, milestones, or docs in Plandy, filing objective mid+ defects found in code, or connecting via MCP or REST API.
metadata:
  version: "2.1.1"
---

# Plandy

Plandy (`https://app.plandy.ru`) is the planning and Docs layer for delivery. Match workspace language in work items, comments, and Docs.

## Connection & Secret Hygiene

Keep a gitignored, workspace-scoped MCP config (`.mcp.json`, `.cursor/mcp.json`, `.agents/mcp_config.json`, `.devin/mcp_config.local.json`, or `.codex/config.toml`) pointing to `https://app.plandy.ru/mcp` with `Authorization: Bearer plandy_agt_<token>` — never store tokens globally or in Git. Never mix credentials:

- Agent tokens (`plandy_agt_*`): `POST https://app.plandy.ru/mcp` only (`0 s` revocation cache).
- Human PATs (`X-Api-Key: plandy_api_*`): `https://app.plandy.ru/api/v1/` only.

If disconnected, direct the user to `https://app.plandy.ru/<workspaceSlug>/settings/agents` for project/Docs grants and a `plandy_agt_*` token.

## Execution Recipe

1. **Fetch context.** Call `GET /workspaces/{slug}/projects/{project_id}/summary/` for `counts`, `web_url`, `signal_view`, `signals`, `states`, `labels`, non-archived `cycles` (find current by `start_date`/`end_date`), and `milestones` (with `updated_at`). Read relevant docs.
2. **Use returned IDs.** Never guess state names or UUIDs. Read `identifier` (`PROJ-12`) and `web_url`.
3. **Store specs in Docs.** Rapid `append/`/`insert/` edits fold into one version; `PUT /workspaces/{slug}/docs/{doc_id}/content/` creates a new one.
4. **Lock and use Markdown.** Send `description_markdown` (plus `cycle_id`/`milestone_ids`) and `comment_markdown`. Pass `expected_updated_at` on `PATCH`/`DELETE`/move/lock/archive (not on `DELETE .../relations/{related_id}/`, `cycle-issues/`, or `milestone-issues/`), and 64-char `version` on Docs `PUT /content/`, `insert/`, `restore/` (optional on `append/`). Missing returns `428` (`400` on `PUT /content/`); stale returns `409` with `current`/`current_version` — merge before retrying.
5. **File `mid+` Signals proactively.** When code work reveals an objective out-of-scope defect (`severity`: `mid|high|critical`; `category`: `bug|security|performance|resource|algorithm` — never `low`, taste nits, or wishes), do not mix its fix into the active task. Deduplicate via `GET /workspaces/{slug}/work-items/search/` and `GET /workspaces/{slug}/projects/{project_id}/signals/?search=...`, then immediately call `POST /workspaces/{slug}/projects/{project_id}/signals/` (or unassigned `Backlog` `work-items/` when `signal_view` is `false`) with 3-part `description_markdown`: (1) symptom, trigger, dated status (`verified by run YYYY-MM-DD` vs `read only, not run`), (2) `path:line`, symbol, siblings, reference, (3) `Done when...` test or bound.
6. **Check children before `DELETE`.** Docs remove nested docs (including others' public ones); work items remove sub-work items you created. List rows with this `parent` in `collections/{collection_id}/docs/?archived=true` or `work-items/`, name them, and wait for a yes.
7. **Close with proof.** Set `started` on start. Before `completed`, post `comment_markdown` with changes, test output, and commit/PR link.

## Errors

- **`403`, or `404` on a project:** Zero implicit access. Stop; do not probe `/api/v1/` or switch to a PAT. Ask a workspace admin for a grant in `Settings -> Agents`.
- **`403` with `edit`, or `400 DOC_OWNER_OR_ADMIN_REQUIRED`:** Only admins manage states/labels, delete others' records (except links and relations), edit others' comments/signals, or move/archive others' docs.
- **`401`:** Token missing, expired, or revoked. Request a new `plandy_agt_*` token.
- **Old names:** `410 ENDPOINT_RENAMED` / `400 FIELD_RENAMED` return the replacement; retry once.
