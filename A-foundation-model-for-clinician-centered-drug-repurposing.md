# Technical Report: TxGNN Foundation Model and PrimeKG Integration

## 1. Overview of TxGNN and PrimeKG
**TxGNN** is a graph foundation model designed for clinician-centered drug repurposing, specifically targeting the "zero-shot" problem—predicting treatments for diseases that currently have no FDA-approved drugs.It is built on a large-scale medical Knowledge Graph (KG), such as **PrimeKG**, which serves as the structural foundation for the model's reasoning.

### **The PrimeKG Infrastructure**
PrimeKG serves as the structural foundation, mapping the complex web of human biology.

| Metric | Statistics |
| :--- | :--- |
| **Total Diseases** | 17,080 |
| **Total Drugs** | 7,957 |
| **Graph Complexity** | 10 Node types | 29 Undirected edge types |

**Node Type Breakdown:**
* **Biological:** Proteins (27,671), Biological Processes (28,642), Molecular Functions (11,169)
* **Clinical:** Phenotypes (15,311), Anatomies (14,035), Cellular Components (4,176)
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
## 6. Model Performance and Validation Setups
TxGNN's performance was evaluated using rigorous validation setups to ensure its ability to generalize to truly "zero-shot" scenarios.

### A. Stringent Validation Setups
* **Exclusion of Training Relationships:** For zero-shot evaluation, the model is tested on diseases where **all existing drug indications and contraindications are deliberately omitted from the training phase**.
* **Disease Area Splits:** The researchers curated "disease area" splits (e.g., autoimmune, neurodegenerative) where **all indications for an entire group of related diseases** were removed to prevent "shortcut learning".
* **Limited Molecular Data:** In these splits, biological neighbors were also removed, forcing the model to operate with scarce information.

### B. Performance Results
* **Zero-Shot Accuracy:** TxGNN improves prediction accuracy for indications by **19.0%** and contraindications by **23.9%** over the strongest baseline in zero-shot settings.
* **Clinical Alignment:** Predictions were validated against 1.2 million patient records; top-ranked drugs had a **107% higher enrichment (log(OR))** in clinical practice compared to bottom-ranked ones.
* **Human-Centered Evaluation:** Clinicians using TxGNN Explainer showed a **46% improvement in accuracy** and **49% increase in confidence** when making decisions compared to a no-explanation baseline.