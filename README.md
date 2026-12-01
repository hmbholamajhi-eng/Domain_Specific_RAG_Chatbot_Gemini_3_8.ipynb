# Domain-Specific RAG Chatbot for PDF Question Answering

Gemini-only implementation using `gemini-3.8-flash`.

## Run
1. Open the notebook in Google Colab or Jupyter.
2. Run the install cell.
3. Add `GEMINI_API_KEY` to Colab Secrets or set it as an environment variable locally.
4. Run cells from top to bottom and upload text-based PDFs.
5. Ask questions and inspect cited PDF filenames and 1-based page numbers.

## Gemini model
Uses only `gemini-3.8-flash`; no alternate provider/model fallback.

## 503 errors
Retries transient 429/500/502/503/504 failures with exponential backoff. If 503 persists, wait and retry later. Rebuilding FAISS will not fix a provider-side capacity issue.

## Security
Never commit API keys or confidential PDFs. The notebook uses Colab Secrets, environment variables, or a hidden prompt for the key.
