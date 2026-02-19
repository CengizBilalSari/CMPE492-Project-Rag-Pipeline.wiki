# MedReason: Eliciting Factual Medical Reasoning Steps in LLMs via Knowledge Graphs

## Executive Summary
- **MedReason** is a novel framework and large-scale dataset (32,682 samples) designed to improve the factual accuracy and explainability of medical problem-solving in Large Language Models (LLMs).
- By integrating a structured **Medical Knowledge Graph (KG)**, the pipeline converts standard clinical QA pairs into verifiable "thinking paths," ensuring that model reasoning is grounded in established medical evidence rather than prone to hallucinations.

---

## The Problem

### The Limitations of Current Medical LLMs
* **Hallucinations in General Models:** General-purpose LLMs (like GPT-4o) often generate medical reasoning containing factual errors.For example, a model might incorrectly suggest a treatment is ineffective despite clinical evidence to the contrary.
***Scarcity of High-Quality CoT Data:** Developing advanced reasoning requires Chain-of-Thought (CoT) data.While math and coding datasets are abundant, high-quality, step-by-step medical reasoning data is scarce and difficult to scale via human annotation.
* **Lack of Quality Filtering:** Existing distillation methods often fail to verify if the generated reasoning logically leads to the correct answer.

### The Solution: Factual Guidance
The authors argue that **Knowledge Graph (KG) integration** is essential to provide:
1.  **Logical Coherence:** Ensuring every reasoning step follows a valid medical path.
2.  **Clinical Validity:** Grounding the model's "thought process" in established medical facts.
---

## The Data Generation Pipeline


The MedReason pipeline follows a structured three-stage process to transform raw QA pairs into reliable CoT data.

### Stage I: Medical Entity Extraction and Mapping
1.  **Extraction:** An LLM identifies medical entities (symptoms, diseases, drugs) from a question and its answer.
2.  ** A text embedding model is used to encode each entity e ∈ E(Generated entity set)
and compute its similarity with the node embeddings in the KG. Top-k similar nodes create the set S which will be used at the next step.
3.  **Mapping to PrimeKG:** These entities are mapped to nodes in the **PrimeKG** (a high-quality medical knowledge graph) using a three-tier approach:
    * **Step 1 (Exact Match):** Direct string matching.
    * **Step 2 (Similarity Match):** Using text embeddings to find matches with a similarity score > 0.85.
    * **Step 3 (LLM Selection):** If steps 1 and 2 fail, an LLM analyzes the context to select the most relevant node from a candidate set.

### Stage II: Paths Searching and Pruning
* **Path Discovery:** The system identifies the **shortest paths** in the KG that connect question entities to answer entities. Shortest paths are used to avoid "overthinking" and maintain concise logic.
* **Pruning:** Since a KG may have many irrelevant paths of the same length, an LLM prunes those that do not relate to the specific clinical context of the question.

### Stage III: CoT Generation and Quality Filtering
* **Grounded Generation:** The pruned KG paths serve as "scaffolds." The LLM is instructed to elaborate on these paths to create a detailed, medically grounded explanation.
* **Consistency Check:** To ensure quality, a second LLM attempts to answer the original question using *only* the generated CoT.
* **Final Filtering:** Only samples that successfully lead to the correct ground-truth answer are retained in the final dataset.


<img width="1282" height="308" alt="Ekran görüntüsü 2026-02-19 150806" src="https://github.com/user-attachments/assets/db912237-c5aa-4434-b284-f4cf6f386a3e" />


---

## Results and Performance

The researchers fine-tuned various 7B and 8B models using the MedReason dataset, resulting in **MedReason-8B**.

### Key Performance Metrics
| Benchmark Type | Model | Improvement / Status |
| :--- | :--- | :--- |
| **Clinical Tasks** | MedReason-8B | **State-of-the-Art (SOTA)** among 7-8B models. |
| **MedBullets (op4)** | MedReason-8B | 57.5% Accuracy (outperforms Huatuo-o1-RL-8B)]. |
| **DeepSeek-Distill-8B** | SFT w/ MedReason | **+7.7% gain** on challenging clinical datasets. |
| **General Med QA** | Llama 3.1-8B | **+5.4% average gain** across 7 benchmarks. |

### Expert Verification
Licensed clinicians from seven specialties (including Cardiology, Oncology, and Neurology) compared MedReason against competing datasets.
* **Unanimous Preference:** 100% of Gastroenterology experts preferred MedReason's reasoning: .
* **High Accuracy:** Experts in Dermatology and Oncology showed over 80% preference for MedReason due to its precision and clarity.

---

## Technical Requirements and Data Stats
* **Total Raw QA Pairs:** 55,071 
* **Final Quality-Filtered Dataset:** 32,682 samples
* **KG Source:** PrimeKG 
* **LLM for Generation:** GPT-4o (via Azure) 
* **Computational Cost:** Approximately $3,600 in API usage

---

##  Conclusion
The MedReason framework demonstrates that **Knowledge Graphs** are a critical missing link in medical AI. By using KGs to anchor the reasoning process, the authors successfully mitigated hallucinations and created a model (MedReason-8B) that provides superior clinical utility compared to general-purpose and even some specialized medical models.

---
