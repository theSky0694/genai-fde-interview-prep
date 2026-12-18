# Multimodal Document RAG Foundations

This lesson extends the [Enterprise Document Intelligence Assistant](PROJECT_ENTERPRISE_DOCUMENT_ASSISTANT.md). Read [GenAI concept foundations](00-genai-concept-foundations.md), [RAG ranking, freshness and resilience](02-rag-ranking-freshness-resilience.md), and [enterprise isolation and federation](04-enterprise-rag-isolation-federation.md) first.

## 1. Why normal text extraction is insufficient

A normal RAG pipeline extracts text, splits it into chunks and retrieves matching chunks. Financial, operational and policy documents also contain:

- scanned pages with no text layer;
- tables whose row and column relationships carry meaning;
- charts where values exist only as visual positions;
- captions, footnotes and legends that explain the visual;
- layouts where reading order matters.

If a stock price appears only as a point on a line chart, a text-only parser cannot retrieve it.

**MuleSoft analogy:** treating every document as plain text is like converting a nested business payload to one concatenated string. The words survive, but field relationships and types disappear.

## 2. Core components

- **OCR:** converts pixels containing written characters into text.
- **Layout parser:** identifies blocks such as headings, paragraphs, tables and figures.
- **Vision-language model (VLM):** accepts images plus text and can describe or extract information from visuals.
- **Multimodal embedding:** places text and images into a comparable numeric space.
- **Provenance:** records the source file, page, region and extraction method for every fact.

OCR reads labels. A VLM can interpret the chart structure. Neither should be treated as perfectly accurate.

## 3. Beginner-safe ingestion flow

```text
PDF
 -> detect native text, scan, table or figure
 -> native text extraction OR OCR
 -> table parser for cells
 -> VLM description/extraction for charts
 -> normalize typed records
 -> store source page and bounding box
 -> create searchable text and image references
 -> index
```

Preserve the original file. Generated descriptions are derived evidence and should link back to the page image.

## 4. Typed chart record

Instead of storing only “the chart shows growth,” extract a reviewable record:

```python
class ChartPoint(BaseModel):
    series: str
    x_label: str
    value: float | None
    unit: str | None
    confidence: float
    page: int
    region_id: str

class ChartExtraction(BaseModel):
    title: str
    points: list[ChartPoint]
    warnings: list[str]
```

A low-confidence or missing value should remain unknown. Do not ask the model to invent a precise number from an unreadable graph.

## 5. Retrieval flow

For “What was the stock price on 11 January?”:

1. classify the query as chart/value lookup;
2. filter by document, date and authorization;
3. search extracted chart records and chart descriptions;
4. retrieve the page image or crop;
5. verify the candidate value against the visual;
6. answer with page/region citation and confidence or abstain.

Text retrieval remains useful for surrounding definitions and footnotes.

## 6. Evaluation

Create a labeled set containing:

- text-only facts;
- scanned text;
- table cells;
- chart values;
- questions whose answer is absent.

Measure:

- extraction accuracy by modality;
- required-source recall@k;
- numeric exact match or tolerance;
- citation correctness;
- abstention accuracy;
- latency and cost.

A single overall RAG score can hide poor chart performance. Report each modality separately.

## 7. Security

Apply authorization before retrieval and again before returning source images. OCR and VLM services receive sensitive document content, so deployment and logging must follow the data classification. Store tenant and permission metadata with every derived record.

Never log full financial pages by default. Redact or hash sensitive values in traces.

## 8. Trade-offs

| Choice | Benefit | Cost or risk |
|---|---|---|
| Native PDF parser | Fast and precise for real text | Misses scans and visuals |
| OCR | Handles scans | Character and reading-order errors |
| VLM extraction | Interprets charts and layout | Cost, latency and uncertain numbers |
| Table parser | Preserves cells | Complex merged headers |
| Image embeddings | Finds visually similar content | Harder to explain exact values |
| Typed extraction | Validatable and searchable | Schema design and maintenance |

Use routing: apply expensive visual processing only to pages that need it.

## 9. Project lab

Prepare ten pages: two native text, two scans, three tables and three charts. Ask 20 questions, including four with no answer.

**Expected result:**

- at least 90% text/table extraction accuracy;
- chart numeric answers within a defined tolerance;
- 100% answers include page/region provenance;
- all absent-answer cases abstain;
- no cross-tenant source is retrieved.
