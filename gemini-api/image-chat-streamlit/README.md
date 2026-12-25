# Photo Q&A in Streamlit

- I made a small Streamlit page where I can upload a photo and ask Gemini about it.
- The app uses Streamlit, Pillow, `python-dotenv`, and the older `google-generativeai` SDK. It keeps displayed history in the Streamlit session.
- The model name is `gemini-pro-vision`. I haven't verified that this legacy model still answers requests.
- Next time I'd update the model and handle invalid images and API errors in the UI.
- To try the UI, install `streamlit google-generativeai python-dotenv pillow`, set `GOOGLE_API_KEY`, then run `streamlit run gemini_talk_with_a_photo.py` from this folder.
