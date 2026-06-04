```mermaid

erDiagram

    %% =====================
    %% DOCUMENTS
    %% =====================

    documents ||--o{ evaluation_jobs : evaluated_by
    documents ||--o{ pipeline_runs : processed_in

    %% =====================
    %% EVALUATION JOBS
    %% =====================

    evaluation_jobs ||--o{ qa_pairs : generates

    evaluation_jobs ||--o{ evaluation_results : produces

    evaluation_jobs ||--o{ qa_evaluations : creates

    qa_pairs ||--o{ qa_evaluations : evaluated_in


    %% =====================
    %% TABLES
    %% =====================

    documents {
        uuid id PK
        string chat_id
        string name
        string path
        string content_type
        timestamp created_at
    }

    evaluation_jobs {
        uuid id PK
        uuid document_id FK
        string status
        string provider
        string model
        text[] search_types
        float progress
        timestamp completed_at
    }

    qa_pairs {
        uuid id PK
        uuid job_id FK
        text question
        text ground_truth
        string source
    }

    evaluation_results {
        uuid job_id FK
        string search_type
        float accuracy
        float relevance
        float latency
        float token_cost
    }

    qa_evaluations {
        uuid qa_pair_id FK
        uuid job_id FK

        string search_type

        float correctness_score
        float relevance_score

        float latency_ms

        int prompt_tokens
        int completion_tokens
        int total_tokens
    }

    pipeline_runs {
        uuid id PK
        uuid document_id FK

        string status

        jsonb config
        jsonb step_times
        jsonb llm_usage
        jsonb neo4j_stats

        timestamp completed_at
    }

```