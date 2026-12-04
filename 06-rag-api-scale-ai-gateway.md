# RAG API, scale and AI gateway foundations

This lesson supports [Batch 015](12-reported-interview-experiences/batch-015-2026-12-04-rag-api-scale-ai-gateway.md) and the [Enterprise Document Intelligence Assistant](PROJECT_ENTERPRISE_DOCUMENT_ASSISTANT.md).

## Dependency order

1. [GenAI concept foundations](00-genai-concept-foundations.md): tokens, chunks, embeddings and retrieval.
2. [RAG ranking, freshness and resilience](02-rag-ranking-freshness-resilience.md): search quality and failure handling.
3. [Enterprise RAG isolation and federation](04-enterprise-rag-isolation-federation.md): tenant authorization.
4. This lesson: expose ingestion safely, scale reads and writes, then add a provider gateway.
5. Build the lab before claiming readiness.

## 1. A chunking and embedding API

### First principles

A document is usually too large and too broad to retrieve as one object. **Chunking** divides it into smaller passages. An **embedding model** converts each passage into a numeric vector whose direction represents meaning. Similarity search compares the question vector with stored passage vectors.

Chunk size is measured in model tokens, not Python characters. Overlap repeats a small boundary region so a sentence split across chunks is not lost. Too-small chunks lose context; too-large chunks mix topics and consume prompt space.

**MuleSoft analogy:** chunking resembles transforming a bulk canonical payload into business records before publishing them. Each record needs source identity, ordering and version metadata so it can be traced and replaced.

### API contract

Do not accept arbitrary file paths or a client-supplied tenant identity. The authenticated principal supplies tenant scope. The request carries controlled content and options.

```python
from pydantic import BaseModel, Field

class IngestRequest(BaseModel):
    document_id: str = Field(min_length=1, max_length=100)
    text: str = Field(min_length=1, max_length=2_000_000)
    chunk_tokens: int = Field(default=400, ge=100, le=1000)
    overlap_tokens: int = Field(default=60, ge=0, le=200)

class IngestAccepted(BaseModel):
    job_id: str
    status: str = "accepted"
```

Validate that overlap is smaller than chunk size. For large documents, return 202 Accepted and process asynchronously.

### Worker flow

```text
validated request
 -> content hash and version
 -> token-aware chunks
 -> batch embedding calls
 -> vector upsert with tenant/document/version metadata
 -> mark version ready
 -> atomically activate new version
```

Never expose a half-built index as current. Use an idempotency key based on tenant, document ID and content hash.

### Annotated skeleton

```python
@app.post("/documents", status_code=202, response_model=IngestAccepted)
async def ingest(req: IngestRequest, principal=Depends(current_principal)):
    require_role(principal, "document-writer")
    validate_chunk_policy(req.chunk_tokens, req.overlap_tokens)

    job = await jobs.create_once(
        tenant_id=principal.tenant_id,
        document_id=req.document_id,
        content_hash=sha256_text(req.text),
        payload=req.model_dump(),
    )
    await queue.publish({"job_id": job.id})
    return IngestAccepted(job_id=job.id)

async def process(job_id: str):
    job = await jobs.load(job_id)
    chunks = token_chunk(
        job.text,
        size=job.chunk_tokens,
        overlap=job.overlap_tokens,
    )
    vectors = await embed_in_batches([c.text for c in chunks], batch_size=32)
    await vector_store.upsert([
        {
            "id": f"{job.version}:{c.position}",
            "vector": vector,
            "metadata": {
                "tenant_id": job.tenant_id,
                "document_id": job.document_id,
                "version": job.version,
                "position": c.position,
            },
        }
        for c, vector in zip(chunks, vectors)
    ])
    await versions.activate_atomically(job.document_id, job.version)
```

## 2. Scaling RAG to many users

“Millions of users” is not a single throughput number. Clarify monthly users, peak requests per second, document volume, freshness target, latency objective, geography and tenant isolation.

Separate two workloads:

- **ingestion plane:** documents, parsing, chunks, embeddings and index updates;
- **query plane:** authentication, retrieval, reranking, prompt assembly and generation.

The query plane is latency-sensitive. Ingestion can usually be asynchronous.

### Scalable shape

```text
API gateway
 -> stateless FastAPI query service
 -> tenant-aware hybrid retrieval
 -> reranker
 -> model gateway
 -> cited response

object store -> ingestion queue -> workers -> versioned search indexes
```

Apply backpressure at queues and provider concurrency limits. Scale each component from observed saturation rather than user count alone.

### Capacity calculation

If peak traffic is 300 requests/second and each request occupies a model slot for 4 seconds:

```text
required concurrent model requests ≈ 300 × 4 = 1,200
```

Then account for provider quotas, retries and headroom. This is Little’s Law in simple form: concurrency ≈ arrival rate × time in system.

### Cache carefully

- Cache document parsing and embeddings by content hash.
- Cache retrieval by tenant, permission version, corpus version, query and retrieval settings.
- Cache final answers only for safe, stable questions with citations and expiry.
- Never share cache entries across tenants or incompatible permissions.

## 3. An AI gateway

An **AI gateway** sits between applications and model providers. It applies cross-cutting controls: provider routing, authentication, quotas, timeouts, retries, cost accounting, redaction and trace metadata.

**MuleSoft analogy:** it resembles an API gateway for model endpoints. It does not own the document retrieval or business workflow. Those remain in the RAG/agent service.

### Typed internal request

```python
class ModelRequest(BaseModel):
    task: Literal["answer", "rerank", "summarize"]
    messages: list[dict]
    tenant_id: str
    data_classification: Literal["public", "internal", "restricted"]
    max_output_tokens: int
    latency_budget_ms: int
    idempotency_key: str | None = None
```

The gateway derives tenant identity from trusted authentication rather than accepting the model-visible value blindly.

### Routing policy

```python
def select_provider(req: ModelRequest, health, policy):
    allowed = policy.providers_for(req.data_classification)
    healthy = [p for p in allowed if health[p].available]
    affordable = [p for p in healthy if p.supports(req.task)]
    if not affordable:
        raise NoCompliantProvider()
    return min(affordable, key=lambda p: predicted_cost_latency(p, req))
```

A provider fallback is allowed only if it meets the same data-residency, capability and safety requirements. Do not retry blindly after an uncertain side effect.

## Progressive lab

1. Implement asynchronous document ingestion with content-hash idempotency.
2. Create 100 synthetic documents for two tenants.
3. Load test the query endpoint at 10, 25 and 50 requests/second.
4. Add a model gateway with a primary fake provider and a slower fallback.
5. Inject quota exhaustion, a timeout and one malformed provider response.

Record:

- ingestion completion and duplicate-job count;
- retrieval recall@5;
- cross-tenant leak count;
- p50 and p95 latency;
- queue depth;
- provider success/fallback rate;
- tokens and estimated cost per successful answer.

**Expected:** no duplicate active versions, zero cross-tenant evidence, bounded timeouts, and a labeled degraded response when no compliant provider is available.

## Interview checklist

Explain in this order:

1. validate inputs and identity;
2. process ingestion asynchronously and idempotently;
3. version indexes atomically;
4. separate ingestion and query scaling;
5. calculate peak concurrency from traffic and latency;
6. scope caches by authorization and corpus version;
7. centralize provider controls in a gateway;
8. measure quality, latency, failures and cost.

Readiness remains **Untested** until the lab is implemented and measured.
