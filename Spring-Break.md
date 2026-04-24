- This week we debugged the code of evaluation and graph generation pipeline and solved the issues we found.

  -  There were  old standalone modules that were not related about current web application, we moved them to archive too.
  -  The embedding model for chatbase should be selected by the user at the beginning ( I saw that they test different embedding models in the industry so we put them as selection per chatbase ( they should be persistence per chatbase since the embeddings have to be created by the same model per chatbase.
  -  We found that global question generation has unneccessary calculations, and corrected them , modified the prompt to get json structure.
  - The LMStudio had hardcoded models, we made it dynamic, now it calls the LM Studio endpoint to get available models. 
  - We put ollama integration, users are able to install LM Studio or Ollama to on their local PC and use them.
  - There were multiple .env files, we arranged them so that one global .env file is sufficient.
  - We tested other parts of the code and done some small UI changes for better experience.