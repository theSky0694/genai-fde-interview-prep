# Batch 018 — Extract facts and summarize long calls without inventing details

**Collected:** 25 December 2026 · **Readiness:** Untested.

**Evidence:** [Anonymous candidate on r/developersIndia](https://www.reddit.com/r/developersIndia/comments/1ya9zoa/just_gave_an_interview_for_aiml_engineer_at_tiger/), posted **1 December 2026**, reports an AI/ML Engineer interview at Tiger Analytics. This is an older, newly added firsthand account for an adjacent AI engineering role. The prompts below paraphrase two questions listed by the candidate; the exact interview wording and location are unknown. Count the account once. The generic prompt/RAG/training choice question was skipped because it overlaps Batch 008.

**Learning order:** [GenAI foundations](../00-genai-concept-foundations.md) → [context and grounding](../03-context-quality-and-grounding.md) → extract supported facts below → summarize them → score with the [golden-set lesson](../07-query-understanding-golden-set-evaluation.md). Both drills extend the [Enterprise Document Intelligence Assistant](../PROJECT_ENTERPRISE_DOCUMENT_ASSISTANT.md) using the same synthetic transcript.

## 1. How would you extract names, dates, and amounts from a noisy call transcript?

**Roadmap:** Stages 2–3, applied in Stage 4. **Tests:** structured extraction, validation and uncertainty handling.

Speech-to-text turns audio into words. It can confuse “fifteen” and “fifty.” Structured extraction turns those words into fields with known types, like a DataWeave transform from partner CSV to canonical JSON. A model can propose those fields, but valid JSON does not mean the content is correct. Keep the timestamps, exact supporting text and speaker; distinguish what someone said from what the business verified.

**Project:** FastAPI receives a synthetic transcript with numbered speaker turns. The extraction step runs before any records are indexed for retrieval. Store an explicit unknown for disputed values and keep source references in the same access scope as the original transcript.

```python
# Pseudocode: schema returns field, raw text, turn ID, and proposed value.
turns = {1: "Agent: Case opened on 12 Nov 2026.",
         2: "Caller: It was fifteen or fifty rupees; I'm not sure."}
facts = {}
for field in ("name", "opened_on", "amount"):
    candidate = extract_typed(field, turns)
    if not candidate or candidate.quote not in turns.get(candidate.turn_id, ""):
        facts[field] = {"status": "unknown"}
    else:
        # Validate the field's meaning too: a quote can exist but be ambiguous.
        facts[field] = normalize_or_flag(candidate, turns)
# Expected: opened_on = 2026-11-12 with turn 1;
# name = unknown; amount = ambiguous with turn 2.
```

Start with rules for clearly formatted dates and amounts, then use a model for varied language. Rules are fast and reproducible but miss paraphrases. Model extraction handles freer text but can guess; human review or audio replay adds cost and is appropriate when a wrong value matters.

**Beginner answer:** “I extract into a schema and keep a link to the exact words. I normalize clear dates and amounts. If the transcript is unclear, I mark the field uncertain and ask for review.”

**Senior answer:** “I retain immutable timestamped source turns, validate typed outputs and evidence alignment, separate raw from normalized values, and route contradictions to review. I measure per-field precision and recall plus how often the system wrongly fills uncertain fields, using examples grouped by call so near duplicates do not leak into evaluation.”

**Follow-ups:** *Why might exact quote matching still fail?* The quote may refer to a different payment or merely repeat a claim. Check the speaker, event and surrounding turns. *What if there is no audio?* Return uncertainty with the transcript span; do not treat another model's guess as verification.

**Common mistakes:** inferring a missing currency, normalizing ambiguous dates without a locale, overwriting the raw transcript, treating a proposed amount as a settled transaction.

**Exercise:** Use 12 fixtures: four clear amounts, four ambiguous amounts, four missing amounts. Expected: four correctly normalized amounts with source turns, four ambiguous, four unknown, and zero guessed values.

## 2. How would you summarize a long call while keeping the facts correct?

**Roadmap:** Stages 3–4, then Stage 5 for orchestration. **Tests:** evidence selection, handling corrections and checking factual support.

A context window is the maximum text a model can process at once, measured in small text units called tokens. If a call is too long, split it by speaker turns. Summaries of each segment can omit or contradict one another. Instead, extract short evidence records and merge the records before writing the summary. Think of a MuleSoft scatter-gather that reconciles each downstream response by event ID before building a final payload.

**Project:** In the same FastAPI assistant, add a summary branch. Use Python for the initial pipeline; in LangGraph, extraction, reconciliation and final checking can be separate steps that pass along the evidence list. Full-call summaries must process every segment; a narrow question can use retrieval, which searches relevant parts without reading everything.

```python
# Pseudocode: every event retains turn IDs, speaker and status.
events = [event for part in split_on_turns(transcript)
          for event in extract_events(part)]
ledger = reconcile_by_event(events)  # retain contradictions and corrections
draft = write_summary_with_cited_claims(ledger)
return {"claims": [c for c in draft if evidence_supports(c, ledger)],
        "unresolved": unresolved_events(ledger)}
# “Refund requested” and “refund approved” are distinct states.
# If turn 19 explicitly corrects the amount in turn 2, cite the correction.
```

A single model call is simpler for short transcripts. Summarizing segments then merging prose uses less context, but dropped facts can be hard to trace. An evidence ledger costs extra processing and makes chronology and corrections inspectable. For important fields, check amounts, dates and status by deterministic rules or human review where appropriate; another model's judgment is not proof.

**Beginner answer:** “I split a long call at speaker boundaries, preserve key facts with references, reconcile corrections, then write a summary from those facts. Unresolved facts stay unresolved.”

**Senior answer:** “I evaluate extraction coverage separately from summary faithfulness. I merge by event and speaker with explicit status transitions, validate high-impact fields against labeled source turns, and measure missing required events, unsupported claims, latency and cost on the same held-out calls.”

**Follow-ups:** *Is the latest statement always authoritative?* No. Only use it as a correction when both statements refer to the same event and the source supports the correction. *Can I retrieve the top five passages for a full summary?* That may omit commitments or corrections; use it for targeted questions, with coverage tests.

**Common mistakes:** dropping end-of-call corrections, treating planned actions as completed, assuming a citation proves a claim, measuring fluency alone.

**Exercise:** Compare plain summaries of segments with an evidence ledger on six synthetic calls, each with three required events, including a late correction or an unresolved claim. Count supported required events out of 18 and unsupported claims. Target: at least 16/18 required events, all six corrections or uncertainties handled, and zero invented amounts or completion claims.
