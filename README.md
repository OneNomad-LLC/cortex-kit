# cortex-kit

Open-source building blocks for [Cortex](https://pyre.sh) — adapters, pipelines, providers, SDKs, and storage backends.

This is a sibling of the [cortex server](https://github.com/OneNomad-LLC/cortex) (closed). The server consumes these packages from npm; everything in this repo is independently usable if you want to build your own MCP knowledge engine on top of the same primitives.

## What's here

```
packages/
├── core/                       Type primitives shared across the kit
├── adapter-sdk/                Base class + retry + rate-limit + idempotency for source adapters
├── llm-core/                   LLMRouter interface + per-task routing types
├── llm-sdk/                    Base provider classes + OpenAI-compatible wrapper
├── pipeline-core/              Pipeline framework (multi-step LLM orchestration)
├── cache-sqlite/               Tag-based KV cache backed by node:sqlite
├── github-auth/                Device-flow OAuth helper for GitHub
│
├── adapter-bitbucket/          Bitbucket repos / commits / PRs
├── adapter-confluence/         Confluence pages
├── adapter-github/             GitHub repos / commits / PRs / issues
├── adapter-jira/               Jira tickets
├── adapter-linear/             Linear issues
├── adapter-loom/               Loom video transcripts
├── adapter-notion/             Notion pages + databases
├── adapter-obsidian/           Obsidian vault watcher
├── adapter-slack/              Slack channels + threads
│
├── pipeline-code/              Source-code chunking + symbol extraction
├── pipeline-conversation/      Slack/email/transcript chunking
├── pipeline-doc/               Markdown / HTML doc chunking
├── pipeline-meeting/           Meeting-transcript brief + decision extraction
│
├── provider-ollama/            Ollama local-LLM provider
├── provider-openrouter/        OpenRouter cloud-LLM provider
│
└── memory-pgvector/            Postgres + pgvector storage backend
```

## Install

Each package is published to npm under the `@onenomad` scope:

```sh
npm install @onenomad/cortex-adapter-github
npm install @onenomad/cortex-pipeline-doc
npm install @onenomad/cortex-memory-pgvector
```

You almost never use these in isolation — they compose into a [cortex server](https://github.com/OneNomad-LLC/cortex) instance, or your own MCP server if you want to roll your own.

## Contributing

Adapter PRs are welcome. The shape:

1. Copy `packages/adapter-bitbucket/` (smallest example) as a template
2. Implement `fetch()` against your source's API
3. Implement `transform()` to map source items to `NormalizedItem`
4. Add a `WizardModule` spec for guided setup
5. Open a PR — the cortex server picks up new adapters automatically once they're in the workspace

See `packages/adapter-sdk/README.md` for the full adapter contract.

## Versioning

Each package versions independently with semver. Breaking changes get a major bump; cortex server (closed-source consumer) pins ranges so adapter authors can ship patches without coordination.

## Where the rest of Cortex lives

- **[OneNomad-LLC/cortex](https://github.com/OneNomad-LLC/cortex)** — the cortex server (MCP transport + HTTP API). Closed-source; runs in OneNomad's hosted Cortex Cloud.
- **[pyre.sh](https://pyre.sh)** — the hosted dashboard + multi-tenant control plane. Sign up to use Cortex without running it yourself.
- **[OneNomad-LLC/engram-mcp](https://github.com/OneNomad-LLC/engram-mcp)** — sibling memory MCP server (also OSS).
- **[OneNomad-LLC/persona-mcp](https://github.com/OneNomad-LLC/persona-mcp)** — sibling personality MCP server (also OSS).

## License

Apache 2.0. See `LICENSE`.

## Branch flow

`development` → `staging` → `main`. PRs land on development; releases promote through staging.
