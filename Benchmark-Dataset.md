# Evaluation Datasets

## Overview

To benchmark the RAG pipeline, we prepared two long-document test datasets derived
from the **NarrativeQA** corpus. Each dataset consists of a source document and two
separate question sets (global and local), totalling 30 questions each.
These datasets are intended for use in the evaluator's `custom` question source
mode and will be used to compare retriever performance (global, local, RAG, lazy,
PPR, etc.) in our presentation.

---

## Source: NarrativeQA

[NarrativeQA](https://huggingface.co/datasets/deepmind/narrativeqa) is a reading
comprehension dataset published by DeepMind. It contains ~1,500 long documents —
novels and movie scripts sourced from Project Gutenberg and the Internet Movie
Script Database (IMSDb) — paired with human-written question-answer pairs.

We streamed the dataset via HuggingFace and selected two documents that:

- Are approximately 70–100 pages in length
- Have a good mix of factoid (local) and synthesis (global) questions

---

## Test Documents

### 1. Drag Me to Hell (2009)

| Property | Value |
|----------|-------|
| **Type** | Movie script |
| **Source** | IMSDb via NarrativeQA |
| **Length** | ~93 pages (140,000 chars) |
| **Document file** | `narrativeqa_drag_me_to_hell.txt` |

*Drag Me to Hell* is a 2009 supernatural horror film directed by Sam Raimi. The
story follows Christine Brown, a loan officer who denies an extension to an elderly
woman and is subsequently cursed by her. The script is dense with character
motivation, moral cause-and-effect, and a clear narrative arc — making it a strong
candidate for testing both local retrieval (specific events, objects, characters)
and global retrieval (motivations, consequences, themes).

**Question files:**

| File | Count | Origin |
|------|-------|--------|
| `narrativeqa_drag_me_to_hell_global.csv` | 30 | 13 from NarrativeQA + 17 LLM-generated |
| `narrativeqa_drag_me_to_hell_local.csv` | 30 | 17 from NarrativeQA + 13 LLM-generated |

---

### 2. E.T. the Extra-Terrestrial (1982)

| Property | Value |
|----------|-------|
| **Type** | Movie script |
| **Source** | IMSDb via NarrativeQA |
| **Length** | ~67 pages (101,000 chars) |
| **Document file** | `narrativeqa_et_script.txt` |

*E.T. the Extra-Terrestrial* is a 1982 Steven Spielberg science fiction film. The
script follows a young boy named Elliot who befriends a stranded alien. The story
involves a psychic bond between the two characters, a government pursuit, and an
emotionally layered resolution — offering rich material for synthesis-level global
questions about character relationships and narrative themes.

**Question files:**

| File | Count | Origin |
|------|-------|--------|
| `narrativeqa_et_global.csv` | 30 | 19 from NarrativeQA + 11 LLM-generated |
| `narrativeqa_et_local.csv` | 30 | 21 from NarrativeQA + 9 LLM-generated |

---

## Question Types

| Type | Description | Retriever target |
|------|-------------|-----------------|
| **Local** | Factoid questions answerable from a single passage (specific characters, objects, events, numbers) | `local`, `rag`, `lazy` |
| **Global** | Synthesis questions requiring understanding across multiple sections (motivations, themes, cause-effect arcs) | `global`, `ppr` |


