# 1. INTRODUCTION

Standard RAG retrieves document chunks via flat vector similarity—sufficient for simple look-ups but naive in production: it cannot capture entity relationships, fails on multi-hop reasoning, and lacks structural domain understanding. GraphRAG addresses this through knowledge graphs and graph-aware retrieval, but its heavy LLM usage for extraction, community detection, and summarisation makes cost optimisation an open challenge. Our system evaluates and compares RAG and GraphRAG architectures within a user-specified domain, offering multiple retrievers and graph types so users can **select the best-fit pipeline** while monitoring cost, latency, and answer quality.

# 2. PROBLEM DEFINITION

* **Naive RAG in Production:** Flat vector retrieval ignores entity relationships and domain structure, leading to poor answers on complex, multi-hop, or thematic queries common in specialised sectors (healthcare, legal, finance).
* **GraphRAG Cost Barrier:** Knowledge-graph construction and community summarisation demand massive token budgets, making it impractical to iterate, benchmark, or deploy GraphRAG without cost-aware optimisation and local model offloading.
* **No Unified Evaluation Tool:** Practitioners lack a lightweight, self-hosted platform to systematically compare retrieval strategies side-by-side on domain-specific question sets and select the best-fit pipeline based on measurable metrics.

# 3. METHODOLOGY

This Part will be updated after the benchmarking is done.

## Dataset
Benchmark QA dataset derived from domain-specific documents. Synthetic question–answer pairs are generated across two query types (Global, Local) to cover both broad thematic and fine-grained factual retrieval. Ground-truth answers enable systematic scoring by the evaluation framework.

## LLM Integration
The system is **provider-agnostic**; any backend can be swapped without code changes:

* **Cloud:** OpenAI (GPT-4o), Google Vertex AI, Groq
* **Local:** Ollama, LM Studio, self-hosted vLLM (tested on NVIDIA L4 via Lightning AI)

Local inference ensures private data never leaves the host and eliminates per-token API cost for bulk processing.

## Experiment Parameters
The following parameters are varied across evaluation runs:

* **Chunking strategy:** recursive, sentence, token, semantic, propositional
* **Chunk size / overlap:** 512–2048 tokens, 10–20% overlap
* **Retrieval mode:** Global, Local, Lazy, PPR, Vector RAG
* **LLM provider & model:** GPT-4o vs. local models (Llama-3.1-8B, Gemma)
* **Community detection:** Louvain vs. Leiden algorithm

Each configuration is scored on **answer correctness**, **context relevance** (0–10, LLM-as-a-judge), latency, and token cost.

# 4. FUTURE WORK

* **Expanded benchmarking:** Evaluate across larger, multi-domain datasets and introduce additional metrics (e.g., faithfulness, hallucination rate) for a more comprehensive comparison.
* **Chat integration:** Add a conversational interface with multi-turn context so users can iteratively refine queries against the knowledge graph.
* **Scalability:** Optimise the pipeline for large-scale document corpora through parallel graph construction, batched embedding, and distributed Neo4j clustering.
* **Vector DB integration:** Support dedicated vector databases (Pinecone, Weaviate, Chroma) as pluggable embedding stores alongside Neo4j for flexible deployment architectures.
* -------------------------------- Sector related points, for if we want them to add in poster ---------------------------------
* **Enterprise system connectors:** Develop ingestion adapters for ERP, CRM, and ITSM platforms (e.g., SAP, Salesforce, ServiceNow) to enable knowledge graph construction directly from live operational data.
* **Audit and compliance logging:** Record full retrieval provenance—source documents, chunks, and graph paths used per answer—to meet traceability requirements in regulated industries.
* **Multi-tenant API layer:** Expose the pipeline as a secured REST API with role-based access control, enabling teams across an organisation to query isolated knowledge graphs from their own tooling.