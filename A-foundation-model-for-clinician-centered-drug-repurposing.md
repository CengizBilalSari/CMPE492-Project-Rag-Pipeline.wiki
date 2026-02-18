# Technical Report: TxGNN Foundation Model and PrimeKG Integration

## 1. Overview of TxGNN and PrimeKG
**TxGNN** is a graph foundation model designed for clinician-centered drug repurposing, specifically targeting the "zero-shot" problem—predicting treatments for diseases that currently have no FDA-approved drugs.It is built on a large-scale medical Knowledge Graph (KG), such as **PrimeKG**, which serves as the structural foundation for the model's reasoning.

* **KG Scale:** The model uses a KG with 17,080 diseases and 7,957 drugs.
* **Complexity:** The graph includes 10 types of nodes and 29 types of undirected edges.
* **Node Types:** Includes biological processes (28,642), molecular functions (11,169), cellular components (4,176), proteins (27,671), phenotypes (15,311), and anatomies (14,035).

---


## 2. The "Long Tail" of Untreated Diseases
The researchers identified a significant gap in the current medical landscape, which highlights the necessity for zero-shot models like TxGNN:

* **Lack of Approved Drugs:** Out of the 17,080 diseases examined, a staggering **92% have no FDA-approved indications**.
* **Rare Disease Crisis:** Around **95% of rare diseases have no FDA-approved drugs**.
* **Limited Development:** Up to **85% of rare diseases do not have even a single drug** under development for treatment, diagnosis, or prevention.
* **Serendipity vs. Strategy:** Most current repurposed drugs are the result of serendipity or off-label use rather than systematic AI discovery.

---

## 3. Representation Learning: Embeddings vs. Signature Vectors
The model distinguishes between learned latent representations and raw structural descriptors to handle rare diseases effectively.

### A. The Original GNN Embedding ($h_i$)
* **Initialization:** Node embeddings are initialized using **Xavier uniform initialization**, creating a dense vector of floating-point decimals rather than binary values.
* **Training (Message Passing):** The GNN updates these embeddings by propagating "messages" across neighbors.
* **Relationship Handling:** For every relationship type, a specific weight matrix ($W_{r}$) is applied to the node embedding to capture the unique biological meaning of that connection (e.g., "targets" vs. "binds").

### B. The Disease Signature Vector ($p_i$)
The signature vector is a high-dimensional **binary (1s and 0s) vector** used to calculate similarity between diseases.

* **Binary Encoding:** It serves as a factual "checklist". A value of **1** indicates the presence of a specific neighbor, while **0** indicates its absence.
* **Multi-Relational Channels:** To account for multiple relationship types, the vector is structured into "channels" or sub-vectors. For example, one channel tracks proteins connected via "association," while another might track phenotypes connected via "positive correlation."
* **Similarity Metric:** Disease similarity is determined by the **dot product** of these vectors, essentially counting the shared biological features across all relationship types.



---

## 4. The Gating Mechanism
TxGNN uses a **gating mechanism** to decide how to combine the original GNN embedding with "borrowed" knowledge from similar diseases.

* **Logic:** For well-studied diseases (high node degree), the model relies on the original GNN embedding.
* **Zero-Shot Handling:** For rare diseases (low node degree), the gate shifts to favor the auxiliary embedding generated from similar diseases identified by the **Signature Vector**.

---

## 5. Explainer Module: Finding Multi-Hop Paths
The **TxGNN Explainer** identifies the "predictive rationale" by extracting multi-hop paths from the KG.

* **GraphMask Technique:** The module learns to mask (hide) edges that do not contribute to the prediction.
* **Importance Scores:** Every edge is assigned a score between 0 and 1; only vital edges (typically >0.5) are kept.
* **Path Reconstruction:** The explainer traces sequences of high-importance edges to show a clinician exactly how a drug is linked to a disease (e.g., **Drug → Protein → Pathway → Disease**)



---

## 6. Summary of Model Performance
* **Zero-Shot Accuracy:** TxGNN improves prediction accuracy for indications by **49.2%** over baseline methods.
* **Clinical Alignment:** Many predictions align with actual **off-label prescriptions** found in Electronic Medical Records (EMRs).
* **Human Trust:** In user studies with clinicians, the Explainer module significantly increased user **confidence (+49%)** and **accuracy (+46%)** in evaluating drug candidates.