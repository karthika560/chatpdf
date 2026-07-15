# ChatPDF

Chat with your PDF documents using Groq's Llama 3.3 70B model, LangChain for
PDF parsing/chunking, and ChromaDB as an in-memory vector store.

## Project structure

```
chatpdf-project/
├── app.py              # Streamlit app
├── requirements.txt    # Python dependencies
├── .env.example         # Template for your API key
└── .gitignore
```

## Setup

1. **Get a Groq API key**: https://console.groq.com/keys

2. **Create and activate a virtual environment**

   ```bash
   python -m venv venv
   source venv/bin/activate      # macOS/Linux
   venv\Scripts\activate         # Windows
   ```

3. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

4. **Set your API key**

   ```bash
   cp .env.example .env
   ```

   Then open `.env` and paste in your key:

   ```
   GROQ_API_KEY=gsk_your_actual_key_here
   ```

## Run

```bash
streamlit run app.py
```

This opens the app at `http://localhost:8501`. Upload a PDF in the sidebar,
click **Index document**, then ask questions in the chat box.

## Notes

- The vector store (`chromadb.Client()`) is in-memory only — it resets every
  time the app restarts, and indexed documents are not shared between users
  or sessions.
- Uploaded PDFs are written to a temp file during indexing but never
  explicitly deleted; that's fine for local/dev use but worth cleaning up
  for production.
