# PrimeKG: Precision Medicine Knowledge Graph Documentation

## 1. Overview
**PrimeKG** is a multimodal knowledge graph designed to provide a holistic view of human diseases. It bridges the gap between low-level molecular biology and high-level clinical medicine by integrating **20 high-Qquality primary resources**.

* **Total Nodes:** 129,375
* **Total Edges:** 4,050,249
* **Unique Diseases:** 17,080 (grouped for clinical relevance)
* **Primary Data Sources:** 20 (including MONDO, Orphanet, Mayo Clinic, and HPO)

---

## 2. Graph Schema & Node Definitions
PrimeKG categorizes biological and medical entities into 10 distinct node types.

| Node Type | Example Name | Meaning/Role |
| :--- | :--- | :--- |
| **gene/protein** | `PHYHIP` | The functional units (genes/proteins) of the body. |
| **disease** | `Osteogenesis imperfecta` | Grouped medical conditions (based on MONDO). |
| **drug** | `Copper` | Chemical substances used for therapy or nutrition. |
| **effect/phenotype** | `Growth abnormality` | Observable traits or symptoms of a condition. |
| **anatomy** | `Uterine cervix` | Specific organs or tissues involved in a disease. |
| **pathway** | `Apoptosis` | A sequence of molecular actions (biological "roadmap"). |
| **biological_process**| `DNA repair` | Programmed cellular objectives (e.g., cell division). |
| **molecular_function**| `Methyltransferase` | Specific biochemical activities at the molecular level. |
| **cellular_component**| `Nucleus` | The cellular "location" where proteins function. |
| **exposure** | `1-hydroxyphenanthrene`| Environmental factors or pollutants. |



---

## 3. Relationship (Edge) Types
PrimeKG contains 30 types of relations. Unlike standard graphs, it distinguishes between how drugs and diseases interact.

### Clinical Relationship Mapping
### PrimeKG Relationship Reference Table

