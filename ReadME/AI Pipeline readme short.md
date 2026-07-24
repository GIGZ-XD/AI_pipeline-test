# MaskaStorage AI Pipeline

The AI Pipeline is responsible for transforming raw webpages and PDF documents into structured, AI-ready knowledge for the MaskaStorage platform.

It extracts textual content, cleans and preprocesses the data, divides documents into semantic chunks, generates vector embeddings, creates document metadata, produces AI-generated summaries, and returns a standardized output for storage and retrieval.

The pipeline supports both **web URLs** and **PDF documents**, providing a unified interface for document ingestion.

---

# Features

- Webpage content extraction
- PDF text extraction
- Text preprocessing and normalization
- Semantic document chunking
- Vector embedding generation
- Automatic metadata extraction
- AI-powered document summarization
- Unified processing pipeline
- Production-ready modular architecture

---

# AI Pipeline Workflow

```
User Upload (URL / PDF)
          │
          ▼
  Web Scraper / PDF Parser
          │
          ▼
     Text Cleaner
          │
          ▼
     Text Chunker
          │
          ▼
 Embedding Generator
          │
          ▼
 Metadata Generator
          │
          ▼
 Document Summarizer
          │
          ▼
 Structured AI Output
          │
      MongoDB + ChromaDB
```

---

# Project Structure

```
backend/
└── app/
    └── ai/
        ├── url_scrapper/
        ├── pdf_parser/
        ├── cleaner/
        ├── chunker/
        ├── embeddings/
        ├── metadata/
        ├── summarizer/
        ├── pipeline.py
        └── temp_pipeline.py
```

---

# Modules

## Web Scraper

Downloads webpages and extracts readable content using **Requests** and **Trafilatura**.

**Output**

- URL
- Title
- Author
- Publication Date
- Extracted Text

---

## PDF Parser

Extracts text from uploaded PDF documents using **PyMuPDF**.

**Output**

- Filename
- Page Count
- Extracted Text

---

## Text Cleaner

Normalizes extracted text by removing:

- Tabs
- Excess whitespace
- Non-printable characters
- Formatting inconsistencies

---

## Text Chunker

Splits cleaned text into overlapping semantic chunks using LangChain's **RecursiveCharacterTextSplitter**.

Configuration:

- Chunk Size: **1000**
- Chunk Overlap: **200**

---

## Embedding Generator

Converts every chunk into a semantic vector using:

**Sentence Transformers**

Model:

```
BAAI/bge-small-en-v1.5
```

Embedding Dimension:

```
384
```

---

## Metadata Generator

Automatically generates:

- Language
- Word Count
- Character Count
- Reading Time
- Keywords
- Chunk Count
- Processing Timestamp

---

## Document Summarizer

Generates concise document summaries using Google's Gemini LLM.

Model:

```
gemini-3.6-flash
```

Summary Length:

- Maximum 150 words

---

## AI Pipeline

Coordinates all modules and exposes two public methods:

```python
pipeline.process_url(url)

pipeline.process_pdf(pdf_path)
```

Returns a standardized output containing:

- Document Information
- Summary
- Metadata
- Chunks
- Embeddings

---

# Technologies Used

| Technology | Purpose |
|------------|---------|
| Python | Core programming language |
| Requests | HTTP requests |
| Trafilatura | Webpage content extraction |
| PyMuPDF | PDF parsing |
| Regular Expressions | Text cleaning |
| LangChain Text Splitters | Semantic chunking |
| Sentence Transformers | Embedding generation |
| BAAI/bge-small-en-v1.5 | Embedding model |
| LangDetect | Language detection |
| YAKE | Keyword extraction |
| Google GenAI SDK | Gemini API |
| Gemini 3.6 Flash | Document summarization |
| python-dotenv | Environment variable management |

---

# Installation

Install all dependencies:

```bash
pip install -r requirements.txt
```

---

# Environment Variables

Create a `.env` file inside the backend directory.

```env
GEMINI_API_KEY=YOUR_API_KEY
```

---

# Running Individual Modules

Each module contains a temporary testing script.

Examples:

```bash
python temp_scraper.py
```

```bash
python temp_parser.py
```

```bash
python temp_cleaner.py
```

```bash
python temp_chunker.py
```

```bash
python temp_embeddings.py
```

```bash
python temp_metadata.py
```

```bash
python temp_summarizer.py
```

---

# Running the Complete Pipeline

From the backend directory:

```bash
python -m app.ai.temp_pipeline
```

The script allows testing both:

- URL Processing
- PDF Processing

and displays the complete AI pipeline output.

---

# Future Improvements

- ChromaDB integration
- MongoDB integration
- Background task processing
- OCR support
- Multi-language support
- Hybrid retrieval
- Async processing

---

# Author

**Sriganesh D**

AI Pipeline Engineer

IBM CSR Internship

MaskaStorage
