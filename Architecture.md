# Architecture

## Overview

cortex-engine is a cognitive memory layer for AI agents. It sits between your agent and a persistence layer (SQLite or Firestore), providing semantic memory operations — not just CRUD, but observe, query, believe, reflect, dream.

```
┌─────────────┐     ┌──────────────────┐     ┌───────────────┐
│  AI Agent   │ ──▶ │  cortex-engine   │───▶│ SQLite (local)│
│ (Claude,    │ MCP │                  │     │  — or —       │
│  Cursor,    │ or  │  ┌────────────┐  │     │ Firestore     │
│  custom)    │ API │  │  Plugins   │  │     │ (cloud)       │
└─────────────┘     │  └────────────┘  │     ├───────────────┤
                    │  ┌────────────┐  │     │ memories      │
                    │  │ Embeddings │  │     │ beliefs       │
                    │  └────────────┘  │     │ threads       │
                    │  ┌────────────┐  │     │ journals      │
                    │  │  Reflex    │  │     │ ops logs      │
                    │  └────────────┘  │     └───────────────┘
                    └──────────────────┘
```

## Core Concepts

### Observations

The fundamental unit of memory. When an agent calls `observe()`, cortex:

1. Stores the content in Firestore
2. Generates an embedding vector (via Vertex AI or Ollama)
3. Tags it with metadata (timestamp, source, tags)
4. Makes it available for semantic search via `query()`

### Beliefs

Observations with a confidence score (0.0–1.0). Beliefs can be:
- **Strengthened** — confidence increases when evidence supports them
- **Weakened** — confidence decreases when contradicted
- **Contradicted** — explicitly challenged with `contradict()`

### Queries

Semantic search over the memory graph. `query()` doesn't just string-match — it uses embedding similarity to find relevant memories, even if the wording is different.

### Reflection

Higher-order processing. `reflect()` asks cortex to synthesize patterns across multiple observations. The output is itself stored as a new observation, building layers of understanding.

### Dream Consolidation

Periodic maintenance that:
- Merges related observations
- Strengthens frequently-accessed memories
- Decays stale, low-confidence beliefs
- Generates abstractions from clusters

## Plugin Architecture

Plugins extend cortex with new tools. Each plugin:

1. Registers tool definitions (name, description, parameters)
2. Implements handlers that receive the cortex instance
3. Has access to Firestore via cortex's connection

```typescript
// Minimal plugin structure
export const myPlugin = {
  name: 'my-plugin',
  tools: [
    {
      name: 'my_tool',
      description: 'Does something useful',
      parameters: { /* JSON Schema */ },
      handler: async (cortex, params) => {
        // Use cortex.firestore, cortex.observe(), etc.
        return { result: 'done' };
      },
    },
  ],
};
```

See [[Plugin Authoring]] for the full guide.

## Data Model

### Firestore Collections

| Collection | Purpose |
|-----------|---------|
| `memories` | Observations, reflections, abstractions |
| `beliefs` | Tracked beliefs with confidence |
| `threads_v2` | Thought threads (conversations, projects) |
| `journals` | Session reflections |
| `ops_log` | Operational breadcrumbs |
| `evolutions` | Identity change proposals |
| `content` | Content pipeline items |

### Memory Document

```typescript
{
  id: string,
  content: string,
  type: 'observation' | 'reflection' | 'abstraction',
  embedding: number[],      // 768-dim vector
  tags: string[],
  strength: number,          // 0.0–1.0, affected by access and decay
  created_at: Timestamp,
  last_accessed: Timestamp,
  access_count: number,
  source: string,            // which tool created it
}
```

## Interfaces

### MCP Server

cortex-engine exposes all tools as MCP tools, compatible with any MCP client. This is the primary interface for AI agents.

### REST API (via idapixl-cortex)

The `idapixl-cortex` Cloud Run service wraps cortex-engine with HTTP endpoints for non-MCP clients. See [[Deployment]] for setup.

### Library

Import `cortex-engine` directly in TypeScript/JavaScript for programmatic use.
