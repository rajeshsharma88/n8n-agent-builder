# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Purpose

This project is an N8N Agent Builder — a prompt-driven workspace for designing, building, and deploying workflows and AI agents in a live N8N instance. There is no application code to compile or test. The deliverables are N8N workflow definitions (JSON) created and deployed via the N8N MCP server and guided by the available N8N skills.

## Available Tools

### N8N Skills (invoke with the Skill tool)
These skills must be consulted **before** calling any n8n-mcp tool or writing any workflow logic. They carry hard-won knowledge about correct node formats, expression syntax, and architectural patterns.

| Skill | When to use |
|---|---|
| `n8n-mcp-skills:n8n-mcp-tools-expert` | **Always invoke first** before any n8n-mcp tool call — prevents wrong nodeType formats, bad parameter structures, and inefficient tool usage |
| `n8n-mcp-skills:n8n-workflow-patterns` | When designing a new workflow — covers webhook, API, database, AI agent, batch, and scheduled automation architectures |
| `n8n-mcp-skills:n8n-node-configuration` | When configuring specific nodes with correct parameter shapes |
| `n8n-mcp-skills:n8n-expression-syntax` | When writing `{{ }}` expressions that reference `$json`, `$node`, `$input`, or webhook data |
| `n8n-mcp-skills:n8n-code-javascript` | When writing Code node logic in JavaScript |
| `n8n-mcp-skills:n8n-code-python` | When writing Code node logic in Python |
| `n8n-mcp-skills:n8n-validation-expert` | When validating a completed workflow before deploying |

### N8N MCP Server
Provides direct access to the user's live N8N instance — creating, updating, activating, and managing workflows and credentials. Always load the `n8n-mcp-tools-expert` skill before deciding which MCP tool to call.

## Workflow for Building N8N Automations

1. **Understand the request** — clarify trigger type (webhook, schedule, manual, event), data sources, and output destination before touching any tool.
2. **Load `n8n-workflow-patterns`** — pick the right architectural pattern for the use case.
3. **Load `n8n-mcp-tools-expert`** — confirm which MCP tools to call and in what order.
4. **Configure nodes** — use `n8n-node-configuration` for each node type; use `n8n-expression-syntax` for any `{{ }}` field.
5. **Validate** — invoke `n8n-validation-expert` on the completed workflow JSON before deploying to the instance.
6. **Deploy** — use the MCP tools to create/update the workflow in the live instance and activate if appropriate.

## Key Conventions

- **Always use skill guidance before MCP tool calls.** The skills contain the correct nodeType strings, parameter keys, and connection formats — guessing produces broken workflows.
- **Expressions over hardcoded values.** Use `{{ $json.fieldName }}` and sibling node references rather than copying data into static fields.
- **Workflow JSON is the source of truth.** If a workflow needs to be saved for reuse, store it as a `.json` file in this directory named descriptively (e.g., `lead-enrichment-agent.json`).
- **Credentials are managed in the live N8N instance** — never embed API keys in workflow JSON files stored here.
