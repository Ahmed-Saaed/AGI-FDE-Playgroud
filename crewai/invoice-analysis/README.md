# Invoice analysis

- I assigned one agent to find the right invoice PDFs, one to put the data in CSV, and one to answer the question.
- The notebook uses CrewAI, OpenAI, PDF/search tools, and pandas with the supplied sample invoices.
- The saved run is partial, so it doesn't show the full PDF-to-answer flow completed.
- Next time I'd check each extracted total against one known invoice before handing it to the analyst.
- To try it in Colab, review the setup cells and local invoice directory, set the OpenAI secret, and use sample data only.
