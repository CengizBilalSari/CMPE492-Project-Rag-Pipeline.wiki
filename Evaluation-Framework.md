# RAG Evaluation Pipeline — Technical Documentation

## 1. Overview

This evaluation framework provides an end-to-end pipeline for measuring the quality of a Retrieval-Augmented Generation (RAG) system. It operates in **two distinct phases**:

| Phase | Script | Purpose |
|-------|--------|---------|
| **Phase 1 — QA Generation** | `qa_generation.py` | Automatically generates a question-answer library from source documents |
| **Phase 2 — RAG Evaluation** | `run_evaluation.py` | Queries the RAG system with those questions and scores the responses |

Both phases log their outputs (parameters, tables, metrics) to **Comet ML** for experiment tracking and reproducibility.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        PHASE 1: QA GENERATION                         │
│                                                                       │
│   Source Document ──► Loader ──► Splitter ──► LLM Generator           │
│        (.txt/.pdf/.docx)    (chunks)    (persona-based Q&A pairs)     │
│                                              │                        │
│                                              ▼                        │
│                                       qa_library.csv ──► Comet ML     │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│                       PHASE 2: RAG EVALUATION                         │
│                                                                       │
│   qa_library.csv (from Comet) ──► RAG System ──► LLM Judge            │
│                                   (or Mock)     (scores each Q&A)     │
│                                                      │                │
│                                                      ▼                │
│                                          evaluation_results.csv       │
│                                             + Comet ML metrics        │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Project Structure

```
evaluation_framework/
├── qa_generation.py            # Entry point for Phase 1
├── run_evaluation.py           # Entry point for Phase 2
├── requirements.txt            # Python dependencies
├── .env                        # API keys (OPENAI_API_KEY, GROQ_API_KEY, COMET_API_KEY)
├── your_data.txt               # Example source document
├── qa_library.csv              # Generated Q&A library (Phase 1 output)
├── evaluation_results.csv      # Evaluation results (Phase 2 output)
│
├── core/
│   ├── models.py               # Data classes: QAEntry, PipelineConfig, EvalConfig
│   ├── pipeline.py             # EvaluationPipeline — orchestrates Phase 1
│   ├── generator.py            # QuestionLibraryGenerator — LLM-powered Q&A generation
│   ├── evaluator.py            # RAGEvaluator, LLMJudge, MockRAGClient
│   ├── rag.py                  # RAGClient — HTTP client for real RAG endpoints
│   └── csv_writer.py           # CSVWriter — serialises QAEntry list to CSV
│
├── loaders/
│   └── registry.py             # File loaders: TXT, PDF, DOCX + LoaderRegistry
│
├── splitters/
│   └── splitters.py            # Text splitters: Token, Character, Sentence
│
└── tracking/
    └── comet_logger.py         # CometLogger — Comet ML experiment tracking wrapper
```

---

## 3. Phase 1 — Question-Answer Generation

### 3.1 Goal

Generate a diverse, high-quality library of question-answer pairs from a source document. These Q&A pairs serve as the **ground-truth benchmark** for evaluating the RAG system.

### 3.2 Pipeline Steps

```
Source Document ──► Document Loader ──► Text Splitter ──► Question Generator ──► CSV + Comet
```

**Step 1 — Document Loading** (`loaders/registry.py`)

The `LoaderRegistry` selects the appropriate loader based on file extension:

| Extension | Loader | Library |
|-----------|--------|---------|
| `.txt`, `.md` | `TxtLoader` | Built-in Python |
| `.pdf` | `PdfLoader` | PyMuPDF (`fitz`) |
| `.docx` | `DocxLoader` | `python-docx` |

**Step 2 — Text Splitting** (`splitters/splitters.py`)

The loaded text is split into manageable chunks. Three strategies are available:

| Splitter Type | Class | Description |
|---------------|-------|-------------|
| `token` | `TokenSplitter` | Splits by token count (via `tiktoken`) |
| `char` | `CharSplitter` | Splits by character count |
| `sentence` | `SentenceSplitter` | Splits at sentence boundaries using recursive separators |

Configurable parameters:
- `chunk_size` — maximum size of each chunk (default: 300 tokens)
- `chunk_overlap` — overlap between consecutive chunks (default: 50 tokens)

**Step 3 — LLM-Powered Question Generation** (`core/generator.py`)

For each chunk, the `QuestionLibraryGenerator` makes **two LLM calls**:

