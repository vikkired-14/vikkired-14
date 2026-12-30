## Hi, I'm Vikas 👋

Backend Engineer (Java) transitioning into **AI Engineering** — focused on retrieval systems, vector databases, LLM tooling, concurrency, and resilient backend transport.

### Open Source Contributions

#### Retrieval & Vector Databases — [`qdrant/qdrant-client`](https://github.com/qdrant/qdrant-client)
- **[#1923](https://github.com/qdrant/qdrant-client/pull/1923)** *(open)* — Fail fast on non-retryable REST (`4xx`) and gRPC status codes in batch uploaders while keeping transient `5xx`, `408`, `JSONDecodeError`, and `UNAVAILABLE` retries.
- **[#1924](https://github.com/qdrant/qdrant-client/pull/1924)** *(open)* — Fine-grained per-`(kind, model_name)` locking in `Embedder` to eliminate duplicate concurrent FastEmbed model loads, with deterministic `threading.Event` tests.
- **[#1928](https://github.com/qdrant/qdrant-client/pull/1928)** *(open)* — Close already-opened sync/async gRPC channels when `_init_grpc_channel()` fails mid-pool initialization.
- **[#1922](https://github.com/qdrant/qdrant-client/pull/1922)** *(open)* — Guard collapsed `float64` range in Distribution-Based Score Fusion (DBSF) against `ZeroDivisionError`.

#### Agent Transport & Concurrency — [`langchain4j/langchain4j`](https://github.com/langchain4j/langchain4j) (`langchain4j-mcp`)
- SSE transport protocol spec compliance and generation-guarded cache invalidation (`#7880`, `#7902`).

#### LLM Integration — [`langchain-ai/langchain-google`](https://github.com/langchain-ai/langchain-google)
- Multimodal base64 input decoding and async Gemini API handling (`#2238`).

### Focus Areas
- **Languages & Backend:** Java, Python (`asyncio`, `httpx`, `grpcio`, `pytest`), PostgreSQL (`pgvector`, FTS)
- **AI & Retrieval:** Dense/sparse vectors, BM25, hybrid search (RRF & DBSF), payload filtering, MCP
