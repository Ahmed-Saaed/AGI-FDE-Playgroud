# Image renamer

- I used Gemini to suggest names for image files based on what's in them.
- The Python notebook uses Pillow, Gemini, and local file operations; the sample images and alternate drafts are included.
- The main notebook actually renames files. The saved output doesn't show how it handles collisions.
- Next time I'd show a dry run first, reject duplicate names, and write down the old names for undo.
- To try it, copy the sample images to a scratch folder, point the notebook there, and set `GOOGLE_API_KEY` outside the notebook.
