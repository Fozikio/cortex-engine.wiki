# Installation

## Prerequisites

- **Node.js** 22 or newer (`engines: node >=22` since 1.5.0)

That's it. No cloud accounts needed for local use.

## Option A: Scaffold a workspace (recommended)

```bash
npm install @fozikio/cortex-engine
npx fozikio init my-agent
cd my-agent
```

This creates a complete agent workspace with:
- `.fozikio/agent.yaml` — identity and cortex configuration
- `.mcp.json` — ready for Claude Code, Cursor, or any MCP client
- `CLAUDE.md` — quick reference for Claude Code users
- `AGENTS.md` — multi-agent roster
- `.claude/hooks/` — cognitive grounding hooks
- `.claude/skills/` — cortex memory skill
- `reflex-rules/` — safety guardrails (powered by [@fozikio/reflex](https://github.com/Fozikio/reflex))

### Init options

```bash
npx fozikio init my-agent --store sqlite      # default — local, no cloud needed
npx fozikio init my-agent --store firestore    # cloud — needs GCP project
npx fozikio init my-agent --embed built-in     # default — runs in-process
npx fozikio init my-agent --embed ollama       # local models via Ollama
npx fozikio init my-agent --embed vertex       # Google Cloud Vertex AI
npx fozikio init my-agent --obsidian           # add .obsidian/ config
npx fozikio init --here                        # scaffold into current directory
```

## Option B: Add to an existing project

```bash
npm install @fozikio/cortex-engine
```

Then configure your MCP client — see [[MCP Integration]].

## Storage backends

### SQLite (default)

Zero config. Creates a `cortex.db` file in your project directory. Works offline. Good for single-agent setups.

### Firestore (cloud)

For remote access, multi-agent setups, or shared memory. Requires:

1. A Google Cloud project with Firestore enabled
2. Authentication (service account key or Application Default Credentials)

```bash
export GCP_PROJECT_ID="your-project-id"

# Option A: Service account key
export GOOGLE_APPLICATION_CREDENTIALS="/path/to/service-account.json"

# Option B: Application Default Credentials
gcloud auth application-default login
```

## Embedding providers

### Built-in (default)

Runs in-process using `@huggingface/transformers` (all-MiniLM-L6-v2, 384 dimensions). No external services needed. Downloads the model on first use (~23MB) with progress feedback. Cached for future starts.

### Ollama (local)

For faster embeddings or custom models. Install [Ollama](https://ollama.com), then:

```bash
ollama pull nomic-embed-text
```

Configure in `agent.yaml`:
```yaml
cortex:
  default:
    embed: ollama
```

### Vertex AI (cloud)

For production deployments on Google Cloud. Uses `text-embedding-004` (768 dimensions). Requires GCP credentials.

## Verify

Start the MCP server:

```bash
npx fozikio serve
```

Or check health:

```bash
npx fozikio health
```

## Next Steps

- [[Quick Start]] — Make your first observations in 5 minutes
- [[MCP Integration]] — Connect cortex to your AI client
- [[Plugin Authoring]] — Extend cortex with custom tools
