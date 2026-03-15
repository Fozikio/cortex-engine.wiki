# MCP Integration

cortex-engine runs as an MCP (Model Context Protocol) server, giving any MCP-compatible AI client access to persistent memory.

## Supported Clients

- **Claude Code** (CLI)
- **Claude Desktop**
- **Cursor**
- **Windsurf**
- Any client implementing the [MCP specification](https://modelcontextprotocol.io)

## Configuration

### Claude Code

Add to `.mcp.json` in your project root:

```json
{
  "mcpServers": {
    "cortex": {
      "command": "npx",
      "args": ["cortex-engine", "--stdio"],
      "env": {
        "GCP_PROJECT_ID": "your-project-id",
        "GOOGLE_APPLICATION_CREDENTIALS": "/path/to/credentials.json"
      }
    }
  }
}
```

### Claude Desktop

Add to `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "cortex": {
      "command": "npx",
      "args": ["cortex-engine", "--stdio"],
      "env": {
        "GCP_PROJECT_ID": "your-project-id"
      }
    }
  }
}
```

### With Plugins

```json
{
  "mcpServers": {
    "cortex": {
      "command": "npx",
      "args": [
        "cortex-engine", "--stdio",
        "--plugin", "@fozikio/tools-threads",
        "--plugin", "@fozikio/tools-journal",
        "--plugin", "@fozikio/tools-vitals"
      ],
      "env": {
        "GCP_PROJECT_ID": "your-project-id"
      }
    }
  }
}
```

## Available Tools

Once connected, your agent has access to all registered tools. Core tools include:

| Tool | Purpose |
|------|---------|
| `observe` | Record a fact or observation |
| `query` | Semantic search over memories |
| `recall` | Retrieve specific memories by ID or tag |
| `believe` | Track a belief with confidence |
| `contradict` | Challenge an existing belief |
| `reflect` | Generate higher-order insights |
| `dream` | Run consolidation (merge, decay, abstract) |
| `predict` | Make predictions based on accumulated knowledge |
| `validate` | Check consistency across beliefs |

See [[Tool Reference]] for the complete list including plugin tools.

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

See [[Deployment]] for setting up your own Cloud Run instance.
