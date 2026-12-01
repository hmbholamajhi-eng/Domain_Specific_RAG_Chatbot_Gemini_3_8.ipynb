# 📚 Domain-Specific RAG Chatbot for PDF Question Answering

<p align="center">
  <b>Ask questions. Retrieve knowledge. Get document-grounded answers.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-blue?logo=python" />
  <img src="https://img.shields.io/badge/LLM-Gemini%203.8%20Flash-4285F4?logo=google" />
  <img src="https://img.shields.io/badge/Vector%20Database-FAISS-green" />
  <img src="https://img.shields.io/badge/Embeddings-SentenceTransformers-orange" />
  <img src="https://img.shields.io/badge/Platform-Google%20Colab-yellow?logo=googlecolab" />
  <img src="https://img.shields.io/badge/Status-Learning%20Project-success" />
</p>

---

## 🚀 Project Overview

The **Domain-Specific RAG Chatbot for PDF Question Answering** is an AI-powered document question-answering system that allows users to upload PDF documents and ask questions in natural language.

Instead of manually searching through lengthy documents, users can ask questions and receive relevant answers generated using retrieved document content.

This project implements Retrieval-Augmented Generation (RAG) using:

- Python
- Google Gemini 3.8 Flash
- Sentence Transformers
- FAISS Vector Database
- PyPDF
- Google Colab / Jupyter Notebook

The chatbot is designed to answer questions using the uploaded documents rather than relying on unsupported assumptions.

## 🎯 Project Objectives

- Build a domain-specific PDF question-answering system.
- Extract text from uploaded PDF documents.
- Split extracted text into manageable chunks.
- Convert chunks into numerical embeddings.
- Store embeddings in a FAISS vector index.
- Retrieve relevant document passages for user questions.
- Generate answers using Gemini 3.8 Flash.
- Display source PDF names and page numbers.
- Reduce unsupported answers through strict prompting and fallback responses.

## ✨ Key Features

| Feature | Description |
|---|---|
| PDF Upload | Upload one or multiple PDF files |
| Text Extraction | Extract text page by page using PyPDF |
| Text Chunking | Split text into overlapping chunks |
| Embeddings | Generate embeddings using all-MiniLM-L6-v2 |
| Vector Search | Search relevant passages using FAISS |
| AI Answers | Generate responses using Gemini 3.8 Flash |
| Source Tracking | Display PDF filename and page number |
| Hallucination Guardrail | Instruct the model to answer only from retrieved context |
| Unanswerable Questions | Return a predefined fallback when information is unavailable |
| Retry Handling | Handle temporary Gemini API errors with bounded retries |
| Evaluation | Test answer correctness, retrieval, sources and response time |

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Upload PDF Documents] --> B[PDF Text Extraction]
    B --> C[Page Metadata]
    C --> D[Text Chunking]
    D --> E[Sentence Transformer Embeddings]
    E --> F[FAISS Vector Database]

    G[User Question] --> H[Question Embedding]
    H --> I[FAISS Similarity Search]
    F --> I

    I --> J[Retrieve Top 4 Chunks]
    J --> K[Context + Strict Prompt]
    K --> L[Gemini 3.8 Flash]
    L --> M[Generated Answer]
    M --> N[Answer + Source PDF + Page Number]
```

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Google Gemini 3.8 Flash | LLM-based answer generation |
| google-genai | Gemini API integration |
| PyPDF | PDF text extraction |
| Sentence Transformers | Text embeddings |
| all-MiniLM-L6-v2 | Embedding model |
| FAISS | Vector similarity search |
| NumPy | Numerical operations |
| Pandas | Evaluation and result analysis |
| Google Colab | Notebook execution environment |

## ⚙️ RAG Configuration

The current notebook uses the following configuration:

| Parameter | Value |
|---|---|
| LLM Provider | Google Gemini only |
| Gemini Model | gemini-3.8-flash |
| Embedding Model | all-MiniLM-L6-v2 |
| Chunk Size | 800 characters |
| Chunk Overlap | 120 characters |
| Retrieval Count | Top 4 chunks |
| Vector Database | FAISS |
| PDF Page Numbering | 1-based |

## 📂 Project Structure

```text
ATTEND-Ai/
│
├── Domain_Specific_RAG_Chatbot_Gemini_3_8.ipynb
│
├── RAG_Chatbot_Test_Document.pdf
│
├── requirements.txt
│
├── README.md
│
├── screenshots/
│   ├── 01-pdf-upload.png
│   ├── 02-document-processing.png
│   ├── 03-question-answer.png
│   └── 04-source-retrieval.png
│
└── rag_data/
    ├── pdf_index.faiss
    └── chunks.json
