# Batch 015 — RAG API implementation, scale and AI gateway

**Collected:** 4 December 2026. **Readiness:** Untested.

## Evidence note

This batch adds one independent first-person candidate account:

- **Source:** [Reddit — “Finally broke out of the service-based company loop”](https://www.reddit.com/r/TechInterviewsIndia/comments/1y7is8q/finally_broke_out_of_the_servicebased_company/).
- **Firsthand:** the author describes personally interviewing with and receiving offers from a healthcare product company, FICO, Evalueserve, Persistent Systems, UseReady and PwC after moving from service-based companies toward AI Engineering/GenAI roles.
- **India relevance:** the author identifies as a 2022 VTU Bengaluru graduate and reports Indian compensation packages. The listed interviews include company-specific rounds and offers.
- **Date limitation:** Reddit displayed **“3d ago”** when verified on 4 December 2026; the page did not expose an exact calendar timestamp in the accessible view, so none is invented.
- **Wording:** the source mostly reports topics or design prompts rather than verbatim dialogue. The questions below are transparent normalizations of the reported prompts.
- **Counting:** six interview processes from one candidate count as **one independent candidate experience**. The experience counter increases from 19 to 20, not by six.

Many reported themes reinforce earlier batches. Three specific, non-duplicative implementation drills are taught here: an ingestion endpoint for chunking and embeddings, capacity-aware RAG scaling, and an AI gateway boundary.

## Dependency order

1. [GenAI concept foundations](../00-genai-concept-foundations.md).
2. [RAG ranking, freshness and resilience](../02-rag-ranking-freshness-resilience.md).
3. [Enterprise RAG isolation and federation](../04-enterprise-rag-isolation-federation.md).
4. [RAG API, scale and AI gateway foundations](../06-rag-api-scale-ai-gateway.md).
5. Apply all three drills to the [Enterprise Document Intelligence Assistant](../PROJECT_ENTERPRISE_DOCUMENT_ASSISTANT.md).

---

## 1. Design and implement an API endpoint for document chunking and embeddings

**Source:** normalized from the healthcare MNC Round 2 prompt.  
**Roadmap:** Stages 1B–3. **Priority:** P0.

### What it tests

Can you connect Python API engineering with the RAG ingestion pipeline? A good answer covers request validation, token-aware chunking, batch embeddings, metadata, asynchronous work, idempotency, authorization and version activation.

### Prerequisites from first principles

**Chunking** divides a document into smaller passages. Retrieval works at passage level because a whole manual may contain many unrelated topics. An **embedding** is a numeric vector representing meaning; similar questions and passages should be close in vector space.

The embedding model has a tokenizer, so chunk size should be based on tokens rather than Python characters. Overlap repeats a boundary region, but too much overlap creates duplicate retrieval results and cost.

**MuleSoft analogy:** treat a document like a bulk payload. Transform it into traceable business records, preserve source/version/position metadata, and publish records idempotently so retries do not create duplicate downstream state.

### Project placement

```text
POST /documents
 -> authenticate and authorize
 -> validate content and chunk policy
 -> create idempotent ingestion job
 -> return 202 Accepted
 -> worker chunks by tokens
 -> embed in batches
 -> upsert versioned vectors
 -> atomically activate version
```

### Annotated implementation

```python
class IngestRequest(BaseModel):
    document_id: str = Field(min_length=1, max_length=100)
    text: str = Field(min_length=1, max_length=2_000_000)
    chunk_tokens: int = Field(400, ge=100, le=1000)
    overlap_tokens: int = Field(60, ge=0, le=200)

@app.post("/documents", status_code=202)
async def ingest(req: IngestRequest, principal=Depends(current_principal)):
    if req.overlap_tokens >= req.chunk_tokens:
        raise HTTPException(422, "overlap must be smaller than chunk")

    require_role(principal, "document-writer")
    content_hash = sha256_text(req.text)

    job = await jobs.create_once(
        tenant_id=principal.tenant_id,       # from trusted identity
        document_id=req.document_id,
        content_hash=content_hash,           # makes retry detectable
        payload=req.model_dump(),
    )
    await queue.publish({"job_id": job.id})
    return {"job_id": job.id, "status": "accepted"}
```

Worker:

```python
async def process(job):
    chunks = token_chunk(
        job.text,
        size=job.chunk_tokens,
        overlap=job.overlap_tokens,
    )
    vectors = await embed_in_batches(
        [chunk.text for chunk in chunks],
        batch_size=32,
    )

    await vector_store.upsert([
        {
            "id": f"{job.version}:{chunk.position}",
            "vector": vector,
            "metadata": {
                "tenant_id": job.tenant_id,
                "document_id": job.document_id,
                "version": job.version,
                "position": chunk.position,
            },
        }
        for chunk, vector in zip(chunks, vectors)
    ])
    await versions.activate_atomically(job.document_id, job.version)
```

**Expected request:** a policy document plus document ID.  
**Expected immediate result:** HTTP 202 with one job ID.  
**Expected final result:** one active version whose chunks can be retrieved only by the correct tenant.

### Why this approach

Large embedding work should not occupy an HTTP worker until completion. Content-hash idempotency makes retries safe. Versioning prevents a partially written index from becoming active. Trusted identity and metadata filters protect tenants.

### Alternatives and trade-offs

- **Synchronous ingestion:** simpler for tiny text, but risks timeouts and poor throughput.
- **Asynchronous job:** reliable for large files, but needs queue and job status.
- **Character chunks:** easy, but do not match model token limits.
- **Token chunks:** accurate for context budgeting, with tokenizer dependency.
- **Fixed chunk size:** predictable, but can split semantic sections.
- **Structure-aware chunks:** preserve headings/tables, but parsers are more complex.
- **Replace vectors in place:** simple, but readers may see a half-updated document.
- **Version then switch:** safer, with more storage and cleanup work.

### Beginner-friendly interview answer

“I validate and authorize the request, create an idempotent background job, split the text using the embedding model’s tokenizer, generate embeddings in batches and store each vector with tenant, document, version and position metadata. I activate a new version only after every chunk is written. The API returns 202 because large documents should not block the request.”

### Senior-level answer

“I define size and content limits, trusted tenant scope, content-hash idempotency and versioned ingestion. Workers parse structure, chunk under token policies, batch and rate-limit embedding calls, checkpoint progress and write to a staging version. Atomic activation prevents partial visibility. I monitor queue age, per-stage failures, duplicate chunks, index lag, embedding drift and retrieval quality, with dead-letter and replay procedures.”

### Follow-ups and explained answers

**How do you select chunk size?**  
Build a labeled question set and compare retrieval recall and answer grounding across candidate sizes. There is no universal best number.

**Why store position?**  
It allows adjacent-chunk expansion, citations in document order and reconstruction of context.

**What happens when the embedding model changes?**  
Create a new index version because vectors from different embedding spaces are not directly comparable.

**How do you handle scanned PDFs?**  
Add OCR and layout extraction before chunking. Preserve page, bounding box and extraction-confidence metadata.

**Should the client send tenant_id?**  
It may appear for display, but authorization scope must come from verified identity claims.

### Common mistakes

Blocking the request during embedding; chunking by characters only; no document version; missing tenant metadata; client-controlled tenant scope; no size limits; duplicate jobs after retry; exposing partial index data; measuring ingestion without testing retrieval.

### Exercise

Ingest 20 documents twice, including one retry during worker execution. Test chunk sizes 200, 400 and 800 tokens against 15 known questions.

**Expected:** one active version per document, no duplicate chunk IDs, zero cross-tenant retrieval and a table comparing recall@5, answer grounding, vector count and ingestion time.

---

## 2. Design a RAG system capable of supporting millions of users

**Source:** normalized from the healthcare MNC Round 3 design prompt; scale and trade-offs were also reported at UseReady.  
**Roadmap:** Stages 4 and 7. **Priority:** P0.

### What it tests

Whether you turn a vague scale claim into workloads, service objectives, capacity estimates and isolation boundaries instead of drawing a large architecture with no numbers.

### Prerequisites from first principles

RAG has two workloads:

- **ingestion:** parse, chunk, embed and index documents;
- **query:** embed a question, retrieve, rerank, generate and cite an answer.

“Millions of users” might mean monthly accounts, not simultaneous traffic. Ask for peak requests per second, document volume, freshness, p95 latency, answer quality target, geography, provider quota and tenant rules.

**MuleSoft analogy:** size an integration platform from peak transactions, downstream response time and concurrency, rather than the total number of registered consumers.

### Project placement

```text
API gateway
 -> stateless FastAPI query replicas
 -> tenant-aware retrieval
 -> reranker
 -> AI gateway/model
 -> citation validation

object store
 -> ingestion queue
 -> parser/embedding workers
 -> versioned indexes
```

### Annotated capacity reasoning

Assume 300 peak requests/second and four seconds of model time:

```python
peak_rps = 300
model_seconds = 4
base_concurrency = peak_rps * model_seconds       # 1,200
headroom = 1.3
planned_slots = ceil(base_concurrency * headroom) # 1,560
```

This applies Little’s Law: work in progress is approximately arrival rate multiplied by time in system. Provider quotas, retries and streaming connections must fit the concurrency plan.

Add an end-to-end deadline:

```python
BUDGET_MS = {
    "auth": 50,
    "retrieval": 250,
    "rerank": 300,
    "generation": 3500,
    "validation": 150,
}

async def answer(req, principal):
    async with overall_timeout(4.5):
        evidence = await retrieve(req.question, principal, timeout=0.25)
        ranked = await rerank(req.question, evidence, timeout=0.30)
        return await generate_with_citations(ranked, timeout=3.5)
```

### Why this approach

Stateless query replicas scale horizontally. Queues absorb ingestion bursts. Separate scaling prevents document uploads from starving live questions. Explicit deadlines stop one dependency from consuming the whole latency objective.

### Alternatives and trade-offs

- **One service:** easy initially, but query and ingestion compete for CPU and connections.
- **Separated planes:** scalable and observable, with operational overhead.
- **Live source queries:** fresh, but slower and dependent on source availability.
- **Indexed data:** fast, but has freshness lag and deletion obligations.
- **Provider model:** simple capacity management, with quota/data-residency constraints.
- **Self-hosted model:** control and privacy, with GPU operations.
- **Final-answer cache:** low cost, but risky for permissions and changing data.
- **Retrieval cache:** safer when keyed by tenant, permission and corpus version.

### Beginner-friendly interview answer

“I first clarify peak traffic and service objectives. I separate asynchronous ingestion from the latency-sensitive query path, keep FastAPI query services stateless, enforce tenant filters before retrieval and apply end-to-end deadlines. I estimate model concurrency from peak RPS multiplied by model time, then plan quotas and headroom. I measure retrieval quality, grounded answers, p95 latency, errors and cost.”

### Senior-level answer

“I define SLOs and capacity per stage, then isolate ingestion and serving planes. The serving path has tenant-aware hybrid retrieval, bounded reranking, provider routing, streaming and citation validation under propagated deadlines. Versioned indexes and change events manage freshness. Backpressure protects queues and providers. Cache keys include tenant, permission and corpus versions. Load, chaos and quality tests cover quota exhaustion, hot tenants, stale indexes, provider faults and authorization.”

### Follow-ups and explained answers

**What would you scale first?**  
The saturated stage shown by measurements. Model concurrency often dominates latency/cost, but retrieval or reranking may be the actual bottleneck.

**How do you prevent one tenant from consuming capacity?**  
Use tenant quotas, fair queues, concurrency limits and cost attribution.

**How do you keep indexes fresh?**  
Consume source change events or scheduled deltas, build a new version, validate it and switch atomically.

**What if the model provider is slow?**  
Use deadlines, circuit breaking and a compliant fallback or labeled degraded response. Do not silently switch restricted data to an unapproved provider.

**How do you test quality at scale?**  
Run a stable evaluation set alongside load tests because a fast response with wrong retrieval is not success.

### Common mistakes

Using user count as capacity; no peak RPS; mixing ingestion and serving; unscoped cache; unlimited retries; no quota plan; only latency metrics; no index freshness or deletion process; claiming “Kubernetes solves scale.”

### Exercise

Load test the project at 10, 25 and 50 RPS with two tenants. Inject a slow model response and an ingestion burst.

**Expected:** p95 latency stays within the chosen target or the service sheds load clearly; ingestion does not starve queries; no tenant crosses its quota; retrieval recall and cross-tenant safety remain unchanged.

---

## 3. Explain an AI gateway and where it belongs in the architecture

**Source:** normalized from the UseReady Round 1 AI gateway architecture topic.  
**Roadmap:** Stages 6 and 7. **Priority:** P1.

### What it tests

Can you separate cross-cutting model-provider controls from RAG retrieval and agent orchestration? This maps closely to API integration experience while adding model-specific cost, token and data controls.

### Prerequisites from first principles

An **AI gateway** is a controlled entry point from applications to model providers. It can enforce authentication, approved models, quotas, redaction, timeouts, retries, routing, cost records and common observability.

It does not decide which documents are relevant and does not own LangGraph workflow state. The RAG or agent service makes those business decisions.

**MuleSoft analogy:** it resembles Kong or an API gateway in front of several model endpoints. The gateway handles policies and routing; the Process API still owns orchestration and business meaning.

### Project placement

```text
FastAPI/LangGraph service
 -> AI gateway
    -> compliant primary provider
    -> approved fallback provider
    -> local model

RAG service separately owns:
 identity -> retrieval -> evidence -> prompt -> validation
```

### Annotated policy

```python
class ModelRequest(BaseModel):
    task: Literal["answer", "rerank", "summarize"]
    messages: list[dict]
    classification: Literal["public", "internal", "restricted"]
    max_output_tokens: int = Field(le=2000)
    latency_budget_ms: int = Field(le=10_000)

def route(req: ModelRequest, principal):
    allowed = policy.allowed_providers(
        tenant_id=principal.tenant_id,
        data_classification=req.classification,
        task=req.task,
    )
    healthy = [provider for provider in allowed if health[provider].ready]
    if not healthy:
        raise NoCompliantProvider()
    return min(healthy, key=lambda p: predicted_cost_and_latency(p, req))
```

Trusted tenant identity comes from the authenticated principal. The gateway logs model, tokens, latency, outcome and trace ID without storing sensitive prompts by default.

### Why this approach

Provider policy is consistent across applications. A gateway makes quota, routing, cost and outage behavior observable. Keeping retrieval in the RAG service prevents the gateway from becoming a large untestable business monolith.

### Alternatives and trade-offs

- **Direct provider SDK in every service:** fast to start, but policies and telemetry drift.
- **Central gateway:** consistent controls, but adds latency and a critical dependency.
- **Static provider:** predictable, but weak during quota or regional failure.
- **Policy routing:** resilient and cost-aware, but must be deterministic and tested.
- **Full prompt logging:** easy debugging, but serious privacy risk.
- **Metadata plus hashes/samples:** safer, but less detail during incidents.

### Beginner-friendly interview answer

“An AI gateway sits between applications and model providers. It centralizes approved-model routing, authentication, quotas, token limits, timeouts, safe retries, redaction, cost tracking and traces. My RAG service still owns retrieval and grounding, while LangGraph owns workflow state. Fallback occurs only to a provider allowed for the same tenant and data classification.”

### Senior-level answer

“I treat the gateway as a policy enforcement and provider abstraction layer with workload identity, tenant quotas, classification-aware routing, propagated deadlines, circuit breakers, token/cost budgets and privacy-preserving telemetry. Policies are versioned and contract-tested. Writes or uncertain operations are not blindly retried. The gateway emits decision metadata so the application can evaluate quality and explain fallback without exposing sensitive prompts.”

### Follow-ups and explained answers

**Is an AI gateway the same as an MCP server?**  
No. A gateway governs model-provider calls. MCP standardizes how hosts connect to tools, resources and prompts.

**Where does prompt injection protection live?**  
Across layers: retrieved content is treated as untrusted in the RAG service; tool authorization occurs at the tool gateway; the AI gateway can enforce size, classification and provider policies.

**Can the gateway cache responses?**  
Yes, only with carefully scoped keys including tenant, permissions, model/configuration and stable content versions. Sensitive or personalized requests may be non-cacheable.

**How should fallback work?**  
Only among providers that meet capability, data residency and policy requirements. Preserve a trace explaining the route and label degraded behavior.

**What is the main operational risk?**  
The gateway becomes a bottleneck or single point of failure. Run it redundantly, keep routing lightweight and measure its own latency and saturation.

### Common mistakes

Calling the gateway “just a reverse proxy”; placing all RAG logic inside it; fallback to an unapproved provider; logging raw sensitive prompts; unlimited retries; no tenant quotas; hiding provider/model version; confusing MCP, LangGraph and gateway roles.

### Exercise

Add two fake model providers. Primary fails every fifth request; fallback is slower and cannot process restricted data.

**Expected:** public/internal calls use the fallback within deadline; restricted calls return a clear controlled error rather than leak data; every routing decision records provider, reason, latency, tokens and cost. No raw sensitive prompt appears in logs.

## Study plan

1. Build the asynchronous ingestion endpoint.
2. Measure chunk choices against known questions.
3. Load test query and ingestion separately.
4. Add the gateway and inject failures.
5. Practise each beginner answer in 60–90 seconds.
6. Add senior details only after interpreting the measurements.

Readiness remains **Untested**.
