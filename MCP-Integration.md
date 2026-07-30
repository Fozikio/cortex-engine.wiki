# MCP Integration

cortex-engine runs as an MCP (Model Context Protocol) server, giving any MCP-compatible AI client access to persistent memory.

## Supported Clients

- **Claude Code** (CLI)
- **Claude Desktop**
- **Cursor**
- **Windsurf**
- Any client implementing the [MCP specification](https://modelcontextprotocol.io)

## Quick Setup

The fastest path: run `npx fozikio init my-agent` and open the directory in your MCP client. It generates a `.mcp.json` that works immediately.

## Manual Configuration

### Claude Code / Cursor (macOS/Linux)

Add to `.mcp.json` in your project root:

```json
{
  "mcpServers": {
    "cortex": {
      "command": "npx",
      "args": ["-y", "@fozikio/cortex-engine@1.3.0"]
    }
  }
}
```

### Claude Code / Cursor (Windows)

Windows requires the `cmd /c` wrapper to avoid `spawn npx ENOENT` errors:

```json
{
  "mcpServers": {
    "cortex": {
      "command": "cmd",
      "args": ["/c", "npx", "-y", "@fozikio/cortex-engine@1.3.0"]
    }
  }
}
```

> **Note:** `fozikio init` generates the correct config for your platform automatically.

### Claude Desktop

Add to `claude_desktop_config.json` (same platform rules as above):

```json
{
  "mcpServers": {
    "cortex": {
      "command": "npx",
      "args": ["-y", "@fozikio/cortex-engine@1.3.0"]
    }
  }
}
```

### With Firestore (cloud storage)

```json
{
  "mcpServers": {
    "cortex": {
      "command": "npx",
      "args": ["cortex-engine"],
      "env": {
        "GCP_PROJECT_ID": "your-project-id",
        "GOOGLE_APPLICATION_CREDENTIALS": "/path/to/credentials.json"
      }
    }
  }
}
```

### Scoped to a specific agent

```json
{
  "mcpServers": {
    "cortex": {
      "command": "npx",
      "args": ["cortex-engine", "--agent", "researcher"]
    }
  }
}
```

## Available Tools

The engine ships **59 cognitive tools**. Twelve are active by default — the rest are enabled per-namespace via config.

**Default core set (12):**

| Category | Tools |
|----------|-------|
| **Write** | `observe`, `wonder`, `speculate` |
| **Read** | `context`, `query`, `recall`, `neighbors` |
| **Ops** | `ops_append`, `ops_query`, `ops_update` |
| **System** | `stats`, `feedback` |

**Commonly enabled next:** `believe`, `reflect`, `digest`, `predict`, `validate`, `wander`, `dream`, `thread_create`, `thread_update`, `thread_resolve`, `threads_list`, `journal_write`, `journal_read`, `evolve`, `evolution_list`.

See [[Tool Reference]] for all 59 by category.

## Enabling the rest of the tools

Nothing to install — all 59 cognitive tools ship inside cortex-engine as of v1.0.0. Only the core set is active by default; the remaining categories (threads, journal, content, social, graph, maintenance, vitals, consolidation, beliefs, agents) are enabled per-namespace in your config:

```bash
npx fozikio tools     # list every tool by category
npx fozikio config    # view or edit which tools are active
```

Restart your MCP client after changing the active set and the new tools appear.

> The `@fozikio/tools-*` npm packages are **deprecated**. They were absorbed into core at v1.0.0 and are frozen on npm — installing them adds nothing. Third-party plugin authoring is still supported; see [[Plugin Authoring]].

## Remote Cortex (Cloud Run)

Instead of running cortex locally, you can connect to a hosted instance:

```json
{
  "mcpServers": {
    "cortex": {
      "type": "sse",
      "url": "https://your-cortex-service.run.app/mcp",
      "headers": {
        "x-cortex-token": "your-api-token"
      }
    }
  }
}
```

See [[Deployment]] for setting up your own hosted instance.
