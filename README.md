# DeltaForge MCP Server

**Give your AI assistant the context to write SQL for your actual data.**

DeltaForge brings your files, Delta Lake and Iceberg tables, and scheduled pipelines into one workspace. Connect Claude, Copilot, Cursor or Codex and your assistant can use that workspace to help you find the right data, write queries and explain where results came from.

## What changes when your assistant knows your data?

- **Spend less time explaining your schema.** Your assistant can look up table definitions and relationships before it suggests SQL.
- **Trace a result back to its source.** Follow a column through the tables and pipelines that produced it.
- **Get help building the next workflow.** Look up supported file formats, check SQL syntax and find the commands to [automate an import](https://deltaforge.org/pipeline-workflow) or [build a graph on Delta tables](https://deltaforge.org/graph).

The MCP server uses your DeltaForge permissions. Catalog and pipeline questions require a running installation. Documentation and SQL syntax checks also work offline.

[Start with DeltaForge Community for free](https://deltaforge.org/install) · [See the MCP tools](https://deltaforge.org/mcp-server) · [Get the VS Code extension with MCP included](https://marketplace.visualstudio.com/items?itemName=delta-forge.delta-forge)

## Run

```bash
npx deltaforge-mcp
```

On first run the native server binary for your platform is downloaded from this
repo's Releases and cached. Alternatively, install the native binary directly
from the [Releases](https://github.com/deltaforge-org/delta-forge-mcp/releases)
page (Linux/macOS tarball, Windows zip).

## Use with Claude

The server speaks MCP over stdio. Add it to Claude Desktop's config
(`claude_desktop_config.json`, reachable via Settings -> Developer -> Edit
Config), then restart Claude:

```json
{
  "mcpServers": {
    "deltaforge": {
      "command": "npx",
      "args": ["-y", "deltaforge-mcp"],
      "env": {
        "DELTAFORGE_CONTROL_PLANE_URL": "https://control.example.com"
      }
    }
  }
}
```

For Claude Code (CLI), register it once:

```bash
claude mcp add deltaforge -- npx -y deltaforge-mcp
```

Then ask Claude things like "validate this DeltaForge SQL", "show the lineage of
sales.public.orders", or "what schemas are in the catalog".

## Use with Codex

Add the server to your Codex config (e.g. `~/.codex/config.toml`):

```toml
[mcp_servers.deltaforge]
command = "npx"
args = ["-y", "deltaforge-mcp"]
env = { DELTAFORGE_CONTROL_PLANE_URL = "https://control.example.com" }
```

## Other clients

Cursor (`~/.cursor/mcp.json`) and any other MCP client use the same
`npx deltaforge-mcp` command. Ready-to-paste snippets for Claude, Codex, and
Cursor are in [`client-config/`](client-config/).

## Skills for your assistant

Skills tell your assistant how to build a pipeline with these tools: how to take a CSV folder, a JSON export, an API or a
database to bronze, silver and gold tables, and what to ask you on the way. Ask it: "Install the DeltaForge skills in this
project." They are in [`skills/`](skills/), with the other ways to install them.

## Connect to your control plane

The SQL-analysis and documentation tools work offline. The catalog, lineage, and
pipeline tools need a DeltaForge control plane. Configure it from the assistant
via the `configure_control_plane` tool, or set:

- `DELTAFORGE_CONTROL_PLANE_URL`: control-plane URL
- a session token / personal access token (`df_pat_...`) when prompted

Auth uses a device-authorization flow with automatic token refresh.

## Tools

Use these tools to check a proposed query against your catalog before running it.

- **SQL analysis**: validate syntax, explain a query, classify statements,
  extract tables, column-level lineage, format SQL, generate external-table DDL.
- **Docs and commands**: list commands, get command syntax, search the docs, and
  format-specific references (Delta, Iceberg, graph, CSV, JSON, XML, Excel, Avro,
  ORC, Parquet, Protobuf, EDI, healthcare, geospatial, security).
- **Catalog**: list zones / schemas / tables / views / external tables, describe
  objects, column lists, table stats and properties, table history and schema
  evolution, upstream/downstream lineage.
- **Pipelines and workspace**: pipeline status, schedules, pipeline source,
  workspace files and overview.
- **Demos and CLI**: search demos, fetch a demo, generate CLI commands.

## What this repo is

A distribution and support home: release binaries, client-config examples, and
issue tracking. The MCP server is closed-source; its source is not published
here. Issues and questions:
[github.com/deltaforge-org/delta-forge-mcp/issues](https://github.com/deltaforge-org/delta-forge-mcp/issues).
