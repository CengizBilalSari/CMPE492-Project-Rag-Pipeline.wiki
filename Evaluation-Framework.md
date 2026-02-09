# Evaluation Framework

This  implementation contains a modular evaluation framework for generating QA pairs from documents, optionally calling a RAG endpoint, and logging outputs to CSV and Comet.

## Current Situation
**The question generation part is implemented, the evaluation step with the appropriate metrics will be added.**
## Quick Start

1) Create or activate a virtual environment.
2) Install dependencies:

```bash
python -m pip install -r requirements.txt
```

3) Set environment variables in `.env`:

```
OPENAI_API_KEY=your_key
COMET_API_KEY=your_key
```

4) Update `Code/testing_tools/evaluation_framework/evaluation.py`:
   - `WORKSPACE` / `PROJECT`
   - `PipelineConfig` fields (chunking, model, optional RAG endpoint)
   - Input file path (currently `your_data.txt`)

5) Run:

```bash
python evaluation
```

Outputs:
- `qa_library.csv` in the same folder
- Comet table `qa_library.csv` with the CSV contents

## Folder Structure

```
evaluation_framework/
  evaluation.py                         # Entry point
  requirements.txt
  README.md
  core/
    models.py                  # Data models and config
    generator.py               # Persona/task/question generation
    pipeline.py                # Orchestration
    rag.py                     # RAG HTTP client
    csv_writer.py              # CSV schema + write
  loaders/
    registry.py                # Loaders for txt/pdf/docx
  splitters/
    splitters.py               # Token/char/sentence splitters
  tracking/
    comet_logger.py            # Comet integration
```

## Configuration Notes

- **Loader** is chosen by file extension: `.txt`, `.md`, `.pdf`, `.docx`.
- **Splitter** can be `token`, `char`, or `sentence`.
- **RAG**: set `rag_endpoint_url` in `PipelineConfig` (optional).

## CSV Columns

`question_type`, `source`, `question`, `answer`, `persona`, `task`, `chunk_id`, `chunk`, `file_path`, `retrieved_contexts`

## Troubleshooting
- If Comet doesn’t log, confirm `COMET_API_KEY` is set.