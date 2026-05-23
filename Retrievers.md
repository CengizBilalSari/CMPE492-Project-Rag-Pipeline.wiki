
## 5. Retrieval Pipeline — All 7 Search Modes



All modes share a common interface: `query(question, search_type) → {answer, contexts, latency_ms, tokens}`.

### Mode 1: `global` — Map-Reduce over Community Summaries


**Algorithm**:
1. **Fetch**: Load all `CommunitySummary` texts from Neo4j
2. **Filter** (optional): If >20 summaries, embed query + all summaries → cosine similarity → keep top 20
3. **Batch**: Group summaries into batches respecting a token limit (1000 tokens per batch, measured via tiktoken `cl100k_base`)
4. **MAP phase**: For each batch, send to LLM with `MAP_PROMPT` → LLM returns `{answer, importance_score (0-100)}`
5. **Filter**: Discard results with `importance_score == 0`
6. **Sort + Top-K**: Keep top 10 by importance score
7. **REDUCE phase**: Send all top intermediate answers to LLM with `REDUCE_PROMPT` → final synthesized answer

**Best for**: Broad, thematic questions spanning the entire document ("What are the main risks discussed?")

### Mode 2: `local` — Entity-Centric Subgraph Expansion


**Algorithm**:
1. **Embed query** using Sentence-Transformers
2. **Seed entity selection**: Cosine similarity between query embedding and `Entity.text_embedding` → top 5 entities
3. **Fetch entity details**: Names, types, descriptions of seed entities
4. **Subgraph expansion**: Traverse `RELATED_TO` edges 1 hop from seed entities → collect all neighbor entities + edge predicates
5. **Fetch and Rank source chunks**: Find all `Chunk` nodes that `MENTIONS` any seed entity, rank them by cosine similarity to the query embedding, and return the top-10.
6. **Context assembly**: Combine entities + relationships + chunks into a structured prompt
7. **LLM answer**: Send assembled context + query to LLM with `LOCAL_SEARCH_PROMPT`

**Best for**: Specific entity questions ("How does Drug A interact with Protein B?")


### Mode 3: `ppr` — Personalized PageRank Reranking



**Algorithm**:
1. **Embed query** → find top-10 similar entities (cosine > 0.3) → get their Neo4j internal IDs
2. **GDS PageRank**: Project `Entity` + `RELATED_TO` (undirected) graph. Run `gds.pageRank.stream()` with seed entities as `sourceNodes`, `dampingFactor=0.85`, `maxIterations=20`
3. **Chunk scoring**: For each chunk, sum the PageRank scores of all entities it mentions
4. **Rerank**: Sort chunks by aggregated score, take top 15
5. **LLM answer**: Send reranked chunks + query to LLM with `PPR_SEARCH_PROMPT`

**Best for**: Questions where graph centrality/importance matters — finds globally important chunks relative to query entities

### Mode 4: `rag` — Baseline Vector Similarity (No Graph)


**Algorithm**:
1. Embed query
2. Cosine similarity directly on `Chunk.text_embedding` → top 10 chunks
3. Assemble context string and ask LLM to answer using only those chunks

**Purpose**: Baseline comparison — standard RAG without any graph algorithms

### Mode 5: `no-retriever` — Direct LLM

**Algorithm**: Send the question directly to the LLM with no retrieval context.

**Purpose**: Baseline comparison — measures LLM's parametric knowledge only

### Mode 6: `ms-graphrag-global` — Microsoft GraphRAG Global Search


**Algorithm**: Uses the `graphrag` library's `GlobalSearch` engine against Parquet files. Reads `communities.parquet`, `entities.parquet`, `community_reports.parquet`. Internally does map-reduce over community reports (same concept as custom global, but Microsoft's implementation).

### Mode 7: `ms-graphrag-local` — Microsoft GraphRAG Local Search


**Algorithm**: Uses the `graphrag` library's `LocalSearch` engine with `LocalSearchMixedContext`. Reads entities, relationships, text units, communities, and reports from Parquet. Uses OpenAI embeddings for entity matching. Same concept as custom local but Microsoft's implementation.

---