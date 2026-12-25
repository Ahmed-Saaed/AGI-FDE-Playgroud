# AGI FDE Playground

This is where I keep my AI course exercises and practice projects. I used these notebooks to work through model APIs, retrieval, agents, and tool calls. I kept the saved outputs so you can see what I got back without running the notebooks yourself. These are learning projects, not deployed apps.

## Projects and exercises

| Topic | What I worked on | Format |
| --- | --- | --- |
| [CrewAI](crewai/) | Invoice Q&A and CSV export, interview prep, and partnership lead scoring. | Colab notebooks |
| [Diving into LLMs](diving-into-llms/) | Raw text, bytes, binary, and token samples to compare. | Data files only |
| [Gemini API](gemini-api/) | Chat, image and audio prompts, image renaming, and a photo Q&A UI. | Notebooks and a Streamlit app |
| [LangChain](langchain/) | Chains, tool calls, embeddings, and document Q&A with Pinecone and Chroma. | Notebooks |
| [LangGraph](langgraph/) | State and routing in chat, writing, research, interview, and joke workflows. | Notebooks |
| [MCP with OpenAI](mcp-with-openai/) | Remote MCP tool calls in the OpenAI Responses API and how approval changes them. | Colab notebooks |
| [OpenAI API](openai-api/) | Chat, vision, images, speech, a meal planner, and a YouTube summary exercise. | Notebooks |
| [OpenAI Agents SDK](openai-agents-sdk/) | A wine assistant with file search and an escalation tool. | Colab notebook and starter |
| [Prompt engineering](prompt-engineering/) | How examples, clearer constraints, and output formats change a model's replies. | Notebook |

## Start with the prompt engineering notebook

From the repo root on macOS or Linux:

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install jupyterlab openai python-dotenv
jupyter lab
```

Open `prompt-engineering/prompt_engineering_for_developers.ipynb`. To rerun its OpenAI calls, create a local `.env` at the repo root with `OPENAI_API_KEY` set. Keep keys in a local `.env` (or in Colab Secrets when using Colab), never in a notebook, a notebook output, or Git. Hosted calls can cost money; you can read the saved outputs first. If you use Windows PowerShell, activate the environment with `.venv\Scripts\Activate.ps1`.

Each topic README has more setup notes. Some examples use older SDKs, copied Colab paths, or model IDs that may no longer be available. Two legacy LangChain notebooks are preserved as provided but have malformed notebook JSON. I haven't rerun these examples end to end against current provider APIs.

## What's next

I want to pin the setup for a few of the stronger projects and make those easy to run on fresh inputs.
