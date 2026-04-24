- This week we debug the code of evaluation and graph generation pipeline and solve the issues we found.

  -  There are old standalone modules that are not related about current web application, we move them to archive too.
  -  The embedding model for chatbase should be selected by the user at the beginning ( I saw that they test different embedding models in the industry so we put them as selection per chatbase ( they should be persistence per chatbase since the embeddings have to be created by the same model per chatbase.
  -  We found that global question generation has unneccessary calculations, and corrected them , modified the prompt to get json structure.
  - The LMStudio has hardcoded models, we made it dynamic, it calls the LM Studio endpoint to get available models. 
  - We put ollama integration, users are able to install LM Studio or Ollama to on their local PC and use them.
  - There were multiple .env files, we arranged them so that one global .env file is sufficient.
  - We tested other parts of the code and done some small UI changes for better experience.