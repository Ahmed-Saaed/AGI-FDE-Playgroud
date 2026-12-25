# CrewAI

- I used CrewAI to split work between agents for invoice analysis, interview prep, and partnership lead scoring.
- I kept the notebooks with their sample inputs and saved runs: [invoice analysis](invoice-analysis/), [interview prep](interview-prep-part-1/) and [part two](interview-prep-part-2/), and [lead scoring](partnership-lead-scoring/).
- The invoice notebook has only a partial saved run, and an interview-prep draft has an interrupted run. I don't know what caused that interruption.
- Next time I'd test each agent on one sample before I run the whole crew, and replace the hardcoded Drive paths.
- To try one, open it in Colab, follow its install cells, and use Colab Secrets for `OPENAI_API_KEY` and `SERPER_API_KEY` where used.
