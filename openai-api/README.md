# OpenAI API

- I tried Chat Completions, prompts, image understanding, image generation, and transcription and speech in separate Python notebooks.
- I put the code in [examples](examples/) and papers in [reference](reference/). The [meal planner](examples/meal-planner/) and [YouTube summary](examples/youtube-summary/) tie several calls together.
- The chat-parameters notebook has a saved `AuthenticationError`. I kept the outputs, including old generated-image links that have expired.
- Next time I'd check authentication with one small request, then separate the app logic from the model, image, and speech calls.
- To try a notebook, open it next to its sample files, install the libraries it imports, and use a local environment key instead of any inline placeholder.
