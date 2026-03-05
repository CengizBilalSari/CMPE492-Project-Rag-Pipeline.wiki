# GraphRAG Pipeline — System Overview

A modular Python pipeline that transforms unstructured documents (PDF/TXT) into a structured **knowledge graph** stored in Neo4j, and then answers queries through two retrieval strategies: **Global** and **Local**.

---

## Part 1 — Knowledge Graph Generation

### High-Level Pipeline

```
Document (PDF/TXT)
     │
     ▼
┌─────────────────────┐
│  1. Chunking        │  Split document into manageable text pieces
└──────┬──────────────┘
       ▼
┌─────────────────────┐
│  2. Entity &        │  LLM extracts entities + relationships
│     Relation        │  from each chunk — runs in parallel
│     Extraction      │
└──────┬──────────────┘
       ▼
┌─────────────────────┐
│  3. Write to Neo4j  │  MERGE nodes & relationships into the graph
└──────┬──────────────┘
       ▼
┌─────────────────────┐
│  4. Entity          │  Detect and merge duplicate entities
│     Resolution      │  (e.g. "GPT-4" ↔ "GPT4")
└──────┬──────────────┘
       ▼
┌─────────────────────┐
│  5. Community       │  Group entities into clusters (Louvain/Leiden)
│     Detection       │
└──────┬──────────────┘
       ▼
┌─────────────────────┐
│  6. Community       │  LLM generates a summary per community
│     Summarization   │
└─────────────────────┘
```

---

### Step 1 — Chunking

**Design goal:** break documents into pieces small enough for an LLM context window, large enough to be meaningful.

We support 6 strategies and the user picks one via `config.yaml`:

| Strategy | How it splits | Best for |
|---|---|---|
| `sentence` | NLTK sentence boundaries | Clean prose |
| `token` | tiktoken token count | Token-budget control |
| `character` | Raw character count | Simple cases |
| `recursive` | `\n\n` → `\n` → `.` → ` ` hierarchy | General purpose **(default)** |
| `semantic` | Embedding similarity between adjacent sentences | Preserving topic coherence |
| `propositional` | LLM decomposes text into atomic facts, then groups them semantically | Maximum information density |

**Design choice:** `recursive` is the default because it respects natural text boundaries (paragraphs first, then sentences, then words) without requiring an LLM or embeddings, making it fast and cost-free.

---

### Step 2 — Entity & Relationship Extraction

An LLM is prompted on each chunk to extract:
- **Entities** — named things (people, organizations, concepts, locations, etc.) with a type and a short description.
- **Relationships** — directed edges between entities with a predicate label (e.g. `"founded"`, `"acquired"`, `"part of"`).

**Design choice — Parallelism:** All chunks are processed concurrently using `asyncio` with a `Semaphore` to cap the number of simultaneous LLM calls (`max_concurrency` in config). This gives a large speedup on documents with many chunks while staying within API rate limits.

---

### Step 3 — Writing to Neo4j (Graph Schema)

```
(:Document {id, title, source})
    │
    ├──[:HAS_CHUNK]──▶ (:Chunk {id, text, index})
    │                       │
    │                       └──[:MENTIONS]──▶ (:Entity {name, type, description})
    │                                              │              │
    │                                              │    [:RELATED_TO {predicate}]
    │                                              │              │
    │                                              │              ▼
    │                                              │         (:Entity)
    │                                              │
    │                                              └──[:IN_COMMUNITY]──▶ (:Community {id})
    │                                                                        │
    │                                                                        └──[:HAS_SUMMARY]──▶ (:CommunitySummary {text})
```

**Design choice — MERGE instead of INSERT:** All writes use Cypher `MERGE`, which means the same entity mentioned in multiple chunks is stored **once** and reused, naturally building a connected graph rather than a list of isolated facts.

---

### Step 4 — Entity Resolution

Entities extracted independently from different chunks often refer to the same real-world thing but with different surface forms (e.g. `"GPT-4"`, `"GPT4"`, `"OpenAI's GPT-4"`). Entity resolution detects and merges these duplicates.

