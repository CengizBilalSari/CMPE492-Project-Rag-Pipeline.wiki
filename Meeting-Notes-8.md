# Meeting: Retrieval-Augmented Generation (Medical Domain)

**Date:** March 12, 2026  
**Time:** 21:00 - 22:00


---

## 👥 Attendees
* Cengiz Bilal Sarı
* Yüksel Eren Şen
* Bahri Atay Özgövde
---

## 📌 Key Topics & Decisions

* **vLLMs on GCP or Lightning** :  Qwen model is tried on GCP ,  Lightning part is discussed, it will be tried too. We got bad latency with Qwen on GCP.
* **Project path**  : We will decrease the effect of medical domain and focus on retrievers, the project path is given at [here](https://github.com/CengizBilalSari/CMPE492-Project-Rag-Pipeline/wiki/Project-Path)

---

## ✅ Action Items

* **Burak**: 
    * Search on [mteb](https://github.com/embeddings-benchmark/mteb) and [medqa](https://github.com/jind11/MedQA), what does mteb do, look at their source unstructured files, if we have source txt or pdf (etc.) files and also question dataset for them, we can sample some files and questions for those files and build on evaluation framework on those files. Put the appropriate questions and Source files into the repo. ( You can edit the evaluation framework if needed)
* **Cengiz**: 
    * The pipeline can be broken at any step, try to make it more modular, we should be able to continue from the any step in the pipeline (at least some kind of modularity).
    * Try the LLMs that Eren put to Lightning for graph generation and retrieve, check their latency and concurrency.
* **Eren**: 
    * Search the models suitable for graph generation and for the end of the RAG pipeline for answering, and also for testing purposes (Answer accuracy, relevance etc). Different models can be used for three different parts I described.
    * Create an account at Lightning, put the LLMs decided for the pipeline.

- At the end of the week, we need to have  ready LLMs with reasonable latency and concurrency, more modular pipeline code that can be re-runnable, and the "Unstructured data" and "question set for that data"  for the experiments.