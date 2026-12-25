# LangGraph

- I built a simple ReAct loop, then used LangGraph to make the steps and routing explicit in chat, writing, and research workflows.
- The Python notebooks cover reflection, tracing, essay writing, and research, plus a [joke bot](joke-bot/) and an [interview coach](interview-coach/).
- The research notebook has only a partial saved run, and some examples use older package paths. That isn't a verified end-to-end run.
- Next time I'd test router decisions and stop conditions separately, then run the full graph with a small fixed input.
- To try one, check `requirements.txt` and its setup cells. Some use Tavily, SerpAPI, Pinecone, or Colab Secrets in addition to OpenAI.
