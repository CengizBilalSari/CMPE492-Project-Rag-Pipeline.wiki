**Project Title:**
> *"A Comparative Analysis of Graph-Based Retrieval-Augmented Generation Strategies: Cost, Accuracy, and Latency Tradeoffs in Medical Question Answering"*

---



We'll compare **different retrieval approaches (5 for now)** across the same medical corpus and question set:

| # | Approach | Index Cost | Query Cost 
|---|---|---|---|
| 1 | **Vanilla RAG** (vector-only, no graph) | Low | Low | 
| 2 | **GraphRAG — Global Search** | High (LLM extraction) | Medium (Map-Reduce) |  
| 3 | **GraphRAG — Local Search** | High (LLM extraction) | Low (embedding lookup) |
| 4 | **LazyGraphRAG — Lazy Search** | Very Low (NLP only) | High (per-query LLM) | |
| 5 | **Hybrid** (best-of Global+Local+Lazy) | Varies | Varies |



| Metric | How to Measure | Why It Matters |
|---|---|---|
| **Answer Correctness** (0-10) | LLM-as-Judge  | Primary quality metric |
| **Context Relevance** (0-10) | LLM-as-Judge  | How good is the retrieval? |
| **Latency** (ms) | `time.time()` around search | Real-world usability |
| **Token Cost** (prompt + completion) | with a token library | Dollar cost per query |
| **Index Time** (seconds) | Pipeline step times  | One-time setup cost |
| **Index Token Cost** | Pipeline token cost | One-time dollar cost |

###  Evaluation Dataset

We have medqa_cleaned.csv

The plan:

1. **Select a medical corpus** — Pick 5-10 medical documents (textbook chapters, clinical guidelines, or PubMed papers) that cover the topics in MedQA ( MEDQA REPO has source files)
2. **Index once** with both graph_generation.py (there are different pipelines for lazy one etc.)
3. **Select questions (determine the size)** from MedQA that are answerable from your corpus
4. **Run all 5 retrieval approaches** on the same questions
5. **Score everything** with the evaluation framework

###  


####  Automated Evaluation Script

We have one script that:
- Loads questions from CSV
- Runs each retriever mode
- Collects all metrics (correctness, relevance, latency, tokens)
- Saves results to CSV + logs to Comet ML
- Produces summary statistics and comparison tables

### Expected Output (Tables for the Report)

**Table 1: Indexing Cost Comparison**
| Pipeline | Time (min) | LLM Calls | Tokens Used | Est. Cost ($) |
|---|---|---|---|---|
| Full GraphRAG | ? | ? | ? | ? |
| LazyGraphRAG | ? | 0 | 0 | $0 |

**Table 2: Retrieval Quality (avg over N questions)**
| Retriever | Correctness ↑ | Context Relevance ↑ | Latency (s) ↓ | Tokens/Query ↓ |
|---|---|---|---|---|
| Vanilla RAG | ? | ? | ? | ? |
| Global | ? | ? | ? | ? |
| Local | ? | ? | ? | ? |
| Lazy | ? | ? | ? | ? |
| Hybrid | ? | ? | ? | ? |

**Table 3: Cost-Accuracy Frontier**
| Retriever | Correctness | Cost per Query ($) | Cost-Efficiency Ratio |
|---|---|---|---|
| ... | ... | ... | Correctness / Cost |

---

## Part 2: Interactive Web Dashboard (The Demo)

### 2.1 Architecture

```
┌─────────────────────────────────────────────────────┐
│                   Frontend (React/Next.js)           │
│  ┌──────────┐  ┌──────────────┐  ┌───────────────┐  │
│  │ Query    │  │ Graph Viz    │  │ Comparison    │  │
│  │ Panel    │  │ (D3/vis.js)  │  │ Dashboard     │  │
│  └──────────┘  └──────────────┘  └───────────────┘  │
└──────────────────────┬──────────────────────────────┘
                       │ REST API
┌──────────────────────┴──────────────────────────────┐
│                 Backend (FastAPI)                     │
│  ┌─────────┐  ┌───────────┐  ┌──────────────────┐   │
│  │ /search │  │ /graph    │  │ /evaluation      │   │
│  │ endpoint│  │ endpoint  │  │ results endpoint │   │
│  └─────────┘  └───────────┘  └──────────────────┘   │
└──────────────────────┬──────────────────────────────┘
                       │
┌──────────────────────┴──────────────────────────────┐
│            Existing Pipeline Code                │
│  GraphRAG Pipeline + Retrievers + Neo4j + LLMs      │
└─────────────────────────────────────────────────────┘
```

### 2.2 Dashboard Pages

#### Page 1: **Query Explorer**
- Text input for medical questions
- Mode selector: Global / Local / Lazy / Hybrid / Vanilla / **All (side-by-side)**
- Shows: answer, latency, token count, cost estimate
- "Compare All Modes" button → runs all 5 and shows results side-by-side

#### Page 2: **Knowledge Graph Viewer**
- Interactive graph visualization of entities and relationships
- Click an entity → see its connections, community, source chunks
- Filter by entity type, community, relationship type
- Shows community detection results with colored clusters

#### Page 3: **Evaluation Dashboard**
- Charts from evaluation results (loaded from CSV/Comet):
  - Bar chart: Correctness by retriever mode
  - Scatter plot: Cost vs Accuracy frontier
  - Box plot: Latency distribution per mode
  - Table: Per-question comparison across modes
- Pipeline health: index stats (entities, relations, communities, chunks)

#### Page 4: **Pipeline Monitor**
- Index pipeline status and step times
- LLM usage: total tokens, cost estimate, RPM
- Neo4j database stats


---
