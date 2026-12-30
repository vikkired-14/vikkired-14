## Hi, I'm Vikas 👋

Backend Engineer (Java) transitioning into **AI Engineering** — focused on retrieval systems, vector databases, LLM tooling, concurrency, and resilient backend transport.

### Open Source Contributions

#### Agent Transport & Concurrency — [`langchain4j/langchain4j`](https://github.com/langchain4j/langchain4j) (`langchain4j-mcp`)
- **[#7880](https://github.com/langchain4j/langchain4j/pull/7880)** *(merged)* — Ignore invalid SSE `retry:` values in `StreamableHttpMcpTransport` per the SSE specification.
- **[#7902](https://github.com/langchain4j/langchain4j/pull/7902)** *(open)* — Prevent stale cache writes during concurrent MCP list invalidation with generation-guarded caching.
- **[#7907](https://github.com/langchain4j/langchain4j/pull/7907)** *(open)* — Add exponential backoff to subsidiary SSE reconnects.

#### Retrieval & Vector Databases — [`qdrant/qdrant-client`](https://github.com/qdrant/qdrant-client)
- **[#1923](https://github.com/qdrant/qdrant-client/pull/1923)** *(open)* — Fail fast on non-retryable REST (`4xx`) and gRPC status codes in batch uploaders while keeping transient `5xx`, `408`, `JSONDecodeError`, and `UNAVAILABLE` retries.
- **[#1924](https://github.com/qdrant/qdrant-client/pull/1924)** *(open)* — Fine-grained per-`(kind, model_name)` locking in `Embedder` to eliminate duplicate concurrent FastEmbed model loads, with deterministic lock-contention tests.
- **[#1928](https://github.com/qdrant/qdrant-client/pull/1928)** *(open)* — Close already-opened sync/async gRPC channels when `_init_grpc_channel()` fails mid-pool initialization.
- **[#1930](https://github.com/qdrant/qdrant-client/pull/1930)** *(open)* — Preserve fractional `timeout` values and guard `None` / non-mapping `params` in `ApiClient` and `AsyncApiClient`.
- **[#1922](https://github.com/qdrant/qdrant-client/pull/1922)** *(open)* — Guard collapsed `float64` range in Distribution-Based Score Fusion (DBSF) against `ZeroDivisionError`.

#### LLM Integration — [`langchain-ai/langchain-google`](https://github.com/langchain-ai/langchain-google)
- **[#2238](https://github.com/langchain-ai/langchain-google/pull/2238)** *(open)* — Decode multiline base64 data URIs in `ImageBytesLoader` (`re.DOTALL`).

### Projects
- **[`qdrant-hybrid-eval`](https://github.com/vikkired-14/qdrant-hybrid-eval)** — Zero-Docker local Qdrant benchmark comparing Dense, BM25, RRF, DBSF, and pre- vs. post-filtering with `Recall@3`, `MRR@3`, and `NDCG@3` (synthetic multi-tenant fintech ticket dataset).

### Focus Areas
- **Languages & Backend:** Java, Python (`asyncio`, `httpx`, `grpcio`, `pytest`), PostgreSQL (`pgvector`, FTS)
- **AI & Retrieval:** Dense/sparse vectors, BM25, hybrid search (RRF & DBSF), payload filtering, MCP
