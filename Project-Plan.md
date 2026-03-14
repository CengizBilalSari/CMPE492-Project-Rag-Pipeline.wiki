Plan for next two weeks and afterwards:
- First two weeks are corrolated, so some of the order might changed about them according to our other works etc.)


15-21 March:
- Search the models suitable for graph generation  and for the end of the RAG pipeline for answering, and also for testing purposes (Answer accuracy, relevance etc). Different models can be used for three different parts I described.)
- Create an account at Lightning, and check their latency and usage, try to increase concurrency if it is available ( it should be on vLLMs).
- Search on [mteb](https://github.com/embeddings-benchmark/mteb) and [medqa](https://github.com/jind11/MedQA) , look at their source unstructured files, if we have source txt or pdf (etc.) files and also question dataset for them, we can sample some files and questions for those files and build on evaluation framework on those files. Put the appropriate questions and Source files into the repo.
- The pipeline can be broken at any step , try to make it more modular, we should be able to continue from the any step in the pipeline(at least some kind of modularity ).


22-28 March:
- Do some experiments on the pipeline for any retriever to estimate what is the effective experiment,  time taken for each experiment etc.
- Create requirement list for the end product, explain its tech stack for UI , backend etc, and the RAG pipeline code that backend will use)
- Write the midterm report.
- We will not use comet ml anymore, it is more generic and not provide good experience for tracking, try to put basic UI for us to see graphs of experiments




29 March-
- Start the examine retrievers, there will be these ones:
- Vanilla RAG ( it is not there for now , we need to implement it and also  deal with vector db).For  GraphRAG, we put embedddings of summarizations entities etc to neo4j for now, maybe we also need to put those embeddings on vector db and take them from there for better performance). I am not sure about whether it is good design to keep embeddings on neo4j or not.
- Global, Local, Lazy,PPR  GraphRag methods: they are implemented but they will be examined by experiments and improved. ( This part needs to take the most of the remaining part of the project.)
- At the end have decided tech stack,  tracker UI for retriever types and see the results for given data, performance measurement  graphs etc. , backend server, and the pipeline code that the backend used.
