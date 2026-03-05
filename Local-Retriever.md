# GraphRAG Pipeline — Local Retriever

## What it Does

The Local Retriever answers **specific, entity-focused queries** that are best answered by looking at a narrow part of the graph (e.g. *"What did company X acquire?"*). It grounds its answer in raw source text passages and direct entity relationships.

## How it Works — Embedding-Driven Subgraph Search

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

## Step-by-Step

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
