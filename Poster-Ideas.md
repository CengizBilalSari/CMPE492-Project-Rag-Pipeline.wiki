
# System Architecture, Flow , Methodology
- For System Architecture part, the focus should be on graph generation steps, but if we can put evaluation part to there, it can be better.
Main question for here is :Is the evaluation module merely a secondary feature of the product, basically to validate graph generation and compare retrieval types—or does it stand as a core feature?
- The steps we did in the graph generation with neo4 and  procedural differences compared to Microsoft's GraphRAG framework should be explained verbally.


# Introduction and Problem Definition
- The main question I have for here is , should this part focus on the inherent limitations of traditional RAG and the need for GraphRAG, or should it target the specific cost and time inefficiencies of Microsoft’s GraphRAG implementation and our approach to decreasing them?, it might be as same as Microsoft GrapgRAG paper, first their critiques of traditional RAG, and then address the practical bottlenecks found in Microsoft's actual implementation.

- The problem statements can be explain verbely: 

LLMs hallucinate when lacking domain knowledge, RAG helps about it but traditional RAG  misses relationships
GraphRAG augments retrieval with a knowledge graph structure. We actually do not know which retriever is better for any task in advance, so our system provides a framework for comparisons (but here I.am not sure about, as I said, the main feature is this, or less costly graphrag ?). Maybe both of them can be mentioned since the system is really provide comprehensive testing framework .


# Test and Analysis of the system
-  We should provide the explanation of our dataset, then we have to give different retrieval types performance, and more significantly, the cost and time analysis versus Microsoft Graph, and verbally explain what we eliminate from the pipeline and it effects on accuracy, this much and cost this much, etc.

# Future Work
* If we do not put a chatbot system, we can write this one (actually, it is not needed for poster in my opinion.
* Tests with different known benchmarks to see the results on a better scale.
* Providing batch uploading of documents, and testing its effects on the system compared to the addition of one by one (seed community issue )
