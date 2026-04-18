What are the things we decided for design (and did ):


Graph Generation:
- Since we do everything in local, we have multiple chat support, not multiple user ( more or less it is same as user without authentication)
You can crete different chat base and they will see different documents.
- We have two backend one for evaluator one for graph generation.
- Postgresql container is used for the tables, documents are stored in local.
- We added seed community feature to support addition of documents to chat base incrementally (testing of it is a bit hard, we will focus on this more)
- We deleted lazygraphrag button for now (since this is the only one that needs different graph).

Evaluation:
- Added how many questions per document parameter.
- LLM questions were bad, examined them and arranged chunk size and chunk generation for evaluation.
- Added feature that user will get the questions and then s/he is able to change it as s/he want.
- There was a problem about graphs for evaluation history, it is solved.
- User can see the details of evaluation , created time, for which document etc.


What you should do to use:
- The steps to do are explained on README you can read that.
- You should use openai as llm (when we use lmstudio we enter the machine remotely, check the model, check the status etc, we will make it more stable but for now you should go with openaikey)

What we will do:
- Actually we did not do testing and looking at the pipeline deeply, there might be lots of issues or unneccessary codes, bad prompts etc etc.
- We will focus on testing of all of the things in the pipeline next week.