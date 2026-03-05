```mermaid
graph TD
    subgraph Data Sources
        A[(PrimeKG Dataset)]
        B[Medical Textbooks / PDFs]
    end

    subgraph Data Processing Pipeline
        C[Text Segmentation / Chunking]
        D[Entity & Relation Extraction / LLM Extractor]
        E[Entity Resolution / UMLS Linking]
    end

    subgraph Storage Layer
        F[(Graph Database / Neo4j)]
        G[(Vector Database / ChromaDB)]
    end

    subgraph Retrieval & Generation
        H[User Medical Query]
        I[Query Analysis & Keyword Extraction]
        J[Subgraph Retrieval]
        K[Semantic Search / Vector Retrieval]
        L[Context Fusion / Prompt Construction]
        M((Large Language Model / LLM))
        N[Grounded Medical Response]
    end

    %% Data Flow
    A -->|Base Medical Graph| F
    B --> C
    C --> D
    C -->|Text Vectors| G
    D --> E
    E -->|New Nodes & Edges| F

    %% Query Flow
    H --> I
    I --> J
    I --> K
    F -.->|Structured Facts| J
    G -.->|Rich Text Context| K
    J --> L
    K --> L
    L --> M
    M --> N

```
