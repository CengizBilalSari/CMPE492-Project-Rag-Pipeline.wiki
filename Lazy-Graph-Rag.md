# LazyGraphRAG — Implementation Steps & Design Patterns

LazyGraphRAG is a cost-efficient variant of GraphRAG that **defers all LLM use to query time**. It replaces the expensive LLM-driven index-build phase with lightweight NLP and graph statistics, making indexing essentially free. The cost is shifted to the retrieval phase, where it is used selectively and iteratively.

---

## Contrast with Standard GraphRAG

| Phase | Standard GraphRAG | LazyGraphRAG |
|---|---|---|
| **Build Index** | LLM extracts entities, summarises relationships | NLP noun-phrase extraction + co-occurrence graph |
| **Summarise Index** | LLM writes a summary per community |  Skipped — deferred to query time |
| **Refine Query** | Original query used as-is | LLM expands query into subqueries; matches subqueries to concept graph |
| **Match Query** | All community summaries read (breadth-first) | Embedding + community ranking → iterative deepening per subquery |
| **Map Answers** | LLM answers over random batches of summaries | LLM extracts subquery-relevant claims from ranked text chunks |
| **Reduce Answers** | LLM combines mapped answers | LLM answers the expanded query from all extracted claims |

---

## Phase 1 — Build Index (Lazy, LLM-Free)

```
Documents
    │
    ▼
┌────────────────────────────┐
│  NLP Noun-Phrase Extraction│  spaCy / NLTK noun chunks per chunk
└──────────────┬─────────────┘
               ▼
┌────────────────────────────┐
│  Co-occurrence Graph       │  Concept pairs that appear in the same
│  Construction              │  text chunk become edges (weighted by freq.)
└──────────────┬─────────────┘
               ▼
┌────────────────────────────┐
│  Graph Optimisation        │  Prune low-weight edges; retain hub concepts
│  (graph statistics)        │
└──────────────┬─────────────┘
               ▼
┌────────────────────────────┐
│  Community Detection       │  Louvain / Leiden → hierarchical community
│  (hierarchical)            │  structure over concept graph
└────────────────────────────┘
```

### Step 1a — NLP Noun-Phrase Extraction

Every text chunk is processed by an NLP pipeline (e.g. `spaCy en_core_web_sm`) to extract **noun phrases** — multi-word concepts like `"central bank interest rate"` or `"machine learning model"`.


Noun-phrase extraction is deterministic, fast, and free — no API calls. It trades recall precision (an LLM would extract more semantically rich entities) for zero index-time cost.

---

### Step 1b — Co-occurrence Graph Construction

A concept node is created for each unique noun phrase. An undirected edge is drawn between two concepts that appear in the **same text chunk**. Edge weight = number of chunks in which both concepts co-occur.

```
(:Concept {name})-[:CO_OCCURS {weight}]-(:Concept {name})
```

**Design choice:** Co-occurrence is a proxy for semantic relatedness. Two concepts discussed together repeatedly are more likely to be topically connected than two concepts that never share a chunk.

---

### Step 1c — Graph Optimisation (Lightweight Pruning)

Before community detection, low-signal edges are removed using graph statistics:

- **Edge weight threshold** — edges below a minimum co-occurrence count are pruned.
- **Degree filtering** — concepts that appear in almost every chunk (stop-concept effect, e.g. `"the model"`) are removed.
- **TF-IDF weighting** *(optional)* — concepts rare across documents but common within a chunk are upweighted.

**Design choice:** Pruning improves community quality. Without it, hub nodes (universal co-occurrers) collapse all communities into one.

---

### Step 1d — Hierarchical Community Detection

The pruned concept graph is partitioned using **Louvain** (or **Leiden**) at multiple resolution levels. This produces a **hierarchy**:

```
Level 0  →  broad topics     (few large communities)
Level 1  →  sub-topics       (medium communities)
Level 2  →  fine-grained clusters (many small communities)
```

Each concept receives `IN_COMMUNITY` relationships at every level. This hierarchy enables the **iterative deepening** strategy in the retrieval phase.

