# OpenAI Agents SDK

- I built a [wine assistant](ai-sommelier/) that searches a catalog and has an escalation tool for requests it can't handle.
- It's a Colab notebook using `openai-agents` and OpenAI file search, with a starter notebook and sample catalog.
- The notebook upload includes a fixed vector-store ID. I don't have a fresh run showing it works from a different account.
- Next time I'd pass the newly created store ID through the example and test answers and escalation with a fixed set of questions.
- To try it, create your own vector store and use the catalog in this folder. Keep your key in Colab Secrets and adjust the sample paths and store ID.
