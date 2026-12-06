# memre

`memre` is a local, file-based memory scaffold for AI applications. It separates
human-readable context, structured records, conversations, embeddings, and
knowledge so the store can be backed up or inspected without an external service.

## Storage layout

| Path | Purpose |
| --- | --- |
| `memory.json` | Structured memory data and store metadata. |
| `memory.md` | Human-readable notes and durable context. |
| `memory.db` | SQLite store for memory records and metadata. |
| `conversation.jsonl` | Append-only conversation entries, one JSON object per line. |
| `embedding.db` | SQLite store for source embeddings and embedding metadata. |
| `knowledge_base/` | Documents and other retrieved or curated knowledge. |
| `checkpoint.json` | References and state for a saved memory checkpoint. |

## Memory database

`memory.db` contains:

- `memories` - Memory content, type, timestamps, and optional JSON metadata.
- `metadata` - String key/value settings for the memory store.

The SQLite database is a convenient source for indexed or transactional
application data. Keep `memory.json` synchronized with it if both stores are
used by your application.

## Embedding database

`embedding.db` contains:

- `embeddings` - Source ID, model, dimension, binary vector, and creation time.
- `embedding_metadata` - String key/value settings for embedding generation.

Store vectors as a BLOB and record the embedding model used. Queries that need
semantic search can join embeddings to source IDs in the application.

## Conversation format

Each line in `conversation.jsonl` must be one complete JSON object:

```json
{"role":"user","content":"What should I remember?","timestamp":"2026-12-06T18:24:09Z"}
```

Recommended roles are `system`, `user`, and `assistant`. Timestamps should use
ISO 8601 format.

## Using checkpoints

`checkpoint.json` identifies a checkpoint and links to the current memory,
conversation, and knowledge locations. Create a new checkpoint ID and update
its state whenever a meaningful state transition is committed.

## Usage guidelines

- Append conversations instead of rewriting earlier lines.
- Use stable IDs for memory and embedding source records.
- Keep secrets and credentials out of all memory files.
- Back up the complete store, including SQLite databases and knowledge files.
- Define an application-level synchronization policy if JSON and SQLite copies
  of memory are maintained separately.
