# Document RAG Platform

Ask questions about your PDF and Markdown files and get streamed answers with source citations.

> **Status: in development.** Features and numbers below are goals, not results. Tick each item only when it works and is tested.

## Goals

| Metric | Target | Measured |
|---|---|---|
| Retrieval hit rate@5 (50 answerable questions) | ≥ 85% | TBD |
| Cached answer latency, server side, p95 | < 40 ms | TBD |
| Unanswerable questions correctly declined (10 questions) | ≥ 9 of 10 | TBD |
| Citations that support the answer (manual check) | ≥ 90% | TBD |

## Features

- [ ] Upload PDF and Markdown files, with processing status
- [ ] Hybrid retrieval: keyword + vector search
- [ ] Answers streamed to the browser
- [ ] Citations: page number (PDF) or heading (Markdown)
- [ ] Declines to answer when the documents don't cover the question
- [ ] Redis cache for repeat questions
- [ ] Repeatable evaluation suite

## Tech stack

| Layer | Choice |
|---|---|
| Backend | Java 21, Spring Boot 4.2, Spring AI 2.1 |
| Database | PostgreSQL with pgvector |
| Cache | Redis |
| Frontend | React, TypeScript, Vite |
| Models | Configurable: Ollama (local) or a hosted API |
| Tooling | Docker Compose, JUnit 5, Testcontainers, k6 |

## Architecture

```mermaid
flowchart LR
  U[React UI] -->|upload| I[Ingestion]
  I --> P[(PostgreSQL + pgvector)]
  U -->|question| Q[Query API]
  Q --> C{Redis hit?}
  C -->|yes| U
  C -->|no| R[Hybrid retrieval]
  R --> P
  R --> G{Relevant enough?}
  G -->|no| D[Decline]
  G -->|yes| L[LLM]
  L -->|SSE stream| U
```

## Design

**Ingestion**
1. Validate file type and size, then hash the content to reject duplicates.
2. Extract text with Spring AI's PDF and Markdown readers, keeping page or heading metadata.
3. Split into chunks. Start at about 500 tokens with 50 overlap, then tune using the evaluation suite. Spring AI's token splitter may not add overlap, so implement it if needed.
4. Embed and store each chunk. Mark the document `READY` or `FAILED`.

**Retrieval**
1. Run vector search (cosine) and PostgreSQL full-text search, top 20 each.
2. Merge with Reciprocal Rank Fusion: `score = Σ 1 / (60 + rank)`.
3. Send the top 5 chunks to the model.
4. Decline if there is no keyword match and the best cosine similarity is below a threshold. Tune the threshold on questions that are *not* in the final evaluation set.

**Citations**
The prompt numbers each chunk and asks the model to cite those numbers. The backend maps them to file and page/heading, and drops any number that wasn't supplied.

**Caching**
The key is a hash of the normalized question, the searched document IDs, a corpus version and the model settings. Uploading or deleting a document bumps the corpus version, so stale answers are never served.

## API

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/api/documents` | Upload a file |
| `GET` | `/api/documents` | List files and status |
| `DELETE` | `/api/documents/{id}` | Delete a file and its chunks |
| `POST` | `/api/chat` | Ask a question; returns a server-sent event stream |

Stream events: `token`, `citations`, `done`, `error`. The browser's `EventSource` only supports GET, so read this POST stream with `fetch`.

## Planned layout

```
backend/    Spring Boot app
frontend/   React app
eval/       questions.jsonl, sample documents, runner
load/       k6 scripts
docker-compose.yml
.env.example
```

## Build plan

| # | Milestone | Done when |
|---|---|---|
| 1 | Docker Compose: PostgreSQL, Redis, app skeleton | Health check passes |
| 2 | Ingestion | A sample PDF and Markdown file produce chunks with correct metadata |
| 3 | Vector search + answer | A known question returns the right passage |
| 4 | Evaluation suite | A baseline hit rate@5 is recorded |
| 5 | Hybrid search and chunk tuning | Target met, compared against the baseline |
| 6 | Streaming and citations | Answer appears token by token with working sources |
| 7 | Declining and caching | Both targets met |
| 8 | React polish, CI, demo | Fresh clone runs by following this README |

## Testing

**Unit:** chunking, rank fusion, cache keys, citation mapping.

**Integration (Testcontainers):** upload → index → search; delete removes chunks; corpus change invalidates the cache; a fake chat model keeps tests deterministic.

**Failure cases:** empty, corrupt, scanned-image, oversized and duplicate files; model timeout; Redis down (the app should still answer).

**Security:** documents are untrusted input. Test a file containing instructions such as "ignore previous instructions". Sanitize rendered Markdown, and keep API keys out of Git.

### Retrieval evaluation

Each line of `eval/questions.jsonl` holds a question and its expected source:

```json
{"question": "...", "file": "handbook.pdf", "page": 12}
```

For Markdown, use `heading` in place of `page`.

- **Hit rate@5** = questions with an expected source in the top 5 ÷ 50.
- Write questions in your own words, not copied from the text.
- Fix the question set before tuning. Keep a few extra questions aside for tuning.
- Record the models, chunk settings, corpus size and commit with every result.

### Latency test

Warm the cache, then use k6 to send repeat questions (for example, 10 virtual users for 1 minute). Time the request inside the server, from receipt to the last event, and report p95 along with the hardware used. Report uncached latency separately.

## Running locally

To be written after milestone 1: prerequisites, environment variables and start commands.

## Limitations

- No OCR, so scanned PDFs are not supported.
- Single user, no authentication. Run it locally only.
