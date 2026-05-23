# System Architecture — Poster Diagram

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '11px', 'lineColor': '#1e293b', 'primaryColor': '#dbeafe'}, 'flowchart': {'nodeSpacing': 14, 'rankSpacing': 35, 'curve': 'basis', 'padding': 8}}}%%
flowchart TD
    subgraph DOCKER["Docker Compose Environment"]

        UI["React + Vite Dashboard"]

        subgraph PIPE["Pipeliner Service · FastAPI :8000"]
            direction TB
            P1["1. Chunking · 6 strategies"] --> P2["2. Entity Extraction · LLM → JSON"]
            P2 --> P3["3. Entity Resolution · KNN+WCC+LLM"]
            P3 --> P4["4. Embedding · Sentence-Transformers"]
            P4 --> P5["5. Community Detection · Louvain/Leiden"]
            P5 --> P6["6. Community Summarization · LLM → text"]
        end

        subgraph EVAL["Evaluator Service · FastAPI :8001"]
            direction TB
            E1["QA Generation · auto/csv/manual"]
            E1 --> E2["Multi-Mode Retrieval\nglobal · local · ppr · rag · ms-graphrag"]
            E2 --> E3["LLM-as-Judge · correctness · relevance"]
        end

        subgraph DATA["Data Stores"]
            direction LR
            NEO[("Neo4j+GDS\n6 node types\n6 edge types")]
            PG[("PostgreSQL\n6 tables")]
            VOL[("Parquet\nMS-GraphRAG")]
        end

        LLM["LLM Provider · OpenAI / Ollama / LMStudio"]
    end

    UI ==>|"WebSocket"| PIPE
    UI ==>|"REST"| EVAL
    PIPE ==>|"Cypher writes"| NEO
    PIPE ==>|"SQL"| PG
    PIPE ==>|"index output"| VOL
    EVAL ==>|"Cypher+GDS reads"| NEO
    EVAL ==>|"SQL"| PG
    EVAL ==>|"parquet reads"| VOL
    PIPE -.->|"prompts"| LLM
    EVAL -.->|"prompts"| LLM
    PIPE -- "generates graph\nthat Evaluator\nretrieves from" --> EVAL

    style DOCKER fill:#f1f5f9,stroke:#475569,stroke-width:2px,color:#1e293b
    style PIPE fill:#dbeafe,stroke:#2563eb,stroke-width:2px
    style EVAL fill:#fef3c7,stroke:#d97706,stroke-width:2px
    style DATA fill:#dcfce7,stroke:#16a34a,stroke-width:2px
    style UI fill:#3b82f6,color:#fff,stroke:#1d4ed8,stroke-width:2px
    style LLM fill:#f59e0b,color:#fff,stroke:#b45309,stroke-width:2px

    linkStyle 0,1,2,3,4,5,6,7,8,9,10,11,12 stroke:#1e293b,stroke-width:2.5px
    linkStyle 13,14 stroke:#b45309,stroke-width:1.5px,stroke-dasharray:5
    linkStyle 15 stroke:#7c3aed,stroke-width:2.5px
```
