# FAQ

## General

### What is cortex-engine?

A cognitive memory layer for AI agents. It gives your agent persistent memory — observations, beliefs, reflections, and dream consolidation — stored in Firestore and retrieved via semantic search.

### How is this different from RAG?

RAG retrieves documents to augment prompts. Cortex is a living memory system — it observes, believes, forgets, reflects, and dreams. Memories have strength that decays over time. Beliefs have confidence that can be strengthened or contradicted. The agent doesn't just search a corpus — it builds understanding.

### Does it only work with Claude?

No. cortex-engine is an MCP server, which means it works with any MCP-compatible client — Claude Code, Claude Desktop, Cursor, Windsurf, and others. You can also use it as a TypeScript library in any Node.js project.

### Is it free?

cortex-engine is MIT licensed and free to use. You'll need a Google Cloud project for Firestore (which has a free tier). Embeddings via Vertex AI have a small cost, or you can use Ollama locally for free.

## Technical

### How are embeddings generated?

By default, cortex uses Vertex AI's `text-embedding-004` model (768 dimensions). You can switch to Ollama with `nomic-embed-text` for fully local operation.

### Can multiple agents share a cortex?

Yes. Deploy cortex as a Cloud Run service and point multiple agents at it. Each agent can have its own namespace, or they can share the same memory space.

### How does dream consolidation work?

When you call `dream()`, cortex:
1. Finds clusters of related memories
2. Merges near-duplicates
3. Generates abstractions from patterns
4. Decays low-strength, low-access memories
5. Strengthens frequently-accessed memories

Think of it like sleep — the agent processes what it's learned and consolidates it.

### What happens if Firestore is down?

Reads will fail with connection errors. cortex-engine doesn't have an offline fallback — it's designed for persistent, cloud-hosted operation. For local-only use cases, consider using the MCP stdio mode with Ollama.

## Troubleshooting

### "Permission denied" on Firestore

Check that your service account has the `Cloud Datastore User` role, or that Application Default Credentials are set up.

### Embeddings are slow

Vertex AI embeddings add ~100ms per call. For bulk operations, cortex batches them. If latency matters, use Ollama locally.

### "Tool not found" in MCP client

Make sure the plugin is installed and registered in your MCP config's `args` array. Restart your MCP client after config changes.
