
##  Evaluation Pipeline


### Phase 1: Question Generation

Three sources for QA pairs:

**A. Auto-generation** (`QuestionGenerator`): Dual-strategy pipeline:
- **Global questions** (50%): MAP-REDUCE summarization. Split document into ~8000-char windows → LLM summarizes each → concatenate all summaries → LLM generates cross-cutting questions
- **Local questions** (50%): Split into 1000-char chunks (matching ingestion pipeline) → for each chunk, LLM generates pinpoint factual questions

**B. CSV upload**: Parse user-provided CSV and use users' questions.

### Phase 2: Retrieval + Answer Generation

For each `search_type` selected (can evaluate multiple simultaneously):
1. For each QA pair, call `GraphRAGSearchClient.query(question, search_type)`
2. Returns: `answer`, `retrieved_contexts`, `latency_ms`, `prompt_tokens`, `completion_tokens`, `reasoning`

### Phase 3: LLM-as-Judge Scoring

**Class**: `LLMJudge` (uses `gpt-4o-mini` by default)

For each question, the judge evaluates two dimensions:
- **Answer Correctness (0-10)**: How correct/complete is the RAG answer vs ground truth?
- **Context Relevance (0-10)**: How helpful are the retrieved contexts for answering?

The judge receives: question, ground truth, RAG answer, and retrieved contexts.

### Phase 4: Aggregation & Storage

Per search type:
- `avg_answer_correctness`, `avg_context_relevance`, `avg_latency_ms`, `total_tokens`

All results stored in PostgreSQL:
- `evaluation_jobs` — job metadata
- `evaluation_results` — aggregated per search type
- `qa_pairs` — individual questions
- `qa_evaluations` — per-question scores, answers, reasoning, and retrieved contexts

---