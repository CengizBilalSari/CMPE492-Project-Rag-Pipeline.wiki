# GraphRAG Pipeline — Global Retriever

## What it Does

The Global Retriever answers **broad, thematic queries** that require synthesizing knowledge across the entire document (e.g. *"What are the main topics discussed in this document?"*). It works over the **community summaries** — not raw text.

## How it Works — Map-Reduce Pattern

```
All Community Summaries (Neo4j)
(In Microsoft GraphRag it is all, I put k parameter (first k similar) to it since it consumes so much API call.)
         │
         ▼
  ┌─────────────────┐
  │  Batch into     │  Group summaries into token-limited batches
  │  token-limited  │  
  │  batches        │
  └──────┬──────────┘
         │  (parallel)
         ▼
  ┌─────────────────┐
  │  MAP phase      │  Each batch → LLM → intermediate answer + importance score (0–100)
  └──────┬──────────┘
         ▼
  ┌─────────────────┐
  │  Score & Filter │  Discard batches with score = 0 (irrelevant to query)
  │                 │  Keep top-K scoring batches
  └──────┬──────────┘
         ▼
  ┌─────────────────┐
  │  REDUCE phase   │  Combine surviving intermediate answers → single final answer
  └─────────────────┘
```

## Step-by-Step

**1. Fetch all community summaries** from Neo4j (`MATCH (cs:CommunitySummary) RETURN cs.text`).

**2. Batch by token count** — summaries are grouped into batches where each batch stays within a token limit (default 1000 tokens), measured with `tiktoken`. This ensures no single LLM call overflows its context window.

**3. MAP phase (parallel LLM calls)** — each batch is sent to the LLM with this prompt structure:
```
Given these community summaries:
  [batch content]
Answer the query. Return JSON:
{
  "answer": "...",
  "importance_score": 0-100
}
```
All batches are processed concurrently, controlled by `asyncio.Semaphore(max_concurrency)`.

**4. Scoring & filtering** — each LLM response is parsed. Batches with `importance_score = 0` (meaning the summaries were irrelevant to the query) are discarded. The rest are ranked by score and the **top-K** are kept.

**5. REDUCE phase** — the surviving intermediate answers are sent together in one final LLM call, which synthesizes them into a single coherent answer. If only one result survived, the reduce call is skipped.