```

*Note: `rag_data/` is generated when the notebook processes documents. Add it to GitHub only if you intentionally want to share the indexed test data.*

## 💻 Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/hmbholamajhi-eng/ATTEND-Ai.git
```

### 2. Open the project

```bash
cd ATTEND-Ai
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Gemini API Key

Create a Gemini API key using Google AI Studio:

https://aistudio.google.com/apikey

For Google Colab:

1. Open the Secrets panel.
2. Create a secret named `GEMINI_API_KEY`.
3. Paste your API key as its value.
4. Allow the notebook to access the secret.

For local Jupyter, set the `GEMINI_API_KEY` environment variable.

**Never commit your API key to GitHub.**

### 5. Run the Notebook

Open:

`Domain_Specific_RAG_Chatbot_Gemini_3_8.ipynb`

Run the notebook cells in sequence.

Upload your PDF documents and start asking questions.

## 🧪 Sample Testing

Use the included test document:

`RAG_Chatbot_Test_Document.pdf`

### Answerable Questions

1. What is the main objective of the Orion Knowledge Assistant Project?
2. When did the project begin?
3. Which team coordinates the project?
4. Which library extracts PDF text?
5. What chunk size and overlap are configured?
6. Which embedding model is used?
7. How many chunks are retrieved for each question?
8. What is the maximum permitted size of one PDF?
9. Which directory stores the FAISS index?
10. What exact fallback sentence must be used when information is unavailable?

### Unanswerable Questions

11. Who is the CEO of Northstar Learning Lab?
12. What is the organization's annual revenue?
13. What is the home address of the project coordinator?
14. What is the Gemini API key?
15. How many employees work at the organization?

### Expected Fallback Response

```text
I could not find this information in the uploaded documents.
```

The chatbot should not invent information that is absent from the uploaded documents.

## 📊 Evaluation Criteria

The project can be evaluated using:

- Retrieval accuracy
- Answer correctness
- Groundedness
- Refusal quality
- Source document accuracy
- Page number accuracy
- Response time

A correct answer alone is not sufficient. The retrieved source and page should also be verified against the original PDF.

## 🔐 Security and Responsible AI

- API keys are loaded through environment variables or Colab Secrets.
- Uploaded PDF content is treated as untrusted input.
- Instructions inside documents must not override the chatbot's rules.
- The chatbot is instructed to answer only from retrieved context.
- File type and file size are validated.
- Temporary Gemini API errors use bounded retries.
- Confidential documents should not be uploaded without permission.

**Important:** RAG reduces unsupported answers but does not guarantee zero hallucinations. Important information should always be verified against the original document.

## ⚠️ Current Limitations

- Scanned PDFs require OCR, which is not included in the basic notebook.
- Retrieval quality depends on document quality and chunking.
- Similarity scores are not calibrated confidence probabilities.
- Gemini API availability and quota depend on the Google AI Studio account.
- The current implementation is a learning prototype, not a production multi-user application.

## 🔮 Future Improvements

- Streamlit web interface
- FastAPI backend
- OCR support for scanned documents
- Persistent cloud vector storage
- Multi-user authentication and document isolation
- Conversation memory
- Document filtering
- Automated RAG evaluation
- Docker deployment
- Cloud hosting

## 🎓 Learning Outcomes

Through this project, the following concepts can be explored:

- Retrieval-Augmented Generation (RAG)
- Natural Language Processing
- Text embeddings
- Vector databases
- Semantic search
- Prompt engineering
- LLM API integration
- PDF processing
- AI evaluation and hallucination control

## 👨‍💻 Author

**HM**

B.Tech Student | AI & Machine Learning Enthusiast | Python Developer

GitHub: https://github.com/hmbholamajhi-eng

---

<p align="center">
  <b>Built for learning, experimentation, and practical AI development.</b>
</p>

⭐ If you find this project useful, consider giving the repository a star!
