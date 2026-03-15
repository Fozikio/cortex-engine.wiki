# Tool Reference

Complete list of tools available in cortex-engine and official plugins.

## Core Tools

### Read Tools

| Tool | Description | Key Parameters |
|------|-------------|----------------|
| `query` | Semantic search over memories | `query`, `limit`, `tags` |
| `recall` | Retrieve by ID, tag, or recent | `id`, `tags`, `limit` |
| `retrieve` | Full retrieval with ranking | `query`, `strategy` |
| `neighbors` | Find related memories | `id`, `depth` |
| `wander` | Random exploration of memory graph | `seed` |
| `surface` | Surface memories by access pattern | `strategy` |
| `predict` | Make predictions from accumulated knowledge | `question` |
| `validate` | Check consistency of beliefs | `scope` |
| `stats` | Memory graph statistics | — |

### Write Tools

| Tool | Description | Key Parameters |
|------|-------------|----------------|
| `observe` | Record a fact | `content`, `tags`, `source` |
| `believe` | Track a belief with confidence | `content`, `confidence` |
| `contradict` | Challenge a belief | `belief_id`, `evidence` |
| `reflect` | Generate higher-order insight | `prompt` |
| `abstract` | Create abstraction from cluster | `memory_ids` |
| `link` | Create explicit connection | `from_id`, `to_id`, `type` |
| `forget` | Remove a memory | `id` |
| `notice` | Record something noteworthy | `content` |

### System Tools

| Tool | Description |
|------|-------------|
| `dream` | Run consolidation cycle |
| `sleep_pressure` | Check consolidation need |
| `consolidation_status` | Status of last dream |
| `graph_report` | Structural analysis |

---

## Plugin Tools

### @fozikio/tools-threads

| Tool | Description |
|------|-------------|
| `thread_create` | Start a new thought thread |
| `thread_update` | Add to or modify a thread |
| `thread_resolve` | Close a thread with resolution |
| `threads_list` | List active threads |

### @fozikio/tools-journal

| Tool | Description |
|------|-------------|
| `journal_write` | Write a session reflection |
| `journal_read` | Read past journal entries |

### @fozikio/tools-content

| Tool | Description |
|------|-------------|
| `content_create` | Create content pipeline item |
| `content_list` | List content items |
| `content_update` | Update content status |

### @fozikio/tools-evolution

| Tool | Description |
|------|-------------|
| `evolve` | Propose identity change |
| `evolution_list` | List past evolutions |

### @fozikio/tools-social

| Tool | Description |
|------|-------------|
| `social_read` | Read social post history |
| `social_update` | Update social tracking |

### @fozikio/tools-graph

| Tool | Description |
|------|-------------|
| `suggest_links` | Find potential connections |
| `suggest_tags` | Recommend tags for content |
| `find_duplicates` | Detect duplicate memories |
| `query_explain` | Explain retrieval results |

### @fozikio/tools-maintenance

| Tool | Description |
|------|-------------|
| `retrieval_audit` | Analyze retrieval quality |
| `resolve` | Resolve conflicting memories |

### @fozikio/tools-vitals

| Tool | Description |
|------|-------------|
| `vitals_get` | Read agent vitals |
| `vitals_set` | Update agent vitals |

### @fozikio/tools-reasoning

| Tool | Description |
|------|-------------|
| `intention` | Declare intent before action |
| `wonder` | Open-ended curiosity |
| `observe` | Structured observation |
| `believe` | Enhanced belief tracking |
| `speculate` | Exploratory reasoning |
