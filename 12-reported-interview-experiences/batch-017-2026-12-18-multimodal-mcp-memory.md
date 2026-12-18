# Batch 017 — Multimodal RAG, MCP boundaries and private agent memory

**Collected:** 18 December 2026. **Readiness:** Untested.

## Evidence note

This batch adds two independent, first-person candidate reports that were not in the index:

1. **Anonymous four-year AI Engineer candidate:** [Reddit — “Interview exp: AI Engineer (2–6 YOE)”](https://www.reddit.com/r/developersIndia/comments/1u85pev/interview_exp_ai_engineer_26_yoe_my_yoe4_years/), posted 17 June 2026. The author reports a system-design interview at an unnamed product-and-services company. Questions included visual financial-document RAG, retrieval routing and tenant isolation, and memory/PII design for a local model. Question 1 and Question 3 below closely paraphrase the reported prompts.
2. **Anonymous Mastercard SWE-1 candidate:** [LeetCode — “Mastercard AI Engineer Interview Experience”](https://leetcode.com/discuss/post/8539984/), posted 25 September 2026 and updated 26 September. The author reports an online assessment, three interview rounds and an HR round for an AI Engineer role in Pune. The GenAI deep dive spent roughly 30 minutes on RAG and MCP, including MCP Host, Client, Server, tools/resources and component communication. Question 2 below normalizes that reported topic coverage; exact interviewer wording was not supplied.

These are newly discovered older reports, not claims that the questions were asked this week. Several recent commercial “interview experience” posts explicitly described themselves as preparation material or secondhand candidate reports; they were excluded from the independent count.

## Dependency order

1. [GenAI concept foundations](../00-genai-concept-foundations.md)
2. [Multimodal document RAG foundations](../08-multimodal-document-rag-foundations.md)
3. [Enterprise RAG isolation and federation](../04-enterprise-rag-isolation-federation.md)
4. [Agent approval and MCP transport boundaries](../05-agent-approval-and-mcp-transport.md)
5. [Agent loops and repeatability](../01-agent-loops-and-repeatability.md)
6. [Enterprise Document Intelligence Assistant](../PROJECT_ENTERPRISE_DOCUMENT_ASSISTANT.md)

---

## 1. Design RAG for 200-page financial PDFs containing text, scans, tables and charts. How would you answer a value that exists only in a chart?

**Source wording:** close paraphrase of the anonymous four-year candidate's reported question.  
**Roadmap:** Stage 3 extension. **Priority:** P1.

### What problem does this solve?

Text-only RAG cannot find information that exists only as pixels or visual relationships. A chart's date label, series color and point position together encode the answer.

### Prerequisites from first principles

- **OCR** reads characters from an image.
- A **layout parser** identifies text blocks, tables and figures.
- A **vision-language model (VLM)** interprets an image using both visual and language patterns.
- **Provenance** records where an extracted fact came from: file, page and image region.

OCR may read “11 Jan” and axis labels but not reliably infer the correct line value. A VLM can interpret the chart, but its numeric output must be verified or marked uncertain.

**MuleSoft analogy:** a document contains several payload types. Route text, tables and charts to specialized processors, then normalize their outputs into a canonical record with source metadata.

See [multimodal document RAG foundations](../08-multimodal-document-rag-foundations.md).

### Project placement and data flow

```text
PDF upload
 -> page classifier
 -> native text / OCR / table parser / VLM chart extractor
 -> typed records with page + region
 -> modality-aware indexes
 -> query router
 -> retrieve record + original crop
 -> verify value
 -> cited answer or abstention
```

### Annotated pseudocode

```python
class Evidence(BaseModel):
    modality: Literal["text", "table", "chart"]
    content: str
    page: int
    region_id: str
    confidence: float

async def ingest_page(page):
    kind = detect_page_content(page)

    if kind == "native_text":
        return extract_native_text(page)
    if kind == "scan":
        return await ocr_client.extract(page.image)
    if kind == "table":
        return await table_parser.extract(page)
    if kind == "chart":
        # Structured output makes values checkable.
        return await vlm.extract_chart(page.image, schema=ChartExtraction)

async def answer_chart_value(query, principal):
    candidates = await chart_index.search(
        query,
        tenant_id=principal.tenant_id,
    )
    verified = await verify_against_crop(query, candidates[:3])
    if not verified or verified.confidence < 0.85:
        return {"status": "insufficient_evidence"}
    return {
        "answer": verified.value,
        "page": verified.page,
        "region": verified.region_id,
    }
```

**Expected input:** “What was Series A's price on 11 January?”  
**Expected output:** numeric value, unit, document/page/region citation and extraction confidence, or an explicit abstention.

### Why this approach?

Routing avoids paying VLM cost for normal text. Typed extraction supports numeric validation. Original page crops preserve auditability. Authorization is applied before searching any derived text or image.

### Alternatives and trade-offs

- OCR only is cheaper but misses visual relationships.
- VLM on every page is simple but slow, costly and harder to validate.
- Image embeddings help locate charts but do not reliably extract exact values.
- Typed chart records support exact lookup but require schemas and reprocessing when extraction improves.
- Human review gives strong accuracy for critical documents but reduces automation.

### Beginner-friendly interview answer

“I first classify each page. Native text goes to a PDF parser, scans to OCR, tables to a structure-preserving parser and charts to a VLM with structured output. Every extracted item keeps document, page and region provenance. A chart-value question searches typed chart records, verifies the candidate against the original crop and returns a cited value only above a confidence threshold.”

### Senior-level answer

“I use a modality router and versioned extraction pipeline. Chart/table outputs are schema-constrained, units and axes are normalized, and low-confidence values enter a review or abstention path. Text, visual descriptions and typed facts have separate retrieval/evaluation slices. Authorization precedes retrieval and applies to derived artifacts. I measure per-modality extraction accuracy, numeric tolerance, citation correctness, recall, p95 latency and cost.”

### Follow-ups and explained answers

**Why not convert every page to text with OCR?**  
OCR recognizes characters, but charts encode values through position, color and geometry. Flattening them loses relationships.

**How do you evaluate chart answers?**  
Use human-labeled chart points, exact or tolerance-based numeric comparison, correct series/date/unit and correct page-region citation.

**What if two charts contain the same date?**  
Use metadata filters, document title, chart title, series name and surrounding text. If ambiguity remains, ask a clarification question.

**How do you handle a VLM hallucinating a number?**  
Require structured output, verify against the image/crop, use confidence and range checks, and abstain or request review for critical values.

### Common mistakes

Embedding the whole PDF as text; losing page/region metadata; treating OCR as chart understanding; returning a precise value from a blurry graph; sending all 200 pages to the model; indexing sensitive images without tenant filters.

### Practical exercise

Create ten pages containing native text, scans, tables and line charts. Ask 20 questions, including four absent answers.

**Expected result:** every answer has page/region provenance; absent cases abstain; chart values meet the chosen tolerance; no cross-tenant retrieval; report accuracy and cost separately by modality.

---

## 2. Explain MCP Host, Client, Server, Tools and Resources, and show where each fits in an agent application

**Source wording:** normalized from the Mastercard candidate's reported MCP architecture topics.  
**Roadmap:** Stage 6. **Priority:** P1.

### What problem does this solve?

Without a common protocol, every agent framework needs custom code for every tool or data source. MCP standardizes discovery and exchange between an AI application and capability providers.

### Prerequisites from first principles

- **Host:** the user-facing AI application controlling the overall session, permissions and model.
- **Client:** the protocol connection inside the host for one MCP server.
- **Server:** a process/service exposing capabilities through MCP.
- **Tool:** an action the model may request, such as creating a ticket.
- **Resource:** readable context identified by a URI, such as a policy document.
- **Prompt:** a reusable prompt template exposed by the server.

MCP describes communication. It does not replace business authorization or workflow state.

**MuleSoft analogy:** the host resembles a consuming Process API/application; the client is its connector/session; the server resembles a capability API. Tools are operations, while resources resemble addressable read-only data. Kong/OAuth policies still enforce who may do what.

Read [agent approval and MCP transport boundaries](../05-agent-approval-and-mcp-transport.md).

### Project placement and data flow

```text
FastAPI/LangGraph host
 -> MCP client connection
 -> document MCP server
    -> resource: policy://documents/{id}
    -> tool: search_policies(query)
 -> ticket MCP server
    -> tool: create_ticket(...)
```

The host authenticates the user, filters which servers/tools are available and requires approval for risky actions.

### Annotated pseudocode

```python
@server.tool()
async def search_policies(query: str, auth: AuthContext):
    # Authorization remains deterministic.
    return await repository.search(
        query=query,
        tenant_id=auth.tenant_id,
        allowed_groups=auth.groups,
    )

@server.resource("policy://documents/{document_id}")
async def read_policy(document_id: str, auth: AuthContext):
    require_document_access(auth, document_id)
    return await repository.fetch(document_id)

async def host_run(question, principal):
    tools = policy.allowed_tools(principal)
    decision = await agent.choose(question, tools)
    if decision.tool == "create_ticket":
        await require_human_approval(decision, principal)
    return await mcp_client.call_tool(decision.tool, decision.args)
```

### Why this approach?

The server owns domain-specific access and operations. The host owns user experience, model orchestration and approval. This separation allows different hosts to reuse the same capabilities without copying integration code.

### Alternatives and trade-offs

- Direct Python functions are simplest inside one application.
- REST/OpenAPI is mature for fixed service integration.
- MCP adds AI-oriented discovery and typed capabilities but introduces protocol lifecycle and security work.
- Tools provide actions; exposing read-only data as tools can blur permissions and intent.
- Local stdio is easy for one host; Streamable HTTP supports remote/shared servers but needs authentication and network operations.

### Beginner-friendly interview answer

“The MCP host is the AI application. It creates a client connection to each MCP server. Servers expose tools for actions and resources for readable context. The model may suggest a tool call, but deterministic code authenticates the user, authorizes the operation and requests human approval for risky actions. MCP standardizes the connection; LangGraph still controls workflow state.”

### Senior-level answer

“I define a trust boundary per server and bind verified workload/user identity to every call. Capability discovery is allow-listed by tenant and role. Tool schemas are narrow, idempotency keys protect writes, approvals cover high-impact actions and audit logs record request, policy decision and outcome. Resources preserve provenance and access checks. Transport choice follows locality, tenancy and scaling requirements.”

### Follow-ups and explained answers

**Is MCP a replacement for REST?**  
No. MCP can wrap REST, databases or local functions and present them consistently to AI hosts. Existing service APIs may remain the system of record.

**Who decides to call a tool?**  
The model can propose it, while host policy validates availability, arguments, authorization and approval before execution.

**Tool versus resource?**  
A tool performs an operation or computation. A resource exposes addressable context. Treating every read as a tool is possible but loses useful semantic distinction.

**MCP versus LangGraph?**  
MCP connects capabilities. LangGraph represents workflow state, transitions, retries and pauses.

### Common mistakes

Calling the server “the agent”; trusting model-generated identity; exposing every tool to every user; no idempotency for writes; confusing resources with vector search; assuming MCP supplies authorization; placing secrets in tool descriptions.

### Practical exercise

Build one local MCP server exposing a policy resource, a search tool and a ticket-creation tool. Connect it to the FastAPI host.

**Expected result:** authorized users can read/search; unauthorized document reads fail; ticket creation pauses for approval; duplicate calls with one idempotency key create one ticket; audit logs contain no document body.

---

## 3. Design memory and PII protection for a small local, on-premises assistant

**Source wording:** close paraphrase of the anonymous four-year candidate's reported question about state, memory, context/prompt compression and PII masking for a local model.  
**Roadmap:** Stages 5 and 7. **Priority:** P1.

### What problem does this solve?

A model API is normally stateless: each call knows only the input sent with that call. An assistant appears to remember because the application stores and selects earlier information. Sending the entire conversation forever exceeds context limits and leaks unnecessary personal data.

### Prerequisites from first principles

- **Short-term state:** facts needed for the current workflow, such as selected document and pending approval.
- **Long-term memory:** durable user preferences or past facts retained under policy.
- **Conversation summary:** compressed history used to reduce tokens.
- **PII:** information identifying a person, such as account number, phone or Aadhaar number.
- **Tokenization/pseudonymization:** replace a sensitive value with a stable placeholder and keep the mapping in a protected vault.

**MuleSoft analogy:** the model is a stateless downstream API. The orchestration layer owns correlation state. Sensitive fields are masked or tokenized before leaving trusted processing, and only authorized flows can rehydrate them.

### Project placement and data flow

```text
user message
 -> authenticate
 -> detect/classify PII
 -> tokenize sensitive fields
 -> load scoped workflow state + approved memories
 -> retrieve documents
 -> construct bounded prompt
 -> local model
 -> validate output and restore permitted values
 -> persist minimal state with retention
```

### Annotated pseudocode

```python
class AgentState(BaseModel):
    conversation_id: str
    tenant_id: str
    summary: str
    pending_action: dict | None
    retrieved_chunk_ids: list[str]

async def prepare_prompt(message, principal, state):
    redacted, pii_map = pii_vault.tokenize(
        message,
        tenant_id=principal.tenant_id,
    )
    memories = await memory.search(
        redacted,
        tenant_id=principal.tenant_id,
        user_id=principal.user_id,
        limit=4,
    )
    prompt = budget_context(
        instructions=SYSTEM_RULES,
        state=state.summary,
        memories=memories,
        message=redacted,
        max_tokens=5000,
    )
    return prompt, pii_map
```

Store workflow state in a database/checkpointer, not only in the prompt. Never use user-provided tenant IDs for memory filters.

### Why this approach?

It separates durable control state from model context. Only relevant, authorized memory enters the prompt. Tokenization reduces exposure while allowing controlled restoration. Retention and deletion become manageable.

### Alternatives and trade-offs

- Full history preserves detail but costs tokens and expands exposure.
- Summaries are compact but may omit or distort facts.
- Vector memory retrieves relevant history but can surface stale or wrong-user data.
- Local models improve data control but still require access control, logging discipline and model-serving security.
- Irreversible masking is safest for analytics; reversible tokenization is necessary when the workflow must use the original value.

### Beginner-friendly interview answer

“The LLM is stateless; my application owns memory. I keep workflow state in a database, summarize older conversation turns and retrieve only a few authorized memories. Before building the prompt, I detect and tokenize PII. Tenant and user scope come from verified identity, and memories have retention, correction and deletion rules. The local model receives only the minimum context needed.”

### Senior-level answer

“I separate operational state, episodic history and durable profile memory, each with a schema, owner, purpose and retention policy. Retrieval is tenant/user filtered before vector search, followed by relevance and freshness checks. PII classification drives irreversible redaction or vault-backed tokenization. Prompt budgets prioritize system policy, current state and evidence. Audit logs record memory IDs rather than raw content, and tests cover cross-tenant leakage, stale memory and deletion propagation.”

### Follow-ups and explained answers

**Why not store everything in a vector database?**  
Vectors are an index, not the system of record. They complicate exact updates, deletion, authorization and explaining which version was used.

**Summary versus prompt compression?**  
A summary rewrites history into a shorter representation. Prompt compression removes or condenses less useful tokens from a specific prompt. Both can lose information and need tests.

**Does on-prem deployment remove privacy risk?**  
No. It changes the boundary but does not prevent unauthorized employees, logs, backups, wrong-user retrieval or excessive retention.

**How do you prevent one user's memory reaching another?**  
Derive tenant/user scope from verified identity, enforce it in the data query before similarity search, and run adversarial cross-tenant tests.

### Common mistakes

Calling the model stateful; storing full prompts indefinitely; client-controlled tenant IDs; placing PII in traces; no deletion flow; using conversation summaries as authoritative facts; retrieving memories without freshness or ownership checks.

### Practical exercise

Create two tenants and three users, each with five memories containing synthetic PII. Test 30 queries, including cross-tenant attempts and deletion.

**Expected result:** zero cross-user retrieval; raw PII absent from prompts/logs; deleted memory disappears from source and index; summary stays within token budget; workflow resumes correctly from database state.

## Study order

1. Complete the ten-page multimodal ingestion lab.
2. Build the small MCP server and approval path.
3. Add scoped state, PII tokenization and deletion tests.
4. Practise each beginner answer in 60–90 seconds.
5. Add senior details only after you can explain the project data flow without framework jargon.

Readiness remains **Untested**.
