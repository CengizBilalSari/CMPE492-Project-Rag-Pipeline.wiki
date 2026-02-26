# Meeting: Retrieval-Augmented Generation (Medical Domain)

**Date:** February 26, 2026  
**Time:** 21:00 - 22:00

**Project Title:** Retrieval-Augmented Generation Systems and Their Optimizations in the Medical Domain

---

## 👥 Attendees
* Cengiz Bilal Sarı
* Yüksel Eren Şen
* Burak Korkmaz

---

## 📌 Key Topics & Decisions

* **Vertex AI:** For the initial phase, instead of deploying custom LLM models, we will utilize Vertex AI free credits. While there are known issues regarding rate limits, the system is available for use; Eren has provided the necessary keys.
* **Medicine Books:** Burak reviewed several English medicine books, detailing challenges regarding their classification, structure, and potential for graph-based representation.
* **Global Community Retriever Pipeline:** Cengiz explained the implementation of the global community retriever and the graph generation pipeline in Neo4j ( it is on main branch for now). Initial tests were conducted using OpenAI api for LLMs, and both community graph generation and query retrieval are functional.

---

## ✅ Action Items

* **Cengiz:**
    * Conduct tests on the global community retriever.
    * Refine and adjust the logging components of the codebase.
    * Implement the local retriever into the existing system.

* **Burak:** * Research the classification and graph creation methodologies for medicine books.
    * Test graph creation using the Vertex AI credentials provided by Eren.

* **Eren:**
    * Perform high-load testing on Vertex AI and investigate rate limit thresholds.
    * Try Vertex AI with the global community retriever (including local Neo4j graph creation).

---