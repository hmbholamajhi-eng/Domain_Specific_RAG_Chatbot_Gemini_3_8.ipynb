

<div align="center">

<img
  src="https://capsule-render.vercel.app/api?type=waving&height=250&color=0:080817,35:24144A,70:44308A,100:00D4AA&text=DOMAIN%20SPECIFIC%20RAG%20CHATBOT&fontSize=38&fontColor=FFFFFF&fontAlignY=38&desc=INTELLIGENT%20PDF%20QUESTION%20ANSWERING%20WITH%20GEMINI%20AI&descAlignY=60&descSize=13&animation=fadeIn"
  width="100%"
  alt="Domain-Specific RAG Chatbot Banner"
/>

</div>

# 📚 Domain-Specific RAG Chatbot for PDF Question Answering

<p align="center">
  <b>Ask questions. Retrieve knowledge. Get document-grounded answers.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-blue?logo=python" />
  <img src="https://img.shields.io/badge/LLM-Gemini-4285F4?logo=google" />
  <img src="https://img.shields.io/badge/Vector%20Database-FAISS-green" />
  <img src="https://img.shields.io/badge/Embeddings-SentenceTransformers-orange" />
  <img src="https://img.shields.io/badge/Platform-Google%20Colab-yellow?logo=googlecolab" />
  <img src="https://img.shields.io/badge/Status-Learning%20Project-success" />
</p>

---

## Ⅰ. PROJECT VISION

> What if you could ask questions directly from your PDF documents instead of manually searching hundreds of pages?

The **Domain-Specific RAG Chatbot** is an AI-powered document question-answering system that allows users to upload PDF documents and ask questions in natural language.

It uses Retrieval-Augmented Generation (RAG) to retrieve relevant information from documents and generate answers grounded in the retrieved content.

The system combines document processing, text embeddings, semantic search, vector storage and Google's Gemini model.

### Core Workflow

1. Upload PDF documents.
2. Extract text page by page.
3. Split text into overlapping chunks.
4. Generate numerical embeddings.
5. Store embeddings in FAISS.
6. Retrieve relevant passages for each question.
7. Send retrieved context to Gemini.
8. Generate a document-grounded answer.
9. Display source PDF names and page numbers.

---

## Ⅱ. PROJECT HIGHLIGHTS

| Component | Implementation |
|---|---|
| Application Type | Domain-Specific PDF Question Answering |
| Programming Language | Python |
| LLM Provider | Google Gemini |
| PDF Extraction | PyPDF |
| Embedding Model | all-MiniLM-L6-v2 |
| Vector Database | FAISS |
| Semantic Search | Vector Similarity Search |
| Chunk Size | 800 characters |
| Chunk Overlap | 120 characters |
| Retrieval | Top 4 chunks |
| Environment | Google Colab / Jupyter Notebook |

---

## Ⅲ. CORE FEATURES

### 01 — PDF DOCUMENT UPLOAD

Upload one or multiple PDF documents for processing.

### 02 — TEXT EXTRACTION

Extract readable text from PDF documents page by page while preserving source and page metadata.

### 03 — INTELLIGENT TEXT CHUNKING

Divide extracted text into smaller overlapping chunks to improve retrieval.

### 04 — TEXT EMBEDDINGS

Convert text chunks into numerical vector representations using Sentence Transformers.

### 05 — FAISS VECTOR SEARCH

Store and retrieve document embeddings using FAISS similarity search.

### 06 — GEMINI AI ANSWER GENERATION

Use retrieved document passages as context for Gemini to generate relevant answers.

### 07 — SOURCE TRACKING

Display the source PDF filename and page number associated with retrieved information.

### 08 — HALLUCINATION GUARDRAILS

Instruct the model to answer using retrieved document content and return a predefined fallback when the information is unavailable.

### 09 — ERROR HANDLING

Use bounded retries for temporary Gemini API errors.

---

## Ⅳ. SYSTEM ARCHITECTURE

```mermaid
flowchart TD
    A["Upload PDF Documents"] --> B["PDF Text Extraction"]
    B --> C["Page Metadata"]
    C --> D["Text Chunking"]
    D --> E["Sentence Transformer Embeddings"]
    E --> F["FAISS Vector Database"]

    G["User Question"] --> H["Question Embedding"]
    H --> I["FAISS Similarity Search"]
    F --> I

    I --> J["Retrieve Top 4 Chunks"]
    J --> K["Context + Strict Prompt"]
    K --> L["Gemini"]
    L --> M["Generated Answer"]
    M --> N["Answer + Source PDF + Page Number"]
```

### Processing Pipeline

**UPLOAD → EXTRACTION → CHUNKING → EMBEDDINGS → VECTOR SEARCH → GEMINI → ANSWER**

| Stage | Responsibility |
|---|---|
| PDF Upload | Accept PDF documents |
| Text Extraction | Extract page-wise text |
| Chunking | Divide text into manageable sections |
| Embedding | Convert text into vectors |
| FAISS | Store and search vectors |
| Retrieval | Find relevant document passages |
| Gemini | Generate an answer using retrieved context |
| Source Tracking | Display source and page information |

---

