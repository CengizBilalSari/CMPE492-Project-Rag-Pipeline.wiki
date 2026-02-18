# PrimeKG Writer Documentation: Ingestion & Enrichment Pipeline

This document outlines the design choices and implementation details for the PrimeKG ingestion pipeline implemented in `prime_kg_writer.ipynb`.



## Architecture: `PrimeKGImporter`
The pipeline is encapsulated within the `PrimeKGImporter` class, which manages the database lifecycle and provides specific methods for different stages of the Knowledge Graph construction.


---

##  Design Choices & Technical Implementation

### A. Dynamic Labeling and Relationship Creation
Instead of hardcoding Neo4j labels, the importer uses **APOC (Awesome Procedures on Cypher)** to handle the high variability of PrimeKG node types.
- **Dynamic Labels:** `apoc.create.addLabels(n, [row.node_type])` allows nodes to belong to both a general `:Entity` class and specific classes like `:drug` or `:disease`.
- **Relationship Schema:** Relationships are created with `apoc.create.relationship`, using the `relation` field from the CSV as the relationship type and storing the `display_relation` as a property.

From the node.csv file, the nodes obtain these properties:
- **type** e.g. disease
- **name** e.g. osteogenesis imperfecta
- **source** e.g. MONDO_grouped
- **id** e.g. 13924_12592_14672_13460_12591_12536_30861_8146_8148_32846_13459_44329_14544_9805_49223_9804_14086_8147_13515_14029_12581_19019

### B.  Disease Feature Enrichment
Medical datasets often contain overlapping or conflicting definitions from multiple ontologies (MONDO, Orphanet, Mayo Clinic). The importer implements a "Best-Available" logic:

- **Definition Fallback:** Favor `mondo_definition`, fallback to `orphanet_definition`.
- **Aggregation Strategy:** For nodes with multiple entries (duplicates in CSV), the script merges all unique definitions using a newline separator (`\n\n`) to ensure no clinical information is lost.

- **Sub-type Tracking** : All unique names found in the mondo_name column are joined with a pipe locator (|), allowing for keyword searches against all known aliases.

- Example:
### Example of Conflicting Names for One Index
The following names were found mapped to a single index:

* `osteogenesis imperfecta type 13`
* `osteogenesis imperfecta type 11`
* `osteogenesis imperfecta type 17`
* `osteogenesis imperfecta type 12`
* `osteogenesis imperfecta type 5`
* `osteogenesis imperfecta type 7`
* `osteogenesis imperfecta, type 21`
* `osteogenesis imperfecta type 1`
* `osteogenesis imperfecta type 4`
* `osteogenesis imperfecta, type 20`
* `osteogenesis imperfecta type 10`
* `osteogenesis imperfecta, type 18`
* `osteogenesis imperfecta type 16`
* `osteogenesis imperfecta type 9`
* `osteogenesis imperfecta, type 19`
* `osteogenesis imperfecta type 3`
* `osteogenesis imperfecta type 15`
* `osteogenesis imperfecta type 2`
* `osteogenesis imperfecta type 6`
* `osteogenesis imperfecta type 14`
* `osteogenesis imperfecta type 8`
* `osteogenesis imperfecta`

---

### Example of Duplicated node_index in CSV

| Row Index | node_index | mondo_name | mondo_id | mondo_definition | group_name_bert |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 31059 | 27158 | osteogenesis imperfecta type 1 | 8146 | Osteogenesis imperfecta type I is a mild type... | osteogenesis imperfecta |
| 31048 | 27158 | osteogenesis imperfecta type 5 | 12591 | Osteogenesis imperfecta type V is a moderate t... | osteogenesis imperfecta |
| 31049 | 27158 | osteogenesis imperfecta type 5 | 12591 | Osteogenesis imperfecta type V is a moderate t... | osteogenesis imperfecta |
| 31050 | 27158 | osteogenesis imperfecta type 5 | 12591 | Osteogenesis imperfecta type V is a moderate t... | osteogenesis imperfecta |
---

### Disease Feature Enrichment Result
*   **Total Rows Processed:** 44,133
*   **Unique Diseases Enriched:** 17,080
*   **Conflict Handling:** Identified **881 diseases** with conflicting definitions/names (e.g., *Osteogenesis Imperfecta* subtypes). Logic successfully merged these into combined definition strings.

### Data Integrity Analysis
| Metric | Count | \% of Layer |
| :--- | :--- | :--- |
| **Total Disease Nodes** | 17,080 | 100% |
| **Diseases with Null Definitions** | 4,182 | ~24.5% |
| **Total Drug Nodes** | 7,957 | 100% |
| **Drugs with Null Mechanism** | 4,715 | ~59.3% |
| **Drugs with Null Description** | 3,366 | ~42.3% |

## Textual Coverage Analysis
The analysis identified a significant gap in the therapeutic landscape, emphasizing the need for drug repurposing foundation models.

| Treatment Type | Count |
| :--- | :--- |
| **Diseases with ≥1 Indication** | 1,363 |
| **Diseases with ≥1 Off-Label Use** | 750 |
| **Total with Any Treatment** | 1,548 |
| **Orphan Diseases (No Treatment)** | **15,532** |
| **Overall Coverage** | **9.06%** |