It runs as a **4-stage pipeline**, each stage progressively narrowing down candidates before making expensive LLM calls:

#### Stage 1 — Embedding
All entity names are converted to vectors using a local sentence-transformer model (`all-MiniLM-L6-v2`). Embeddings capture **semantic similarity** (e.g. abbreviations, paraphrases). These are stored temporarily on each Neo4j node.

**Design choice:** A local free model is used here — no API cost for this step.

#### Stage 2 — K-Nearest Neighbors (KNN) via Neo4j GDS
Instead of comparing every entity pair ($O(n^2)$), the **GDS KNN algorithm** is run server-side in Neo4j. It finds the top-K most similar neighbors per entity via vector distance and draws a `SIMILAR` relationship between pairs exceeding a similarity threshold (default **0.85**).

**Design choice:** Running KNN inside Neo4j (not in Python) scales to large graphs efficiently and avoids loading all embeddings into memory.

#### Stage 3 — Weakly Connected Components (WCC)
The **WCC algorithm** (also via GDS) groups entities into clusters connected by `SIMILAR` edges. Each cluster is a **candidate group** for merging.

#### Stage 4 — Levenshtein String Filtering + Number Guard

Embeddings can be noisy — semantically similar vectors don't always mean the same entity. A secondary filter is applied within each WCC group in two sub-steps:

**4a. Number-regex guard (`_safe_to_merge`)**

Before any string-distance calculation, a regex extracts all numbers (including decimals) from both entity names:

```python
def _numbers_in(text: str) -> set[str]:
    return set(re.findall(r'\d+(?:[.,]\d+)?', text))

def _safe_to_merge(a: str, b: str) -> bool:
    nums_a = _numbers_in(a)
    nums_b = _numbers_in(b)
    if nums_a and nums_b and nums_a != nums_b:
        return False   # different numbers → block merge
    return True
```

If both names contain numbers but those numbers differ, the pair is **immediately blocked** — no Levenshtein check needed.

**Why this matters:** Entities like `"59%"` and `"45%"` have a very small edit distance and similar embeddings (both are percentage values). Without this guard, they would be wrongly merged when the LLM step is disabled (`use_llm=False`). The number check is a cheap, deterministic safety net that catches this whole class of false positives.

**4b. Levenshtein edit-distance filter**

For pairs that pass the number guard, their lowercased names are compared using **Levenshtein edit distance**. If the distance exceeds `word_distance_threshold` (default **3**), no edge is added between the pair. The result is that loose WCC clusters are split into tighter, more trustworthy sub-groups using `networkx` connected components.

#### Stage 5 — LLM Verification
Surviving groups are sent to the LLM with a prompt like:  
*"Are `['SVB', 'Silicon Valley Bank']` the same entity?"*  
The LLM decides whether to merge (`should_merge: true`) and picks a **canonical name** — the cleanest or most complete form.

**Design choice:** LLM is only called after 3 cheap filters reduce the candidate set, keeping costs low while leveraging LLM reasoning for the hard cases.

#### Stage 6 — Graph Merging (Apply Phase)
For approved merges: all relationships from duplicate nodes are **redirected** to the canonical node, then duplicates are deleted. Temporary embeddings and `SIMILAR` edges are cleaned up.

---

### Step 5 — Community Detection

The **Louvain** (or **Leiden**) algorithm is run server-side in Neo4j GDS over the entity graph. It partitions entities into **communities** — groups of entities that are densely connected to each other and loosely connected to the rest.

Each entity gets an `IN_COMMUNITY` relationship to its community node.

**Design choice:** Running graph algorithms server-side in Neo4j via GDS avoids exporting the entire graph to Python. The `resolution` parameter controls community granularity (lower → fewer, larger communities; higher → more, smaller communities).

---

### Step 6 — Community Summarization

For each detected community, the LLM is given all entities and relationships in that community and asked to write a **2–4 sentence summary** capturing what the community is about.