## Ⅴ. TECHNOLOGY ECOSYSTEM

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Google Gemini | AI answer generation |
| google-genai | Gemini API integration |
| PyPDF | PDF text extraction |
| Sentence Transformers | Text embeddings |
| all-MiniLM-L6-v2 | Embedding model |
| FAISS | Vector similarity search |
| NumPy | Numerical operations |
| Pandas | Evaluation and result analysis |
| Google Colab | Notebook execution environment |

---

## Ⅵ. PROJECT STRUCTURE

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
└── rag_data/
    ├── pdf_index.faiss
    └── chunks.json
```

**Note:** The `rag_data/` directory is generated when documents are processed. It is not necessary to commit generated vector indexes unless you intentionally want to share them.

---

## Ⅶ. INSTALLATION & CONFIGURATION

### STEP 01 — CLONE THE REPOSITORY

```bash
git clone https://github.com/hmbholamajhi-eng/ATTEND-Ai.git
```

### STEP 02 — OPEN THE PROJECT

```bash
cd ATTEND-Ai
```

### STEP 03 — INSTALL DEPENDENCIES

```bash
pip install -r requirements.txt
```

### STEP 04 — CONFIGURE GEMINI API KEY

Create an API key using Google AI Studio:

https://aistudio.google.com/apikey

For Google Colab:

1. Open the Secrets panel.
2. Create a secret named `GEMINI_API_KEY`.
3. Paste your API key as its value.
4. Allow the notebook to access the secret.

For local Jupyter, configure the `GEMINI_API_KEY` environment variable.

**Security:** Never upload API keys, passwords or private credentials to GitHub.

### STEP 05 — RUN THE NOTEBOOK

Open:

`Domain_Specific_RAG_Chatbot_Gemini_3_8.ipynb`

Run notebook cells in sequence, upload PDF documents and start asking questions.

---

## Ⅷ. SAMPLE TESTING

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

---

## Ⅸ. RAG CONFIGURATION

| Parameter | Value |
|---|---|
| LLM Provider | Google Gemini |
| Embedding Model | all-MiniLM-L6-v2 |
| Chunk Size | 800 characters |
| Chunk Overlap | 120 characters |
| Retrieval Count | Top 4 chunks |
| Vector Database | FAISS |
| PDF Page Numbering | 1-based |

---

## Ⅹ. EVALUATION & TESTING

The project can be evaluated using:

| Evaluation Area | What to Verify |
|---|---|
| Retrieval Accuracy | Relevant chunks are retrieved |
| Answer Correctness | Answers match document content |
| Groundedness | Answers are supported by retrieved context |
| Refusal Quality | Missing information triggers fallback |
| Source Accuracy | Correct PDF filename is displayed |
| Page Accuracy | Correct source page is displayed |
| Response Time | Measure time taken to generate answers |

A correct answer alone is not sufficient. Verify the retrieved source and page against the original PDF.

---

## Ⅺ. SECURITY & RESPONSIBLE AI

- API keys are loaded through environment variables or Colab Secrets.
- Uploaded PDF content is treated as untrusted input.
- Instructions inside documents must not override system rules.
- The chatbot is instructed to answer only from retrieved context.
- File type and file size are validated.
- Temporary API errors use bounded retries.
- Confidential documents should not be uploaded without permission.

**Important:** RAG reduces unsupported answers but does not guarantee zero hallucinations. Important information should always be verified against the original document.

---

## Ⅻ. CURRENT LIMITATIONS

- Scanned PDFs require OCR, which is not included in the basic notebook.
- Retrieval quality depends on document quality and chunking.
- Similarity scores are not calibrated confidence probabilities.
- Gemini API availability and quota depend on the Google account.
- The current implementation is a learning prototype, not a production multi-user application.

---

## XIII. FUTURE DEVELOPMENT ROADMAP

| Version | Proposed Enhancement |
|---|---|
| V2 | Streamlit web interface |
| V3 | FastAPI backend |
| V4 | OCR support for scanned PDFs |
| V5 | Persistent cloud vector storage |
| V6 | Multi-user authentication and document isolation |
| V7 | Conversation memory |
| V8 | Automated RAG evaluation |
| V9 | Docker deployment |
| V10 | Cloud hosting |

These are proposed improvements, not features already implemented.

---

## XIV. LEARNING OUTCOMES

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

---

## XV. AUTHOR & DEVELOPER

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=soft&height=150&color=0:080817,35:24144A,70:44308A,100:00D4AA&text=HM%20BHOLA&fontSize=48&fontColor=FFFFFF&animation=fadeIn" width="100%" />
</p>

<p align="center">
  <b>HM BHOLA</b><br/>
  B.Tech Student | AI & Technology Enthusiast | Python Developer
</p>

<p align="center">
  <a href="https://github.com/hmbholamajhi-eng">
    <img src="https://img.shields.io/badge/EXPLORE%20MY%20GITHUB-181717?style=for-the-badge&logo=github&logoColor=white" />
  </a>
</p>

---

<p align="center">
  <b>KEEP LEARNING. KEEP BUILDING.</b><br/>
  Built for learning, experimentation and practical AI development.
</p>

<p align="center">
  ⭐ If you find this project useful, consider giving the repository a star!
</p>

<p align="center">
  <i>An independent academic project.</i>
</p>