| Internal Relation Name | Display Name | Meaning / Scientific Context | Example (Node [Type] -> Edge -> Node [Type]) |
| :--- | :--- | :--- | :--- |
| **protein_protein** | ppi | Physical contact between proteins to perform a function. | `[PHYHIP (gene/protein)] --(ppi)--> [KIF15 (gene/protein)]` |
| **indication** | indication | The primary disease for which a drug is FDA-approved. | `[Fosinopril (drug)] --(indication)--> [hypertensive disorder (disease)]` |
| **contraindication** | contraindication | A condition that makes a treatment inadvisable/dangerous. | `[Rotigotine (drug)] --(contraindication)--> [hypertensive disorder (disease)]` |
| **off-label use** | off-label use | Prescribing a drug for a non-officially approved condition. | `[Etacrynic acid (drug)] --(off-label use)--> [hypertensive disorder (disease)]` |
| **drug_drug** | synergistic interaction | Combined effect of two drugs is greater than the sum of parts. | `[Lepirudin (drug)] --(synergistic interaction)--> [Apixaban (drug)]` |
| **drug_effect** | side effect | Secondary, usually adverse, physical effects caused by a drug. | `[Levocarnitine (drug)] --(side effect)--> [Abdominal pain (effect/phenotype)]` |
| **drug_protein (carrier)** | carrier | Proteins that transport the drug through blood or membranes. | `[Copper (drug)] --(carrier)--> [F8 (gene/protein)]` |
| **disease_phenotype_positive** | phenotype present | A known clinical manifestation/symptom of the disease. | `[retinitis pigmentosa (disease)] --(phenotype present)--> [Rod-cone dystrophy (effect/phenotype)]` |
| **disease_phenotype_negative** | phenotype absent | A trait specifically not seen in patients with this disease. | `[osteogenesis imperfecta (disease)] --(phenotype absent)--> [Hearing impairment (effect/phenotype)]` |
| **disease_protein** | associated with | A genetic/molecular link tied to disease onset. | `[A1BG (gene/protein)] --(associated with)--> [schizophrenia (disease)]` |
| **disease_disease** | parent-child | Hierarchical link (Category to specific condition). | `[adrenal cortex disease (disease)] --(parent-child)--> [adrenocortical insufficiency (disease)]` |
| **pathway_protein** | interacts with | Connects a protein to its biochemical "road." | `[A1BG (gene/protein)] --(interacts with)--> [Platelet degranulation (pathway)]` |
| **pathway_pathway** | parent-child | Hierarchical link between broad and specific pathways. | `[Apoptosis (pathway)] --(parent-child)--> [Intrinsic Pathway for Apoptosis (pathway)]` |
| **bioprocess_protein** | interacts with | Links a protein to a specific biological goal. | `[A1BG (gene/protein)] --(interacts with)--> [neutrophil degranulation (biological_process)]` |
| **bioprocess_bioprocess** | parent-child | Hierarchy of biological processes. | `[negative regulation of neurotransmitter uptake (bioprocess)] --(parent-child)--> [negative regulation of serotonin uptake (bioprocess)]` |
| **molfunc_protein** | interacts with | Connects a protein to its specific molecular task. | `[A2M (gene/protein)] --(interacts with)--> [interleukin-1 binding (molecular_function)]` |
| **molfunc_molfunc** | parent-child | Hierarchy of molecular functions. | `[methyltransferase activity (molfunc)] --(parent-child)--> [malonyl-CoA methyltransferase activity (molfunc)]` |
| **cellcomp_protein** | interacts with | Links a protein to its cellular "room" (location). | `[A1BG (gene/protein)] --(interacts with)--> [ficolin-1-rich granule lumen (cellular_component)]` |
| **cellcomp_cellcomp** | parent-child | Hierarchy of cellular locations/structures. | `[cellular anatomical entity (cellcomp)] --(parent-child)--> [unicellular trichome tip (cellcomp)]` |
| **anatomy_protein_present** | expression present | Protein is physically found in this specific organ/tissue. | `[TSPAN6 (gene/protein)] --(expression present)--> [uterine cervix (anatomy)]` |
| **anatomy_protein_absent** | expression absent | Protein is specifically not expressed in this tissue. | `[FGR (gene/protein)] --(expression absent)--> [deltoid (anatomy)]` |
| **anatomy_anatomy** | parent-child | Anatomical hierarchy (Sub-part to whole organ). | `[uterine cervix (anatomy)] --(parent-child)--> [reproductive structure (anatomy)]` |
| **phenotype_protein** | associated with | Link between a clinical symptom and protein activity. | `[A1BG (gene/protein)] --(associated with)--> [Hepatomegaly (effect/phenotype)]` |
| **phenotype_phenotype** | parent-child | Hierarchy of observable physical traits. | `[Growth abnormality (phenotype)] --(parent-child)--> [Abnormality of body height (phenotype)]` |
| **exposure_disease** | linked to | Environmental stressors that trigger a disease. | `[1,1,1-trichloroethane (exposure)] --(linked to)--> [amyotrophic lateral sclerosis (disease)]` |
| **exposure_bioprocess** | interacts with | How environmental factors affect biological goals. | `[1,2,3,4,6,7,8-heptachlorodibenzodioxin (exposure)] --(interacts with)--> [regulation of blood pressure (bioprocess)]` |
| **exposure_cellcomp** | interacts with | How exposure affects specific cellular locations. | `[Air Pollutants (exposure)] --(interacts with)--> [IgE immunoglobulin complex, circulating (cellcomp)]` |
| **exposure_molfunc** | interacts with | How exposure affects specific biochemical tasks. | `[2,4,5,2',4',5'-hexachlorobiphenyl (exposure)] --(interacts with)--> [IgA receptor activity (molfunc)]` |
| **exposure_protein** | interacts with | Direct impact of an exposure on a specific protein. | `[1-hydroxyphenanthrene (exposure)] --(interacts with)--> [CRP (gene/protein)]` |
| **exposure_exposure** | parent-child | Hierarchy of environmental factors. | `[1-naphthol (exposure)] --(parent-child)--> [2-naphthol (exposure)]` |

- Drug disease relationship distribution
<img width="1389" height="690" alt="output1" src="https://github.com/user-attachments/assets/2c5ec32f-6a55-41be-8121-3e3651d09e37" />

<img width="1389" height="690" alt="output2" src="https://github.com/user-attachments/assets/d9bfc986-8171-420d-bd82-7c717b862bf3" />



