---
name: plandy
description: Use when planning, reading, creating, updating, or triaging projects, work items, cycles, modules, or Docs pages in a Plandy workspace, or when connecting an AI agent to Plandy via MCP or REST API.
metadata:
  version: "1.0.0"
---

# Plandy

## Overview

Plandy (`https://app.plandy.ru`) is the on-demand project planning and collaborative Docs layer for human and AI-agent delivery. Match the workspace's language when writing work items, comments, and Docs.

## Connection and Credential Isolation

Use the configured `plandy` HTTP MCP server (`https://app.plandy.ru/mcp`, `Authorization: Bearer plandy_agt_<token>`) and follow the live tool definitions returned by the MCP server handshake. Never mix credential types:

- Agent tokens (`plandy_agt_*`) work only on `POST https://app.plandy.ru/mcp` (`0 s` revocation cache).
- Human PATs (`X-Api-Key: plandy_api_*`) work only on `https://app.plandy.ru/api/v1/`.

If MCP is not connected, direct the user to `https://app.plandy.ru/<workspaceSlug>/settings/agents` to create a `WorkspaceAgent`, grant `view` or `edit` per project and Docs collection, and mint a `plandy_agt_*` token.

## Execution Recipe

Follow these steps in order:

1. **Read workspace context first.** Inspect granted projects, active cycles (sprints), modules, and relevant workspace or project Docs pages before creating or changing work items.
2. **Resolve real project metadata.** Query the target project's `States` (match state group `backlog`, `unstarted`, `started`, `completed`, or `cancelled`), `Labels`, and `Estimates` before setting status or metadata. Never hardcode or guess state names or UUIDs.
3. **Store specs and decisions in Docs.** Write PRDs, architecture specs, and sprint summaries in Docs pages rather than transient chat or task comments. Every Docs body save creates an atomic version snapshot.
4. **Batch related steps and validate upfront.** Group related reads, filters, and updates cleanly to avoid redundant round-trips. Writes mutate live workspace state immediately with no automatic rollback if a later step fails — validate target IDs and payloads before mutating.
5. **Close work items with proof.** Move a work item to a `started` state when implementation begins. Before moving it to a `completed` state, post a verification comment stating what changed, the check/test output, and the commit or PR reference.

## Handling `401` and `403` Responses

- **`403 Forbidden`:** A `WorkspaceAgent` has zero implicit access — even public projects return `403` without an explicit grant, and `view` grants reject writes. Stop immediately (do not probe alternate endpoints, do not switch to a human PAT, and do not guess visibility bypasses). Ask a Workspace Admin to grant `view` or `edit` for that project or Docs collection in `https://app.plandy.ru/<workspaceSlug>/settings/agents`.
- **`401 Unauthorized`:** The token is missing, expired, or revoked (`0 s` revocation cache). Ask a Workspace Admin to mint a replacement `plandy_agt_*` token.

## Common Mistakes

| Mistake | Fix |
| -- | -- |
| Passing `"In Progress"` or a guessed UUID as state | Query the project's `States` and select the ID whose group is `started` |
| Probing `/api/v1/` or assuming public projects are readable after `403` | Stop and ask a Workspace Admin for an explicit grant in `Settings -> Agents` |
| Putting architecture specs only in chat or issue comments | Save them in a Plandy Docs page so every edit keeps an atomic version snapshot |
| Running one-by-one chatty calls for linked reads/updates | Batch related reads and updates together using live MCP tool definitions |
| Assuming a failed multi-step write rolls back earlier steps | Record every created ID, stop on failure, and report succeeded vs failed steps |
