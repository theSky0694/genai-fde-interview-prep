# Batch 016 — Query understanding, golden sets and async boundaries

**Collected:** 11 December 2026. **Readiness:** Untested.

## Evidence note

This batch adds two independent first-person sources:

1. **Current anonymous senior/principal candidate report:** a commenter on [Reddit — “Failed in Gen AI today feeling demotivated”](https://www.reddit.com/r/cscareerquestions/comments/1ydnb85/failed_in_gen_ai_today_feeling_demotivated/) stated that they were interviewing for senior/principal GenAI roles, had completed 15 interviews across 10 companies, and described the production examples interviewers responded to. Posted 5 December 2026. Company names and exact interviewer wording were not reported. The first two questions below are transparent interview drills derived from the candidate's reported discussion themes, not verbatim questions.
2. **Newly discovered older candidate report:** [Vigneshwaran Ravichandran — Gen AI Engineer Interview Experience](https://www.linkedin.com/posts/vigneshwaran-ravichandran-332b3a20b_genai-aiengineer-python-activity-7506372887054868480-WkXM). The author says he personally attended a GenAI/Python technical interview at an unnamed MNC. LinkedIn exposed a relative date rather than a reliable exact calendar date in the accessible result. Question 3 preserves the reported wording.

The commercial LinkedIn posts found this week that said “as reported by a candidate” or promoted interview bundles were not counted as independent firsthand experiences.

## Dependency order

1. [GenAI concept foundations](../00-genai-concept-foundations.md)
2. [RAG ranking, freshness and resilience](../02-rag-ranking-freshness-resilience.md)
3. [Query understanding and golden-set evaluation](../07-query-understanding-golden-set-evaluation.md)
4. [Agent loops and repeatability](../01-agent-loops-and-repeatability.md)
5. [Enterprise Document Intelligence Assistant](../PROJECT_ENTERPRISE_DOCUMENT_ASSISTANT.md)

---

## 1. How would you make RAG handle a broad comparison question instead of performing one weak search?

**Source wording:** normalized from the Reddit candidate's reported example: a RAG implementation that compares budgets for 2025 and 2026 by using an LLM preprocessor to break the request into multiple queries, plus clarification when the question is too broad.  
**Roadmap:** Stages 3 and 5. **Priority:** P0.

### What problem does this solve?

A retriever usually performs one search for the text it receives. “Compare our budgets” is incomplete. Even “compare 2025 and 2026 budgets” contains two evidence needs. One vague search may retrieve only one year or mix approved budgets with forecasts.

### Prerequisites from first principles

**Query decomposition** splits a complete complex request into focused searches. **Clarification** asks the user for a missing business fact. They are different:

- “Compare approved travel budgets for 2025 and 2026” → decompose.
- “Compare our budgets” → clarify which years, unit and budget type.

**MuleSoft analogy:** a Process API can fan out a complete order-status request to multiple System APIs. If the account or date range is missing, it asks for it rather than inventing a value.

See the worked explanation in [query understanding and golden-set evaluation](../07-query-understanding-golden-set-evaluation.md).

### Project placement and data flow

```text
POST /ask
 -> identity and tenant scope
 -> query planner
    -> clarify and pause
    OR
    -> bounded subqueries
 -> parallel retrieval
 -> fuse/rerank evidence
 -> cited comparison
```

### Annotated pseudocode

```python
class QueryPlan(BaseModel):
    action: Literal["clarify", "search"]
    subqueries: list[str] = []
    clarification: str | None = None

async def answer(question: str, principal):
    plan = await planner.structured(question)  # model proposes a typed plan

    if plan.action == "clarify":
        return {
            "status": "needs_clarification",
            "question": plan.clarification
        }

    # Limit fan-out so one request cannot create unlimited calls.
    queries = plan.subqueries[:4]
    results = await asyncio.gather(*[
        retrieve(q, tenant_id=principal.tenant_id)
        for q in queries
    ])
    evidence = reciprocal_rank_fusion(results)
    return await generate_cited_comparison(question, evidence)
```

**Expected input:** “Compare the approved travel budget for 2025 and 2026.”  
**Expected plan:** two year-specific searches.  
**Expected output:** one comparison whose claims cite both source documents.

### Why this approach?

Focused searches raise the chance that each required fact is retrieved. Clarification prevents guessing. Typed output and fan-out limits constrain the model, while tenant scope stays in trusted Python code.

### Alternatives and trade-offs

- One search is cheap but may miss one part.
- Rule-based year extraction is predictable but narrow.
- An LLM planner handles varied language but adds cost and variability.
- Parallel retrieval reduces elapsed time but increases concurrency.
- Automatic assumptions reduce friction but can silently answer the wrong question.

### Beginner-friendly interview answer

“I first decide whether the question is complete. If a required business detail is missing, I ask a clarification question. If it is a complete multi-part request, I split it into focused searches, retrieve them in parallel, combine and rerank the evidence, then generate one cited answer. Python validates the plan and enforces tenant access and a maximum number of subqueries.”

### Senior-level answer

“I treat query understanding as a measured planning stage. Structured output chooses clarify versus bounded decomposition; deterministic policy supplies identity, authorization and mandatory fields. I trace the original query, plan, subqueries and evidence. A golden set measures planning accuracy, required-source recall, grounded success, latency and cost. I add timeouts and partial-result policy so a failed subquery cannot produce an unsupported comparison.”

### Follow-up questions and explained answers

**When should the system clarify instead of search?**  
When plausible interpretations would materially change the answer, authorization scope or source selection. Missing years or business unit are good examples.

**How do you combine multiple result lists?**  
Reciprocal Rank Fusion combines ranks without assuming BM25 and vector scores use the same scale. Reranking can then score the fused candidates against the full question.

**What if one year's document is missing?**  
Return a transparent partial result or “insufficient evidence.” Do not let the model invent the missing value.

**How do you stop query explosion?**  
Cap subqueries, retrieval depth, total tokens, elapsed time and cost. Reject cyclic or duplicate plans.

### Common mistakes

Calling every question “agentic RAG”; silently filling missing fields; allowing unbounded fan-out; trusting a client-supplied tenant ID; losing which citation supports which year; producing a comparison after one retrieval failed.

### Practical exercise

Build 12 cases: four direct questions, four two-year comparisons and four ambiguous requests.

**Expected result:** all ambiguous cases ask for clarification; all comparisons retrieve both required documents; zero uncited numeric claims; no request launches more than four searches.

---

## 2. How would you prove a prompt, model or retrieval change improved quality without ignoring token cost?

**Source wording:** normalized from the same Reddit candidate's report of “golden sets,” human labels versus AI outputs, LLM-as-a-judge, quality versus token cost and latency.  
**Roadmap:** Stages 4 and 7. **Priority:** P0.

### What problem does this solve?

A change can make sample answers look better while harming other questions, raising cost or increasing latency. A repeatable evaluation set turns subjective impressions into comparable evidence.

### Prerequisites from first principles

A **golden set** is a reviewed collection of representative questions with expected sources, facts or behavior. It should include difficult and failure cases, not only happy paths.

A **grounded answer** supports its claims with retrieved evidence. An **LLM judge** is another model asked to grade an output against a rubric. It is useful at scale, but it is still a model and must be checked against human ratings.

**MuleSoft analogy:** this is a regression suite plus non-functional tests. A mapping change must pass business assertions, load targets and error cases, not merely return HTTP 200.

### Project placement and data flow

```text
versioned evaluation cases
 -> run baseline configuration
 -> run candidate configuration
 -> deterministic retrieval/citation checks
 -> blinded LLM rubric
 -> sampled human review
 -> quality, latency and cost report
 -> accept or reject
```

### Annotated pseudocode

```python
@dataclass
class EvalCase:
    question: str
    required_doc_ids: set[str]
    required_facts: set[str]
    max_cost: float

async def evaluate(config, cases):
    rows = []
    for case in cases:
        result = await run_assistant(case.question, config=config)
        rows.append({
            "retrieval_hit": case.required_doc_ids <= set(result.doc_ids),
            "grounded": claims_supported(result.answer, result.evidence),
            "latency_ms": result.latency_ms,
            "input_tokens": result.input_tokens,
            "cost": result.cost,
        })
    return summarize(rows)
```

**Expected result:** a table comparing baseline and candidate on the same cases, including failure categories.

### Why this approach?

Retrieval checks identify whether evidence was found; groundedness checks generation; latency and cost expose operational impact. Separating stages shows where a change helped or hurt.

### Alternatives and trade-offs

- Exact string matching is deterministic but too rigid for good paraphrases.
- Human review is trustworthy but expensive and slow.
- LLM judging scales but can favor certain styles or models.
- Production feedback is realistic but delayed and confounded.
- A tiny set is fast but misses variety; a large set costs more to maintain.

### Beginner-friendly interview answer

“I keep a versioned set of representative questions with expected sources and facts. I run the old and new configurations on the same cases, measure retrieval hits, grounded answers, latency, tokens and cost, then review failures. I can use an LLM judge for scale, but I calibrate it against human labels. I deploy only when quality improves within an agreed cost and latency budget.”

### Senior-level answer

“I separate development and held-out evaluation sets, stratify by intent, tenant, ambiguity and failure type, and preserve configuration and corpus versions. Deterministic source/claim checks are combined with a blinded rubric judge and sampled human adjudication. I report confidence intervals, cost per successful answer and regression slices. Online rollout uses shadow or canary traffic with rollback thresholds.”

### Follow-up questions and explained answers

**What belongs in the golden set?**  
Frequent tasks, expensive mistakes, ambiguous questions, stale documents, authorization cases, unavailable dependencies and known historical failures.

**Why not use only answer accuracy?**  
A correct-looking answer can come from wrong evidence, leak another tenant's data or cost ten times more. Stage and system measurements catch these failures.

**How do you validate an LLM judge?**  
Have humans independently score a sample, compare agreement, refine the rubric and recheck whenever the judge model changes.

**Which configuration wins if quality rises 1% and cost doubles?**  
There is no universal answer. Use the business value and error severity, then compare cost per successful task and the specific cases improved.

### Common mistakes

Changing the test set after seeing failures; using only easy questions; one exact expected answer; no corpus/model version; letting the evaluated model judge itself without calibration; averaging away authorization failures; reporting cost per call instead of per successful task.

### Practical exercise

Create 20 cases and compare top-k 4 versus top-k 10 with and without reranking.

**Expected result:** a report with required-source recall, grounded success, p95 latency, tokens and cost per success. Select a configuration using an explicit threshold, not intuition.

---

## 3. When would you use asynchronous programming, and when would you not use it?

**Source wording:** reported directly in Vigneshwaran Ravichandran's GenAI/Python interview account.  
**Roadmap:** Stage 1B, applied through Stages 3–5. **Priority:** P0.

### What problem does this solve?

A RAG request may wait for vector search, databases and model APIs. During those waits, a synchronous server thread can sit idle. Python async lets one worker serve other requests while awaiting I/O. It does not make CPU-heavy work inherently faster.

### Prerequisites from first principles

A **coroutine** is a function declared with `async def`. `await` pauses that coroutine until an I/O operation completes and lets the event loop run other work.

- **I/O-bound:** waiting for network, database or disk.
- **CPU-bound:** parsing a huge PDF, local embedding inference or heavy numerical work.

**MuleSoft analogy:** non-blocking connectors let runtime threads handle other events while waiting downstream. A CPU-heavy DataWeave transformation still consumes compute and may need separate capacity.

### Project placement and data flow

Use async in the FastAPI query path for independent network calls. Move CPU-heavy document parsing or local model inference to worker processes or a job queue.

```python
@app.post("/ask")
async def ask(req: AskRequest, principal=Depends(current_principal)):
    # Independent I/O calls can overlap.
    vector_task = vector_search(req.question, principal.tenant_id)
    keyword_task = bm25_search(req.question, principal.tenant_id)

    vector_hits, keyword_hits = await asyncio.gather(
        vector_task,
        keyword_task,
    )
    evidence = reciprocal_rank_fusion([vector_hits, keyword_hits])
    return await llm_answer(req.question, evidence)  # network I/O
```

Add timeouts and bounded concurrency:

```python
provider_slots = asyncio.Semaphore(20)

async def llm_answer(question, evidence):
    async with provider_slots:
        async with asyncio.timeout(8):
            return await model_client.generate(question, evidence)
```

### Why this approach?

Hybrid retrieval calls are independent I/O, so overlapping them reduces elapsed time. The semaphore protects provider quotas; the timeout prevents requests waiting indefinitely.

### Alternatives and trade-offs

- Synchronous code is simpler and appropriate for small scripts or sync-only libraries.
- Async improves I/O concurrency but adds cancellation, timeout and resource-lifecycle complexity.
- Threads can wrap blocking I/O libraries but have scheduling and pool limits.
- Processes suit CPU-heavy work but add serialization and deployment overhead.
- A task queue is best for long ingestion jobs but introduces eventual completion and operations.

### Beginner-friendly interview answer

“I use async when the service spends time waiting for independent network or database operations, such as vector search, keyword search and an LLM API. While one call waits, FastAPI can handle other work. I do not expect async to speed up CPU-heavy parsing or local inference; I move those to worker processes or a queue. I also use timeouts, connection pools and concurrency limits.”

### Senior-level answer

“I profile before converting code. The FastAPI boundary remains async end to end with non-blocking clients, propagated deadlines, bounded gather and cancellation-safe cleanup. Provider and database concurrency are limited separately. CPU-bound parsing and inference run in process workers; durable ingestion uses a queue with idempotency. Load tests verify throughput, event-loop lag, pool saturation, p95 latency and error behavior.”

### Follow-up questions and explained answers

**What happens if an async endpoint calls a blocking SDK?**  
It blocks the event loop and delays unrelated requests. Use an async client, run the call in a bounded thread pool, or isolate it in a worker.

**Should every retrieval call run in parallel?**  
Only independent calls. A reranker depends on retrieval results, so it must wait. Parallelism also needs quotas and a total deadline.

**Does the GIL make async useless?**  
No. The GIL matters mainly for Python bytecode executing on CPU. Async is valuable because it overlaps waiting, not because it executes CPU code in parallel.

**Why use a queue for ingestion?**  
Large parsing and embedding jobs outlive HTTP timeouts and need retries, status and idempotency. A durable queue provides those controls.

### Common mistakes

Adding `async` while using blocking libraries; unbounded `gather`; no timeouts; sharing unsafe clients; performing CPU-heavy parsing on the event loop; confusing concurrency with parallel CPU execution; ignoring provider quotas.

### Practical exercise

Add artificial 200 ms delays to vector and keyword search. Compare sequential calls with `asyncio.gather` over 100 requests, with a provider semaphore of 20.

**Expected result:** combined retrieval approaches roughly 200–250 ms rather than 400 ms under light load; concurrency never exceeds 20; timed-out tasks are cancelled and logged.

## Study order

1. Implement the planner with clarify versus search.
2. Create the 20-case golden set before tuning.
3. Add async hybrid retrieval with timeouts and limits.
4. Run the exercises and keep the result table.
5. Practise each beginner answer in 60–90 seconds, then add senior details.

Readiness remains **Untested**.
