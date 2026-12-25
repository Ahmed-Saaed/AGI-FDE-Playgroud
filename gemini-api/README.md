# Gemini API

- I tried Gemini for chat, streaming, and text prompts with images or audio. I also kept an [image renamer](image-renamer/) and a [Streamlit photo Q&A app](image-chat-streamlit/).
- The Python notebooks use `google-generativeai`; the photo app adds Streamlit and Pillow.
- The saved outputs show responses, but the app and some notebooks still refer to older Gemini model IDs. I can't tell what failed on the first run.
- Next time I'd update the SDK and model IDs and have the image renamer preview proposed names before changing files.
- To try a notebook, use Jupyter with `google-generativeai`, `python-dotenv`, and `pillow`, set `GOOGLE_API_KEY` locally, and check the model ID first.
