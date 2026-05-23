#  Data Flow Summary

### Graph Generation Flow
```
Document Text
    │
    ▼
[1. Chunking] ──► Chunk nodes in Neo4j
    │
    ▼
[2. Extraction] ──► Entity + RELATED_TO edges in Neo4j
    │                (LLM extracts from each chunk)
    ▼
[3. Entity Resolution] ──► Merged duplicate entities
    │  (Embed → KNN → WCC → Levenshtein → LLM verify(optional)→ Merge)
    ▼
[4. Embedding] ──► text_embedding on Entity + Chunk nodes
    │              (Sentence-Transformers)
    ▼
[5. Community Detection] ──► Community nodes + IN_COMMUNITY edges
    │                        (GDS Louvain/Leiden)
    ▼
[6. Community Summarization] ──► CommunitySummary nodes
                                 (LLM summarizes each community)
```

### Retrieval Flow
```
User Question
    │
    ▼
[Embed Query] (Sentence-Transformers)
    │
    ├──► [Global] ── Fetch summaries → MAP-REDUCE → answer
    ├──► [Local]  ── Seed entities → subgraph → chunks → answer
    ├──► [PPR]    ── Seed entities → PageRank → rerank chunks → answer
    ├──► [RAG]    ── Vector search on chunks → answer
    ├──► [No-Retriever] ── Direct LLM → answer
    ├──► [MS-Global] ── graphrag GlobalSearch → answer
    └──► [MS-Local]  ── graphrag LocalSearch → answer
```

### Evaluation Flow
```
QA Pairs (auto/CSV/manual)
    │
    ▼
[For each search_type]
    │
    ▼
[Retrieval + Generation] ──► RAG answer + contexts
    │
    ▼
[LLM Judge] ──► answer_correctness (0-10) + context_relevance (0-10)
    │
    ▼
[Aggregate] ──► avg scores per search type
    │
    ▼
[PostgreSQL] ──► evaluation_results, qa_evaluations
```
