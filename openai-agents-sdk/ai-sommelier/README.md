# AI sommelier

- I tried an agent that can answer questions about wines with a PDF catalog, and escalate requests it can't handle.
- The Colab notebook uses the OpenAI Agents SDK, file search, and an escalation tool, with a starter version next to it.
- The file setup uses a sample path and a fixed vector-store ID, so a fresh account needs its own file and store before running it.
- Next time I'd remove the fixed ID and try questions that should trigger a citation, a clarification, or escalation.
- To try it, use Colab Secrets, point the upload at the supplied catalog, and use the vector store created by your own run.
