# Installation

## Prerequisites

- **Node.js** 18+ (20 recommended)
- **Firestore** — Google Cloud project with Firestore enabled
- **Embedding provider** — Vertex AI (default), or local via Ollama

## Install

```bash
npm install cortex-engine
```

## Configure Firestore

cortex-engine uses Firestore as its persistence layer. You need:

1. A Google Cloud project with Firestore enabled
2. A service account key or Application Default Credentials

```bash
# Option A: Service account key
export GOOGLE_APPLICATION_CREDENTIALS="/path/to/service-account.json"

# Option B: Application Default Credentials (if running on GCP)
gcloud auth application-default login
```

Set your GCP project:

```bash
export GCP_PROJECT_ID="your-project-id"
```

## Configure Embeddings

cortex-engine generates embeddings for semantic search. Default is Vertex AI:

```bash
# Vertex AI (default, requires GCP)
# Uses your GOOGLE_APPLICATION_CREDENTIALS automatically

# Ollama (local, no cloud needed)
export EMBED_PROVIDER="ollama"
export OLLAMA_URL="http://localhost:11434"
export EMBED_MODEL="nomic-embed-text"
```

## Verify

```typescript
import { CortexEngine } from 'cortex-engine';

const cortex = new CortexEngine({
  projectId: process.env.GCP_PROJECT_ID,
});

// Write something
await cortex.observe('cortex-engine is installed and working');

// Read it back
const results = await cortex.query('what do I know?');
console.log(results);
```

## Next Steps

- [[Quick Start]] — Build something with cortex in 5 minutes
- [[MCP Integration]] — Use cortex as an MCP server with Claude Code or Cursor
- [[Plugin Authoring]] — Extend cortex with custom tools
