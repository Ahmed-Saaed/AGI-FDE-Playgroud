# YouTube summary exercise

- I tried turning a video into a short summary by downloading its audio, transcribing it, and sending the transcript to a chat model.
- The Python notebook uses `pytube` and the OpenAI SDK. This was the only copy in the snapshot, so I moved it out of the checkpoint folder.
- The notebook has a saved output but no fresh validation against today's video or transcription APIs.
- Next time I'd test the transcription and summary steps against a local audio sample I have permission to use.
- To try it, review the download and upload cells first, use only media you can download and process, and enter the key through the notebook's hidden prompt.
