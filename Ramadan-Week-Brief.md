# Burak Korkmaz

### MedQA
I investigated MedQA's source code and repository structure to locate the underlying textbook sources. I extracted the medical textbooks used as the knowledge base and added them to the repository. I then curated a subset of high-value questions from the MedQA question set and classified each as **global** (requiring broad, cross-document reasoning) or **local** (answerable from a specific textbook section). Each question was mapped to its related textbook(s) using **semantic similarity** — I generated embeddings for both the questions and the textbook chunks, then matched each question to the most relevant source based on embedding distance. I added the finalized question set to the repository.

### MTEB
I explored the MTEB repository to understand its structure, task types, and how source files and evaluation datasets are organized. I investigated whether MTEB's framework could be adapted for our evaluation pipeline.

### Outcome
The repository now contains curated MedQA source textbooks and a classified question set with textbook mappings, forming the foundation for our evaluation framework.

### Open Questions
- Indexing the textbooks is taking a significant amount of time even with Lightning AI — it seems like we may end up using the OpenAI API for this. Should we align on that approach before proceeding further?
- Instead of full textbooks, would it make more sense to use **10–15 focused articles** as the source corpus? This would reduce indexing overhead and keep the evaluation more manageable.
- For the question set, I suggest keeping it at **50 questions** matched via embedding similarity — large enough to be reliable, small enough for fast iteration. Does this size work, or should we adjust?

# Cengiz Bilal Sarı
### Modularity of the Pipeline
I arranged the pipeline in a way that it can be re-runnable. At each step it first checks whether the step is done, or partially done.
-Chunking -> Extraction -> Resolution -> Embedding -> Communities -> Summaries.
It checks whether chunks have been extracted. Then, for the chunks that do not have associated entities, it performs extraction. After that, it carries out entity resolution, generates embeddings for entities that do not already have them, and finally summarizes the communities that lack summaries.
So we can run it again and again without a problem for the most of the parts for graph generation.
### Lightning AI
I created the scripts for  Lightning AI,then I dockerized it too since there are problems about Linux distribution, we are able to create VM, put vLLM and run it, but we could not understand completely the credit logic, it says 31 hours for L4 but it is getting lower and lower rapidly even though we do not use it much.
We could not increase concurrency much, it could not give answers when sending parallel questions, maybe there is an arrangment for that I am not sure.

## Open questions
- We are not sure about experiment setup, with the explanation of the all of the things in this document, what do you think about graph generation, and search set-up?
- Next week we will go with the experiment set-up and midterm report.
# Yüksel Eren Şen