1. **Persona Generation** — Generates `K` distinct user personas that represent a realistic cross-section of potential users for the given content.

2. **Q&A Pair Generation** — Using the chunk content and the generated personas, produces `N` tasks × `M` Q&A pairs. The prompt enforces:
   - All questions must be answerable **only from the corpus content**
   - Answers must be derived **strictly from the corpus**
   - Personas influence **question style** (e.g., technical vs. simple), not topic
   - Question types are varied across three categories:
     - **Global** — High-level synthesis or thematic questions
     - **Local Direct** — Questions connecting 2–3 specific entities or sections
     - **One Fact** — A pinpoint lookup of a single, specific detail

### 3.3 Configuration (`PipelineConfig`)

| Parameter | Default | Description |
|-----------|---------|-------------|
| `chunk_size` | 300 | Maximum size per chunk |
| `chunk_overlap` | 50 | Overlap between consecutive chunks |
| `splitter_type` | `"token"` | Splitting strategy (`token`, `char`, `sentence`) |
| `llm_provider` | `"groq"` | LLM provider (`openai`, `groq`) |
| `llm_model` | `"llama-3.3-70b-versatile"` | Model name |
| `personas_k` | 3 | Number of personas to generate |
| `tasks_n` | 2 | Number of high-level tasks per chunk |
| `qas_m` | 2 | Number of Q&A pairs per task |
| `output_csv_path` | `"qa_library.csv"` | Output file path |

### 3.4 Output Format — `qa_library.csv`

| Column | Description |
|--------|-------------|
| `question_type` | `Global`, `Local Direct`, or `One Fact` |
| `source` | Model name that generated the Q&A |
| `question` | The generated question |
| `answer` | The ground-truth answer |
| `persona` | The user persona used for generation |
| `task` | The high-level task the Q&A belongs to |
| `chunk_id` | Index of the source chunk |
| `chunk` | The full text of the source chunk |
| `file_path` | Path to the source document |
| `retrieved_contexts` | JSON array (empty during generation) |

### 3.5 Running Phase 1

```bash
python qa_generation.py
```

This will:
1. Load the source document (`your_data.txt`)
2. Split it into chunks
3. Generate Q&A pairs for each chunk
4. Write results to `qa_library.csv`
5. Log configuration and tables to a new Comet ML experiment

---

## 4. Phase 2 — RAG System Evaluation

### 4.1 Goal

Evaluate the RAG system's performance by querying it with the generated Q&A library and scoring the responses using an **LLM-as-a-Judge** approach.

### 4.2 Pipeline Steps

```
QA Library (Comet) ──► RAG Query ──► LLM Judge ──► Scores ──► CSV + Comet
```

**Step 1 — Load QA Library from Comet** (`tracking/comet_logger.py`)

The evaluator downloads `qa_library.csv` from a previous Comet experiment using the `QA_EXPERIMENT_KEY` environment variable. This ensures the evaluation uses the exact same Q&A set that was generated and logged.

**Step 2 — Query the RAG System** (`core/evaluator.py`, `core/rag.py`)

Two modes are supported:

| Mode | Condition | Description |
|------|-----------|-------------|
| **Real RAG Endpoint** | `rag_endpoint_url` is set | Sends HTTP requests to the actual RAG API |
| **Mock RAG** | `rag_endpoint_url` is `None` | An LLM simulates a RAG system's response |

The `RAGClient` (real mode) supports flexible response parsing — it recognizes `contexts`, `documents`, or `results` keys in the JSON response, as well as `answer` and `token_usage` fields.

**Step 3 — LLM-as-a-Judge Scoring** (`core/evaluator.py`)

Each Q&A pair is evaluated by the `LLMJudge` on **two dimensions** in a single LLM call:

| Metric | Scale | Description |
|--------|-------|-------------|
| **Answer Correctness** | 0–10 | How correct and complete is the RAG answer compared to the ground truth |
| **Context Relevance** | 0–10 | How helpful are the retrieved contexts for answering the question |

**Scoring rubric:**

```
Answer Correctness:
  0  — Completely wrong or irrelevant
  5  — Partially correct, missing key details
  10 — Fully correct and complete

Context Relevance:
  0  — Contexts are completely irrelevant to the question
  5  — Some contexts are relevant but key information is missing
  10 — Contexts contain all the information needed to answer correctly
```

For each evaluation, the judge also returns a brief textual **reason** explaining the score.

### 4.3 Configuration (`EvalConfig`)

