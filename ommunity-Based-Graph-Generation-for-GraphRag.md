# GraphRAG Pipeline

A modular Python library implementing Microsoft's GraphRAG indexing pipeline with **Neo4j** as the graph storage layer. It transforms unstructured documents (PDF/TXT) into a structured knowledge graph with entities, relationships, communities, and LLM-generated summaries.

## Pipeline Overview

```
Document (PDF/TXT)
    │
    ▼
┌──────────────┐
│  1. Chunking │  Split document into manageable pieces (multiple choices available)
└──────┬───────┘
       ▼
┌──────────────────────────┐
│  2. Entity & Relation    │  LLM extracts entities + relationships
│     Extraction (parallel)│  from each chunk concurrently
└──────┬───────────────────┘
       ▼
┌──────────────────────────┐
│  3. Write to Neo4j       │  MERGE entities, chunks, relationships
└──────┬───────────────────┘
       ▼
┌──────────────────────────┐
│  4. Entity Resolution    │  Merge duplicates: "GPT-4" ↔ "GPT4"
│     (KNN→WCC→Levenshtein │  Uses Neo4j GDS + LLM verification
│      →LLM)               │
└──────┬───────────────────┘
       ▼
┌──────────────────────────┐
│  5. Community Detection  │  Louvain/Leiden via Neo4j GDS
└──────┬───────────────────┘
       ▼
┌──────────────────────────┐
│  6. Community            │  LLM writes 2-4 sentence summaries
│     Summarization        │  for each community (parallel)
└──────────────────────────┘
```

## Directory Structure

```
graphrag_pipeline/
├── main.py                 # Pipeline orchestrator + CLI entry point
├── config.py               # Pydantic config models + YAML loader
├── config.yaml             # All pipeline parameters
├── requirements.txt        # Python dependencies
├── __init__.py             # Package root
│
├── llm/                    # LLM abstraction layer
│   ├── base.py             # LLMInterface (abstract base class)
│   ├── openai_llm.py       # OpenAI implementation
│   └── groq_llm.py         # Groq implementation
│
├── chunkers/
│   └── __init__.py         # All 6 chunking strategies + factory
│                           # (sentence, token, character, recursive,
│                           #  semantic, propositional)
│
├── extractors/
│   └── entity_relationship_extractor.py
│                           # Parallel LLM-based entity/relation extraction
│
├── resolvers/
│   └── entity_resolver.py  # Entity resolution pipeline (GDS KNN→WCC→LLM)
│
├── writers/
│   └── neo4j_writer.py     # All Neo4j write operations (MERGE-based)
│
└── analyzers/
    ├── community_detector.py     # GDS Louvain/Leiden community detection
    └── community_summarizer.py   # Parallel LLM community summarization
```

## Neo4j Graph Schema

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
    │                                              │        (:Entity)
    │                                              │
    │                                              └──[:IN_COMMUNITY]──▶ (:Community {id})
    │                                                                        │
    │                                                                        └──[:HAS_SUMMARY]──▶ (:CommunitySummary {text})
```

## Quick Start

### Prerequisites

- **Python 3.10+**
- **Neo4j** with the **Graph Data Science (GDS)** plugin installed
- An **OpenAI** or **Groq** API key ( after we deploy the open source models to cloud, we will give the URL of them, this structure is not sustainable for us.)

### 1. Install Dependencies

```bash
pip install -r graphrag_pipeline/requirements.txt
```

### 2. Set Up Neo4j

Start a Neo4j container with GDS:

```bash
docker run --name neo4j-graphrag \
    -p 7474:7474 -p 7687:7687 \
    -d --restart unless-stopped \
    -e NEO4J_PLUGINS='["apoc", "graph-data-science"]' \
    -e NEO4J_AUTH=..../....
    -e NEO4J_dbms_security_procedures_unrestricted="apoc.*,gds.*" \
    -e NEO4J_dbms_security_procedures_allowlist="apoc.*,gds.*" \
    -e NEO4J_dbms_memory_heap_max__size=2G \
    neo4j:latest
```

### 3. Create `.env` File

Create a `.env` file in the project root (or parent `Code/` directory):

```env
NEO4J_URI=bolt://localhost:7687
NEO4J_USER={USER}
NEO4J_PASSWORD={Password}

# Choose one:
OPENAI_API_KEY=sk-...
GROQ_API_KEY=gsk_...
```

### 4. Run the Pipeline

**Single document:**
```bash
cd Code/neo4j/MicrosoftGraphRag
python -m graphrag_pipeline.main --document "path/to/paper.pdf"
```

**Entire directory (all .txt and .pdf files):**
```bash
python -m graphrag_pipeline.main --directory "path/to/documents/"
```

**Custom config:**
```bash
python -m graphrag_pipeline.main --config my_config.yaml --document paper.pdf
```

### 5. Explore the Graph

Open Neo4j Browser at `http://localhost:7474` and run:

```cypher
-- Overview
MATCH (n) RETURN labels(n)[0] AS Label, count(n) AS Count

-- Top connected entities
MATCH (e:Entity)-[r]-()
RETURN e.name, e.type, count(r) AS connections
ORDER BY connections DESC LIMIT 10

-- Community summaries
MATCH (com:Community)-[:HAS_SUMMARY]->(cs:CommunitySummary)
RETURN com.id, cs.text
```

## Configuration

All settings live in `config.yaml`:

