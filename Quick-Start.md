# Quick Start

Get cortex-engine running and make your first observations in 5 minutes.

## As an MCP Server

The fastest way to use cortex is as an MCP server with Claude Code, Cursor, or any MCP-compatible client.

### 1. Install

```bash
npm install -g cortex-engine
```

### 2. Configure your MCP client

Add to your MCP config (e.g., `.mcp.json` for Claude Code):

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

### 3. Start using it

Your AI agent now has access to cortex tools:

```
> observe("I prefer TypeScript over JavaScript for backend work")
> observe("The API uses Hono on Cloud Run")
> query("what do I know about the tech stack?")
> believe("Hono is better than Express for serverless", 0.8)
```

## As a Library

```typescript
import { CortexEngine } from 'cortex-engine';

const cortex = new CortexEngine({
  projectId: 'your-project-id',
});

// Observe facts
await cortex.observe('Users prefer dark mode');
await cortex.observe('The app uses React 19');

// Query with semantic search
const results = await cortex.query('what do users prefer?');

// Track beliefs with confidence
await cortex.believe('Dark mode increases retention', 0.7);

// Reflect — generates higher-order insights
await cortex.reflect('What patterns am I seeing in user behavior?');
```

## With Plugins

Plugins add specialized tools to cortex:

```bash
npm install @fozikio/tools-threads @fozikio/tools-journal
```

```typescript
import { CortexEngine } from 'cortex-engine';
import { threadsPlugin } from '@fozikio/tools-threads';
import { journalPlugin } from '@fozikio/tools-journal';

const cortex = new CortexEngine({
  projectId: 'your-project-id',
  plugins: [threadsPlugin, journalPlugin],
});

// Now you have thread and journal tools available
await cortex.threadCreate('Refactoring the auth system', {
  status: 'active',
  context: 'Moving from JWT to session-based auth',
});

await cortex.journalWrite('Decided to use session-based auth because...');
```

## Next Steps

- [[Architecture]] — Understand how cortex stores and retrieves memories
- [[Tool Reference]] — See every tool available
- [[Plugin Authoring]] — Build your own plugin
