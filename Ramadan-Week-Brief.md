# Burak Korkmaz
### MedQA
I investigated MedQA's source code and repository structure to locate the underlying textbook sources. I extracted the medical textbooks used as the knowledge base and added them to the repository. I then curated a subset of high-value questions from the MedQA question set and classified each as global (requiring broad, cross-document reasoning) or local (answerable from a specific textbook section). For each question, I mapped the related source textbooks. I added the finalized question set to the repository.

### MTEB
I explored the MTEB repository to understand its structure, task types, and how source files and evaluation datasets are organized. I investigated whether MTEB's framework could be adapted for our evaluation pipeline.

### Outcome
The repository now contains curated MedQA source textbooks and a classified question set with textbook mappings, forming the foundation for our evaluation framework.

### Open Question
Indexing the textbooks is taking a significant amount of time even with Lightning AI — it seems like we may end up using the OpenAI API for this. Should we align on that approach before proceeding further?

# Cengiz Bilal Sarı


# Yüksel Eren Şen