| Parameter | Default | Description |
|-----------|---------|-------------|
| `comet_workspace` | `"cmpe492-team"` | Comet workspace name |
| `comet_project` | `"cmpe492-rag-pipeline-evaluation-tool"` | Comet project name |
| `comet_experiment_key` | `None` | Key of the QA-generation experiment to pull from |
| `rag_endpoint_url` | `None` | URL of the RAG API (`None` = mock mode) |
| `rag_http_method` | `"post"` | HTTP method for the RAG endpoint |
| `rag_top_k` | 5 | Number of documents to retrieve |
| `llm_provider` | `"openai"` | LLM provider for judging |
| `llm_model` | `"gpt-4o"` | Model for judging |
| `output_csv_path` | `"evaluation_results.csv"` | Output file path |

### 4.4 Output Format — `evaluation_results.csv`

| Column | Description |
|--------|-------------|
| `question` | The original question |
| `ground_truth_answer` | The expected correct answer |
| `rag_answer` | The RAG system's response |
| `retrieved_contexts` | JSON array of retrieved context passages |
| `answer_correctness_score` | Score from 0 to 10 |
| `answer_correctness_reason` | Textual justification for the score |
| `context_relevance_score` | Score from 0 to 10 |
| `context_relevance_reason` | Textual justification for the score |
| `latency_ms` | Response time in milliseconds |
| `prompt_tokens` | Number of prompt tokens used |
| `completion_tokens` | Number of completion tokens used |
| `total_tokens` | Total token usage |
| `question_type` | Question type (`Global`, `Local Direct`, `One Fact`) |
| `source` | Source model of the Q&A |
| `persona` | The persona used in generation |
| `task` | The task the Q&A belongs to |
| `chunk_id` | Index of the source chunk |

### 4.5 Aggregate Metrics

After all questions are evaluated, the framework computes aggregate statistics:

| Metric | Description |
|--------|-------------|
| `avg_answer_correctness` | Mean answer correctness across all questions |
| `avg_context_relevance` | Mean context relevance across all questions |
| `avg_latency_ms` | Mean response latency in milliseconds |
| `total_prompt_tokens` | Sum of all prompt tokens used |
| `total_completion_tokens` | Sum of all completion tokens used |
| `total_tokens` | Sum of all tokens used |
| `num_questions` | Total number of evaluated questions |

### 4.6 Running Phase 2

```bash
# Set the experiment key from Phase 1
set QA_EXPERIMENT_KEY=<your-comet-experiment-key>

python run_evaluation.py
```

This will:
1. Download the QA library from the specified Comet experiment
2. Query the RAG system (or mock) with each question
3. Score each response using the LLM judge
4. Write detailed results to `evaluation_results.csv`
5. Log evaluation results and aggregate metrics to a new Comet experiment

---

## 5. Experiment Tracking with Comet ML

Both phases use the `CometLogger` wrapper to log experiments:

| What is Logged | Phase 1 | Phase 2 |
|----------------|---------|---------|
| Pipeline configuration | ✅ | ✅ |
| QA library table | ✅ | — |
| Evaluation results table | — | ✅ |
| Aggregate metrics | — | ✅ |

The Comet experiments allow:
- **Comparison** of different configurations side-by-side
- **Reproducibility** by linking the exact QA library used in evaluation
- **Tracking** performance over time as the RAG system evolves

---

## 6. Environment Setup

### 6.1 Required API Keys (`.env`)

```env
OPENAI_API_KEY=sk-...          # Required if using OpenAI as LLM provider
GROQ_API_KEY=gsk-...           # Required if using Groq as LLM provider
COMET_API_KEY=...              # Required for experiment tracking
```

### 6.2 Dependencies

```
openai==2.17.0
tiktoken==0.11.0
python-dotenv==1.2.1
requests==2.32.5
pymupdf==1.26.7
python-docx==1.2.0
comet-ml==3.55.0
groq==0.30.0
langchain-text-splitters>=0.3.0
```

Install with:

```bash
pip install -r requirements.txt
```

---

## 7. Supported LLM Providers

| Provider | Models | Use Case |
|----------|--------|----------|
| **OpenAI** | `gpt-4o` and others | Higher quality, higher cost |
| **Groq** | `llama-3.3-70b-versatile` and others | Faster inference, lower cost |

The provider is configurable in both `PipelineConfig` (Phase 1) and `EvalConfig` (Phase 2) via the `llm_provider` and `llm_model` parameters.
