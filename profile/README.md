# Hadrian Gateway

Open-source infrastructure for running AI agents: a gateway, the tools they
control, and a client to drive them.

## Projects

### [hadrian](https://github.com/hadriangateway/hadrian)

An open-source **AI Gateway** with a unified, OpenAI-compatible API that routes
requests across multiple LLM providers (OpenAI, Anthropic, Bedrock, Vertex,
Azure, and any OpenAI-compatible API). Single binary, single config, with all
enterprise features included for free: multi-tenancy, SSO/RBAC, guardrails,
semantic caching, budgets, observability, RAG, a multi-model chat UI, and a
server-side agentic loop via the Responses API.

### [platter](https://github.com/hadriangateway/platter)

*Your computer, served on a platter.* An **MCP server** that exposes Read,
Write, Edit, Bash, Glob, Grep, and JS tools over stdio and StreamableHTTP, so
browser-based or any MCP-compatible agent can control a computer. OAuth 2.1,
external JWKS, path/command restrictions, and an optional sandbox.

### [hagent](https://github.com/hadriangateway/hagent)

A thin terminal agent client (**TUI**) for Hadrian's OpenAI-compatible
`/v1/responses` API, in the Codex / Claude Code style. Hadrian runs the entire
agentic loop server-side, so hagent stays genuinely thin: it streams and
renders responses and handles the interactive bits (MCP approvals, OAuth login).