These summaries are stored as `(:CommunitySummary)` nodes linked to their community.

**Design choice:** Summaries are generated in parallel (same `asyncio.Semaphore` pattern as extraction) for speed. These summaries are the core data structure the **Global Retriever** queries over.

---

## Part 2 — Global Retriever

### What it Does

The Global Retriever answers **broad, thematic queries** that require synthesizing knowledge across the entire document (e.g. *"What are the main topics discussed in this document?"*). It works over the **community summaries** — not raw text.

### How it Works — Map-Reduce Pattern

```
All Community Summaries (Neo4j)
         │
         ▼
  ┌─────────────────┐
  │  Batch into     │  Group summaries into token-limited batches
  │  token-limited  │  (avoids overflowing LLM context window)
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

### Step-by-Step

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

**Design choice:** The importance score is a cheap self-assessment by the LLM — it lets the system filter out irrelevant community clusters without an extra retrieval step. This is the core innovation of the Map-Reduce approach.

**5. REDUCE phase** — the surviving intermediate answers are sent together in one final LLM call, which synthesizes them into a single coherent answer. If only one result survived, the reduce call is skipped.

---

## Part 3 — Local Retriever

### What it Does

The Local Retriever answers **specific, entity-focused queries** that are best answered by looking at a narrow part of the graph (e.g. *"What did company X acquire?"*). It grounds its answer in raw source text passages and direct entity relationships.

### How it Works — Embedding-Driven Subgraph Search

```
Query
  │
  ▼
Embed query → cosine similarity → top-K seed entities from Neo4j
  │
  ▼
Expand N hops through RELATED_TO edges → subgraph relationships
  │
  ▼
Fetch source Chunk texts that MENTION the seed entities
  │
  ▼
LLM synthesizes answer from: entities + relationships + chunks
```

### Step-by-Step

**1. Embed the query** — the query string is converted to a vector using the same local embedding model.

**2. Find seed entities via cosine similarity** — a Cypher query computes cosine similarity between the query embedding and all entity embeddings in the graph:
```cypher
MATCH (e:Entity)
WHERE e.text_embedding IS NOT NULL
WITH e, gds.similarity.cosine(e.text_embedding, $qemb) AS score
WHERE score > 0
RETURN e.name, score ORDER BY score DESC LIMIT $top_k
```
The top-K most semantically similar entities become the **seed entities** (anchor points).

**3. Fetch entity details** — name, type, and description of each seed entity are retrieved.

**4. Expand the subgraph (N-hop traversal)** — relationships reachable from the seed entities within `hop_depth` hops are collected:
```cypher
MATCH (seed:Entity)-[r:RELATED_TO*1..N]-(neighbor:Entity)
WHERE seed.name IN $seeds
RETURN source, predicate, target
```
This gives the local relational context around the query topic.

**5. Fetch source text chunks** — the raw `(:Chunk)` nodes that `[:MENTIONS]` any of the seed entities are retrieved (up to `max_chunks`). These are the original document passages — providing ground truth grounding.

**6. LLM synthesis** — all three pieces of context are assembled into a prompt:
```
Seed Entities: [entity list with descriptions]
Relationships: [subgraph edges]
Source Text Passages: [chunk texts]
Query: [user query]

Answer using ONLY the context above.
```

**Design choice:** The instruction *"Answer using ONLY the context above"* prevents hallucination — the LLM is explicitly told to say "the context does not contain the answer" if the retrieved data is insufficient.

---

## Global vs. Local — When to Use Which

| | Global Retriever | Local Retriever |
|---|---|---|
| **Query type** | Broad / thematic | Specific / entity-focused |
| **Data source** | Community summaries | Entity embeddings + raw chunks |
| **Graph traversal** | None (operates on summaries) | N-hop subgraph expansion |
| **Grounding** | LLM-written abstractions | Original source passages |
| **Example query** | *"What are the main themes?"* | *"What did Entity X do?"* |
| **Pattern** | Map-Reduce over batches | Embedding lookup + subgraph walk |