---

## Phase 2 — Refine Query (LLM, at query time)

```
User query
    │
    ▼
LLM decomposes into q subqueries  (q ∈ [3, 5])
    │
    ▼
Match each subquery → top-k concepts from concept graph
    │
    ▼
LLM refines subqueries using matched concept names
    │
    ▼
Single expanded query (union of refined subqueries)
```

### Step 2a — Query Decomposition

The LLM is prompted to split the user query into 3–5 focused subqueries that together cover the original question.

```
Prompt:
  "Decompose the following query into 3–5 specific subqueries.
   Each subquery should target a distinct aspect of the question.
   Query: {user_query}
   Return JSON: { 'subqueries': [...] }"
```

**Design choice:** Decomposition lets multiple narrow retrievals cover the semantic space of a broad query, compensating for the fact that we have no pre-built community *summaries* to query against.

---

### Step 2b — Subquery–Concept Matching

Each subquery is embedded (same local sentence-transformer model). Cosine similarity is computed against all concept node embeddings in the graph. The top-k most similar concepts are retrieved per subquery.

**Design choice:** Using the concept graph for query grounding anchors LLM-generated subqueries to vocabulary actually present in the indexed documents, reducing hallucination risk.

---

### Step 2c — Subquery Refinement

The LLM refines each subquery by incorporating the matched concept names — tightening the query to the language of the document corpus.

```
Prompt:
  "Refine this subquery using the following domain concepts found in the document:
   Concepts: {matched_concept_names}
   Subquery: {raw_subquery}
   Return a refined, more precise version of the subquery."
```

---

## Phase 3 — Match Query (Iterative Deepening, per subquery)

```
For each subquery (q subqueries):
    │
    ▼
Embed subquery → rank text chunks by cosine similarity
    │
    ▼
Rank communities by rank of their top-k chunks
    │
    ▼
LLM relevance assessor tests top-k untested chunks (breadth-first)
    │
    ▼
If z successive communities yield 0 relevant chunks → recurse into sub-communities
    │
    ▼
Terminate when: no communities remain OR relevance budget exhausted
```

### Step 3a — Chunk Ranking

Text chunks are ranked by cosine similarity to the current subquery embedding. Ranking is chunk-level, not community-level.

```cypher
MATCH (ch:Chunk)
WHERE ch.embedding IS NOT NULL
WITH ch, gds.similarity.cosine(ch.embedding, $subquery_emb) AS score
RETURN ch.id, score ORDER BY score DESC LIMIT $top_k
```

---

### Step 3b — Community Ranking via Chunk Rank

Each community's score = rank of its **highest-ranked chunk**. Communities are ordered best-first, so the most promising community is tested first. This is the inverse of standard GraphRAG's random-batch approach.

**Design choice:** "Best-first" community ordering ensures that the relevance budget is spent on the most promising parts of the graph, not wasted on irrelevant communities that happen to be processed early.

---

### Step 3c — LLM Sentence-Level Relevance Assessor

For each community in rank order, the LLM is shown its top-k untested chunks and asked to flag which chunks contain sentences **relevant** to the current subquery. This is a binary yes/no judgment per chunk.

```
Prompt:
  "Does the following text passage contain information relevant to: '{subquery}'?
   Passage: {chunk_text}
   Answer: relevant / not_relevant"
```

**Design choice:** Sentence-level relevance testing is cheaper than full answer extraction. It acts as a precision filter — only chunks passing this gate go into the map phase.

---

### Step 3d — Iterative Deepening

If `z` consecutive communities yield zero relevant chunks, the algorithm **recurses into their sub-communities** (one level deeper in the Louvain hierarchy). This avoids giving up prematurely when the best answer lives in a small, deeply-nested cluster.

**Termination conditions** (whichever comes first):
1. No untested communities remain at any hierarchy level.
2. Relevance test budget (`budget / q`) is exhausted.

---

## Phase 4 — Map Answers (per subquery)

