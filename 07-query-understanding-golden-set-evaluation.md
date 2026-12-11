# Query Understanding and Golden-Set Evaluation

This lesson supports the [Enterprise Document Intelligence Assistant](PROJECT_ENTERPRISE_DOCUMENT_ASSISTANT.md). It assumes [GenAI concept foundations](00-genai-concept-foundations.md) and [RAG ranking, freshness and resilience](02-rag-ranking-freshness-resilience.md).

## 1. Why retrieval sometimes needs a better question

A retriever searches using the text it receives. A broad request such as “compare our budgets” hides several decisions:

- which years;
- which business unit;
- actual spending or approved budget;
- currency and version;
- whether the user wants totals or line-item explanations.

An LLM can help with **query understanding**, but it must not silently invent missing business facts.

### Three safe outcomes

1. **Proceed:** the request is complete enough.
2. **Decompose:** split a complete multi-part request into smaller searches.
3. **Clarify:** ask the user for a missing fact that changes the answer.

**MuleSoft analogy:** an orchestration flow can fan out a complete request into several system calls. If a mandatory business key is absent, the API returns a validation question or error; it does not guess the account.

## 2. Query decomposition

Decomposition turns one complex question into focused searches.

Example:

```text
User: Compare the approved travel budget for 2025 and 2026.

Subquery 1: approved travel budget 2025
Subquery 2: approved travel budget 2026
Synthesis rule: compare values only when currency and business unit match
```

The two searches can run concurrently. The final answer must cite evidence for both years.

## 3. Clarification

Clarification is appropriate when multiple interpretations would produce materially different answers.

```python
from pydantic import BaseModel
from typing import Literal

class QueryPlan(BaseModel):
    action: Literal["search", "clarify"]
    subqueries: list[str] = []
    clarification: str | None = None
    reason: str

def validate_plan(plan: QueryPlan) -> QueryPlan:
    if plan.action == "clarify" and not plan.clarification:
        raise ValueError("clarification text is required")
    if plan.action == "search" and not plan.subqueries:
        raise ValueError("at least one subquery is required")
    return plan
```

The model produces structured output; Python validates it. Authorization and permitted data sources remain deterministic.

## 4. Running project flow

```text
POST /ask
 -> authenticate user
 -> plan query
 -> clarify OR run bounded subqueries concurrently
 -> fuse and rerank evidence
 -> generate answer with per-claim citations
 -> record evaluation trace
```

Store the original question, plan, subqueries, retrieved chunk IDs, citations, latency and token usage. These traces make failures diagnosable.

## 5. A golden set

A **golden set** is a small, reviewed collection of representative inputs and expected evidence or behavior. It is not necessarily one exact answer string.

One case can contain:

```json
{
  "question": "Compare the approved travel budget for 2025 and 2026",
  "expected_action": "search",
  "required_sources": ["budget-2025.pdf", "budget-2026.pdf"],
  "required_facts": ["2025 amount", "2026 amount"],
  "forbidden_claims": ["unapproved forecast"],
  "max_latency_ms": 5000,
  "max_input_tokens": 6000
}
```

Include normal, ambiguous, authorization, stale-data and failure cases. Keep a held-out set so prompt tuning does not merely memorize development examples.

## 6. Evaluate stages separately

| Stage | Useful measurement | Question answered |
|---|---|---|
| Planner | clarification/decomposition accuracy | Did the system choose the right next step? |
| Retriever | recall@k | Did it find required evidence? |
| Reranker | precision@k or MRR | Did useful evidence move upward? |
| Generator | grounded claim rate | Are answer claims supported? |
| System | success, latency, tokens, cost | Is the complete service useful and affordable? |

An LLM judge may score open-ended answers, but combine it with deterministic checks and periodically compare it with human labels.

## 7. Quality versus cost

Compare configurations on the same golden set:

```python
score = grounded_success_rate
cost_per_success = total_cost / max(successful_cases, 1)
```

Do not choose the cheapest request if it fails more often and needs retries. A useful decision table reports quality, p95 latency, tokens, monetary cost and failure categories together.

## 8. Trade-offs

- **Always clarify:** safe, but creates user friction.
- **Never clarify:** fast, but guesses missing facts.
- **LLM planner:** flexible, but variable and adds cost.
- **Rule-based planner:** predictable, but limited to known patterns.
- **Parallel subqueries:** lower latency, but higher concurrency and provider pressure.
- **LLM judge:** scalable for nuanced outputs, but can be biased and inconsistent.
- **Human review:** strongest reference, but slower and expensive.

A practical system combines rules for mandatory business fields, an LLM for semantic planning, and Python validation around both.

## 9. Practice lab

Create 20 cases:

- five complete single-search questions;
- five complete comparison questions;
- five ambiguous questions requiring clarification;
- five authorization or missing-evidence cases.

Measure plan accuracy, required-source recall@5, grounded success, p95 latency and cost per successful answer.

**Expected result:** at least 18/20 correct plan decisions, no answer before required clarification, no cross-tenant evidence, and a comparison table for two model/retrieval configurations.
