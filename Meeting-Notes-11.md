# Meeting: Retrieval-Augmented Generation
**Date:** April 09, 2026
**Time:** 21:00 – 22:00

---

## Attendees

- Cengiz Bilal Sarı
- Burak Korkmaz
- Yüksel Eren Şen
- Bahri Atay Özgövde

---

## Key Topics & Decisions

### 1. Our New GraphRAG Dashboard

We discussed the newly developed GraphRAG dashboard — covering both the implementation approach and the capabilities available to end users. The following core features were reviewed in detail:

- **Document upload** — Users can upload documents that serve as the knowledge source for the graph.
- **Graph generation** — Users can trigger the GraphRAG pipeline to build a knowledge graph from uploaded documents.
- **Evaluation** — Users can run evaluations to assess the quality and accuracy of the generated graph and retrieval results.

---

## Action Items

- **[Rename]** Rename the pipeline to a more descriptive label — *Graph Generation* is a suitable candidate.
- **[Neo4j]** Resolve multi-user support on the Neo4j layer to ensure proper data isolation and concurrent access.
- **[Infra]** If the project continues on the open-source path, spin up a local PostgreSQL instance via Docker to support development and testing.
- **[QA]** Improve test coverage for upcoming changes and address existing bugs before the next iteration.