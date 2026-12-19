# Agent instructions

MCP server for Rancher Manager API with stdio and HTTP transports.

Follow org defaults: https://github.com/DataKnifeAI/.github/blob/main/AGENTS.md
Shared skills: https://github.com/DataKnifeAI/agent-skills

Do not add vendor-only instruction files (`CLAUDE.md`, `.cursorrules`, Copilot
copies, Cursor `.mdc`).

## This repository

### Rancher Manager MCP

Go MCP server for Rancher Manager API (stdio + HTTP).

## Key paths

- `cmd/main.go` — entry point
- `internal/server/` — tool registration and Rancher client
- `internal/mcp/` — MCP protocol

## Conventions

- Tokens via env / `.env.example` only; never commit secrets
- Rancher API: `/apis/management.cattle.io/v3/` with Bearer auth
