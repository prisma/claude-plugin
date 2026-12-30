# Prisma plugin for Claude Code

Connects Claude Code to Prisma's hosted MCP server and adds a skill for setting up a Postgres database.

## What it includes

- **Hosted MCP server** (`https://mcp.prisma.io/mcp`): create, list and query Prisma Postgres databases, manage connection strings and backups, inspect Prisma Compute apps and deployments, and work with Object Storage buckets. See the [list of tools](https://www.prisma.io/docs/ai/mcp-tools).
- **`prisma-postgres-setup` skill**: reuses a database that is already configured, creates one in your Prisma account, or offers a temporary one with `npx create-db` when you have no account. It is a copy of the skill in [prisma/skills](https://github.com/prisma/skills/tree/main/prisma-postgres-setup).

## Setup

Install the plugin in Claude Code:

```text
/plugin install prisma@claude-plugins-official
```

Then run `/mcp` and sign in with your Prisma account. Select the workspace the server may use. If you don't have an account, sign up at [Prisma Console](https://console.prisma.io).

The Compute tools manage existing apps and deployments. They do not build or upload your code. To deploy an app, follow the [Prisma Compute guide](https://www.prisma.io/docs/prisma-compute/deploy).

The plugin has no local server. To run Prisma ORM migrations or open Prisma Studio, use the Prisma CLI in your project.

## Try it

- "List my Prisma projects and Prisma Postgres databases."
- "I need a Postgres database for this app and have no account."
- "Show the latest deployment logs for my Prisma Compute app."

Some tools change or delete resources. Check the workspace and the resource before you approve an operation.

## Links

- [MCP server documentation](https://www.prisma.io/docs/ai/tools/mcp-server)
- [Privacy](https://www.prisma.io/privacy)
- [Terms](https://www.prisma.io/terms)