```yaml
chunking:
  strategy: "recursive"      # sentence | token | character | recursive | semantic | propositional
  chunk_size: 1000
  chunk_overlap: 200

llm:
  provider: "openai"          # openai | groq
  model: "gpt-4o-mini"
  temperature: 0.0
  max_tokens: 4096

embedding:
  provider: "huggingface"     # Local sentence-transformers (free)
  model: "all-MiniLM-L6-v2"

neo4j:
  database: "neo4j"

extraction:
  max_concurrency: 10         # Parallel LLM calls for extraction

entity_resolution:
  enabled: true
  k_neighbors: 10
  similarity_threshold: 0.85
  word_distance_threshold: 3
  max_concurrency: 2

community_detection:
  algorithm: "louvain"        # louvain | leiden
  resolution: 1.0             # Lower = fewer communities, higher = more
```

## Design Choices

### Modular Architecture
Each pipeline step is an independent module with a clean interface. You can swap any component (different LLM, different chunker, different graph DB) without touching the rest.

### Async & Parallel Processing
Entity extraction and community summarization use `asyncio.Semaphore`-controlled parallelism. All chunks are processed concurrently (up to `max_concurrency`) for significant speedups on large documents.



### Neo4j GDS for Graph Algorithms
Community detection (Louvain/Leiden) and entity resolution (KNN, WCC) run **server-side** in Neo4j via the Graph Data Science plugin, not in Python. This is faster and scales to larger graphs.

### Open-Source Embeddings
Embeddings for entity resolution and semantic chunking use `sentence-transformers` (`all-MiniLM-L6-v2`) — free, local, no API key needed.

### Configurable Entity Resolution Pipeline
The 4-stage pipeline (KNN → WCC → Levenshtein → LLM) progressively filters candidates before making expensive LLM calls, keeping costs low while maintaining accuracy.

#### 1. Data Preparation & Embedding
The pipeline begins by fetching all names from nodes labeled `:Entity`. It then uses an asynchronous `embedding_fn` to convert these text names into high-dimensional vectors (embeddings) and saves them as a temporary property (`e.embedding`) on each node in Neo4j.

#### 2. K-Nearest Neighbors (KNN) Graph
Instead of comparing every entity to every other entity (which is $O(n^2)$ and slow), it uses the **GDS KNN algorithm**.
* **Virtual Projection:** It creates a temporary graph projection in memory.
* **Neighbor Search:** It finds the $K$ most similar neighbors for each entity based on vector distance.
* **Edge Creation:** If the similarity is above a threshold (default **0.85**), it draws a `SIMILAR` relationship between them.



#### 3. Weakly Connected Components (WCC)
Once the similarity edges are drawn, the code runs the **WCC algorithm**. This groups nodes into "islands" or clusters where every node in a cluster is reachable from any other node via the `SIMILAR` relationships. These clusters are treated as **candidate merge groups**.

#### 4. Word-Distance (Levenshtein) Filtering
To reduce "hallucinations" from the vector embeddings (where words might be semantically close but represent different things), the code applies a secondary string-matching filter.
* **Pairwise Check:** It looks at pairs within each WCC group.
* **Edit Distance:** It calculates the Levenshtein distance.
* **Pruning:** If the names are too different (e.g., "Apple" vs. "Apply"), the connection is severed. This splits large, loose clusters into smaller, more reliable sub-groups.



#### 5. LLM Evaluation
The surviving groups are sent to an LLM for a "human-like" final check.
* **Contextual Logic:** The LLM receives a prompt with a list of names (e.g., `["SVB", "Silicon Valley Bank"]`).
* **Decision:** It decides if they are truly the same (`should_merge: true`).
* **Canonicalization:** It selects a **canonical name** to keep (the cleanest/most official version).
* **Concurrency Control:** It uses an `asyncio.Semaphore` to limit parallel LLM calls, preventing API rate-limiting.

#### 6. Graph Merging (The "Apply" Phase)
For every group the LLM approves, the `_apply_merge` method performs the "surgery" in Neo4j:
* **Redirect Relationships:** It moves all incoming/outgoing edges (like `:MENTIONS` or `:RELATED_TO`) from the "duplicate" nodes to the "canonical" node.
* **Deletion:** It deletes the duplicate nodes.
* **Cleanup:** Finally, it removes the temporary `embedding` properties and the `SIMILAR` relationships to leave the database clean.



## Chunking Strategies

| Strategy | How it splits | Best for |
|---|---|---|
| `sentence` | NLTK sentence boundaries | Clean prose |
| `token` | tiktoken token count | Token-budget control |
| `character` | Raw character count | Simple splitting |
| `recursive` | `\n\n` → `\n` → `.` → ` ` hierarchy | General purpose (default) |
| `semantic` | Embedding similarity between sentences | Preserving topic coherence |
| `propositional` | LLM → atomic facts → semantic grouping | Maximum information density |



## Key Dependencies

| Package | Purpose |
|---|---|
| `neo4j` | Neo4j Python driver |
| `graphdatascience` | Neo4j GDS client (Louvain, Leiden, KNN, WCC) |
| `openai` / `groq` | LLM API clients |
| `sentence-transformers` | Local embeddings |
| `langchain-text-splitters` | Chunking strategies |
| `langchain-huggingface` | HuggingFace embeddings for semantic chunking |
| `pydantic` | Configuration validation |
| `PyPDF2` | PDF text extraction |
| `python-Levenshtein` | String distance for entity resolution |