## 4. Technical Methodologies

### A. Disease Entity Resolution (Grouping)
To prevent "noise," the researchers collapsed nearly **22,000** raw disease terms into **17,080** meaningful nodes.
* **The Problem:** Ontologies often have redundant terms for the same condition (e.g., "Infantile Autism" vs "Autism, Infantile").
* **The Solution:** Used **ClinicalBERT** (NLP Model) to calculate semantic similarity.
* **The Threshold:** Terms with a **cosine similarity ≥ 0.98** were merged into a single `node_index`.

### B. Multimodality (Features vs. Edges)
PrimeKG is a **multimodal** graph, meaning it uses two types of data:
1.  **Structural Edges:** Mathematical links (e.g., `Protein-A interacts-with Protein-B`) used for graph algorithms.
2.  **Textual Features:** Large blocks of text (descriptions, symptoms, epidemiology) from **Mayo Clinic** and **Orphanet** stored directly inside the disease nodes.



---

## 5. Clinical Validation
The utility of PrimeKG was proven through a **Drug Repurposing Case Study**:
* **The Test:** Researchers checked the "network distance" between drugs and diseases they were approved for *after* the graph was built.
* **The Result:** In **80% of cases**, the drug was significantly closer to the disease in the graph than expected by random chance.
* **Conclusion:** This proves that PrimeKG can be used to predict which existing drugs might work for new diseases.

---

## 6. The attributes in the CSV files that we used
#### KG
- **relation**: The technical name of the link (e.g., indication, off-label use).
- **display_relation**: The human-readable version (e.g., "treats", "causes side effect").
- **x_index / y_index**: The unique numerical IDs for the two entities being linked.
- **x_id / y_id**: The external database IDs (e.g., a DrugBank ID or a Mondo ID).
- **x_type / y_type**: What kind of things they are (e.g., drug, disease, phenotype).
- **x_name / y_name**: The common names (e.g., "Aspirin", "Headache").
- **x_source / y_source** : Where this specific link was discovered (e.g., DrugBank, CTD).
#### Nodes 
- **node_index** : The primary key used to link to the other files.
- **node_id**: The official medical code (HPO, MONDO, etc.).
- **node_type**: The category (Drug, Disease, etc.).
- **node_name**: The official name of the concept.
- **node_source**: The vocabulary source (e.g., MSH for MeSH).
#### drug_features
- **description**: A general overview of the drug.
- **half_life** : How long the drug stays in the body (critical for dosage reasoning).
- **indication** : The specific medical condition the drug is approved to treat.
- **mechanism_of_action** : (CRITICAL) The biological "how"—which receptors it hits.
- **protein_binding** : How the drug hitches a ride in the blood.
- **pharmacodynamics** : The effect the drug has on the body.
- **state** : Physical state (Solid, Liquid, etc.).
- **atc_1 through atc_4** : Anatomical Therapeutic Chemical classification (a hierarchy of what organ system the drug targets).
- **category / group** : Labels like "Analgesic" or "Approved".
- **pathway**: The biological "road" the drug travels in the cell.
- **molecular_weight / tpsa / clogp**: Chemical properties (less relevant for diagnosis, more for drug discovery).

#### disease_features
- **mondo_id / mondo_name** : Official identifier and name in the Mondo Disease Ontology.

- **group_id_bert / group_name_bert**: AI-clustered disease groups (useful for machine learning tasks).

- **mondo_definition**: (CRITICAL) The textbook definition of the disease.

- **umls_description**: A secondary description from the Unified Medical Language System.

- **orphanet_definition / epidemiology / clinical_description**: Deep data for rare diseases (Orphanet focus).

- **orphanet_prevalence**: How common the disease is (essential for calculating probability).

- **mayo_symptoms**: (CRITICAL for DDXPlus) A list of symptoms used to diagnose the disease.

- **mayo_causes**: What triggers the disease (environmental, genetic, etc.).

- **mayo_risk_factors / complications**: What makes the disease worse and what it can lead to.

- **mayo_prevention**: How to avoid it.

- **mayo_see_doc**: "Red flag" signs that mean the patient needs an emergency room.


