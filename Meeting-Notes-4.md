# Meeting: Retrieval-Augmented Generation (Medical Domain)

**Date:** February 12, 2026  
**Time:** 21:00 – 23:50  
**Project Title:** Retrieval-Augmented Generation Systems and Their Optimizations in the Medical Domain

---

## 👥 Attendees
* Cengiz Bilal Sarı
* Yüksel Eren Şen
* Burak Korkmaz
* Bahri Atay Özgövde

---

## 📌 Key Topics & Decisions

* **Medical GraphRAG Literature Review:** Conducted a detailed analysis of the "Medical GraphRAG" paper and discussed its implications for our project.
* **Harvard Dataset Evaluation:** Discussed the potential use of the Harvard dataset, focusing on its structure and existing literature.
* **Microsoft GraphRAG Framework:** Evaluated the architectural claims of Microsoft GraphRAG, specifically focusing on how community detection improves retrieval.
* **Algorithm Logic:** Explored the mechanics of community detection within knowledge graphs, specifically the **Leiden** and **Louvain** algorithms.
* **Dataset Structuring:** Explored the possibility of utilizing **MedQA** in a multiple-choice format to better align with specific RAG evaluation metrics.

---

## ✅ Action Items

* **Burak:**
    * Analyze the **MedQA dataset** to determine which sections are suitable for multiple-choice formatting.
    * Investigate the technical requirements for processing the dataset in a structured question-answer format.

* **Cengiz:**
    * Verify the density of **textual features** in the Harvard dataset; specifically, check if features are provided for all nodes or only a subset.
    * Conduct a literature review on **Google Scholar** to identify other papers and benchmarks that have utilized the Harvard dataset.
    * Examine the configuration of the neo4j and its comparison to GraphRag from Microsoft.


* **Eren:**
    * Perform an initial implementation/test run of the **Microsoft GraphRAG** framework.
    * Deep dive into the **Leiden and Louvain algorithms** to understand their role in community detection for graph-based RAG.
    * Investigate and document the necessary **Neo4j pipeline configurations** for the project.