```
For each subquery:
    │
    ├── Relevant chunks → build concept subgraph
    │
    ├── Group chunks by community assignment
    │
    ├── LLM extracts subquery-relevant claims per group
    │
    └── Rank & filter claims to fit context window
```

### Step 4a — Concept Subgraph Construction

From the set of relevant chunks for this subquery, collect all concept nodes that the chunks `MENTIONS`. Extract the subgraph of `CO_OCCURS` edges among those concepts.

**Design choice:** This produces a **focused subgraph** — a small slice of the full concept graph that is directly relevant to the subquery, providing relational context for claim extraction.

---

### Step 4b — Group Chunks by Community

Chunks are grouped by their community membership (at the most-specific hierarchy level). This batches together thematically related chunks, mirroring the standard GraphRAG map-phase batching but using *actual* community structure rather than random batches.

---

### Step 4c — Claim Extraction

For each group of related chunks, the LLM extracts atomic, subquery-relevant claims:

```
Prompt:
  "Given the following related text passages and the subquery below,
   extract only the factual claims directly relevant to the subquery.
   Subquery: {subquery}
   Passages: {grouped_chunk_texts}
   Return a list of concise claims."
```

**Design choice:** Claim extraction (vs. full answer generation) keeps the map output compact and factual — it's easier for the reduce LLM to synthesise 50 atomic claims than 50 mini-essays.

---

### Step 4d — Claim Ranking & Context Window Filtering

All claims across all groups are ranked by relevance score (e.g. similarity of claim to subquery embedding) and truncated to fit a pre-defined context window budget before being passed to the reduce phase.

---

## Phase 5 — Reduce Answers

```
All subquery claims (from all q subqueries)
    │
    ▼
LLM answers the expanded query using all claims
    │
    ▼
Final answer
```

The reduce LLM call receives:
- The **expanded query** (from Phase 2).
- All **ranked claims** from all subqueries (within the context window budget).

```
Prompt:
  "Using only the following extracted claims, answer the query comprehensively.
   Expanded Query: {expanded_query}
   Claims:
     - {claim_1}
     - {claim_2}
     ...
   Answer:"
```

**Design choice:** Answering from claims (not raw chunks) means the reduce LLM works with pre-filtered, query-relevant facts — reducing noise and improving answer quality compared to pasting raw passages.

---

## Summary of Design Patterns

| Pattern | Where Used | Why |
|---|---|---|
| **Deferred LLM** | Index build | Zero index-time LLM cost; pay only at query time |
| **NLP co-occurrence graph** | Index build | Fast, free, deterministic concept graph |
| **Hierarchical community structure** | Index + retrieval | Enables iterative deepening across granularity levels |
| **Query decomposition** | Query refinement | Multiplexes a broad query into focused retrieval targets |
| **Concept grounding** | Query refinement | Anchors LLM subqueries to document vocabulary |
| **Chunk-ranked, best-first community ordering** | Match phase | Prioritises budget on most relevant communities |
| **LLM relevance assessor** | Match phase | Precision filter before expensive claim extraction |
| **Iterative deepening** | Match phase | Recovers deeply-nested relevant clusters efficiently |
| **Claim extraction (vs. mini-answers)** | Map phase | Compact, factual map output easier to reduce |
| **Context-window budget enforcement** | Map → Reduce | Guarantees reduce call never overflows LLM context |

---

## LazyGraphRAG vs. Standard GraphRAG — Cost Summary

| | Standard GraphRAG | LazyGraphRAG |
|---|---|---|
| **Index LLM calls** | O(chunks) + O(communities) | **0** |
| **Query LLM calls** | O(communities) map + 1 reduce | O(q × relevant_communities) + 1 reduce |
| **Index rebuild cost on new docs** | High (re-extract, re-summarise) | Low (re-extract NLP, re-detect communities) |
| **Latency per query** | Low (summaries pre-built) | Higher (relevance testing is serial per community) |
| **Best for** | High query volume, stable corpus | Low query volume, frequently updated corpus |
