# AI Pipeline Module (`pipeline.py`)

## Overview

The **AI Pipeline** is the central orchestrator of the MaskaStorage AI system.

Unlike the other AI modules, it does **not perform AI processing itself**. Instead, it coordinates all previously built modules and executes them in the correct sequence.

It serves as the **single entry point** for processing both webpages and PDF documents.

---

## Position in the AI Pipeline

```text
                User Input
                     │
         ┌───────────┴───────────┐
         │                       │
         ▼                       ▼
   Web Scraper              PDF Parser
         │                       │
         └───────────┬───────────┘
                     ▼
              Text Cleaner
                     ▼
              Text Chunker
                     ▼
          Embedding Generator
                     ▼
          Metadata Generator
                     ▼
         Gemini Document Summarizer
                     ▼
                AI Pipeline
                     ▼
             Backend / Database
```

---

## Purpose

Instead of requiring the backend to call every AI module individually, the backend interacts with only one class:

```python
pipeline = AIPipeline()
```

The backend simply calls:

```python
pipeline.process_url(url)
pipeline.process_pdf(pdf_path)
```

The pipeline automatically performs every required AI operation and returns one structured result.

---

## Folder Structure

```text
backend/
└── app/
    └── ai/
        ├── pipeline.py
        └── temp_pipeline.py
```

---

## Modules Used

| Module | Responsibility |
|---------|----------------|
| WebScraper | Extract webpage content |
| PDFParser | Extract PDF text |
| TextCleaner | Clean extracted text |
| TextChunker | Split text into semantic chunks |
| EmbeddingGenerator | Generate embeddings |
| MetadataGenerator | Generate metadata |
| DocumentSummarizer | Generate AI summaries |

The pipeline itself performs **no AI processing**. It only coordinates these modules.

---

## AIPipeline

### Constructor

```python
pipeline = AIPipeline()
```

Initializes each AI module once so the embedding model and Gemini client can be reused.

---

### process_url(url)

Workflow:

```text
URL
 ↓
WebScraper
 ↓
Cleaner
 ↓
Chunker
 ↓
Embeddings
 ↓
Metadata
 ↓
Summarizer
 ↓
Structured Output
```

---

### process_pdf(pdf_path)

Workflow:

```text
PDF
 ↓
PDFParser
 ↓
Cleaner
 ↓
Chunker
 ↓
Embeddings
 ↓
Metadata
 ↓
Summarizer
 ↓
Structured Output
```

---

## Output Structure

```python
{
    "source_type": "...",
    "document": {...},
    "cleaned_text": "...",
    "chunks": [...],
    "embeddings": [...],
    "metadata": {...},
    "summary": {...}
}
```

### document

For URLs:

```python
{
    "url": "...",
    "title": "...",
    "author": "...",
    "date": "...",
    "filename": None,
    "page_count": None
}
```

For PDFs:

```python
{
    "url": None,
    "title": None,
    "author": None,
    "date": None,
    "filename": "...",
    "page_count": ...
}
```

### chunks

Contains:

- chunk_id
- text
- length

### embeddings

Contains:

- chunk_id
- embedding vector

These are intended for storage in ChromaDB.

### metadata

Contains language, word count, character count, reading time, keywords, chunk count and processing timestamp.

### summary

Contains the Gemini-generated summary.

---

## temp_pipeline.py

### Purpose

Used to verify the complete AI pipeline before backend integration.

### Run

```bash
cd backend
python -m app.ai.temp_pipeline
```

Choose:

```text
1. URL
2. PDF
```

The script executes the complete pipeline and prints:

- Document details
- Summary
- Metadata
- Chunk information
- Embedding information

---

## Responsibilities

### Does

- Coordinate all AI modules
- Process URLs
- Process PDFs
- Return one standardized output

### Does Not

- Scrape webpages
- Parse PDFs
- Clean text
- Chunk text
- Generate embeddings
- Generate metadata
- Generate summaries

---

## Status

**Module:** AI Pipeline

**Purpose:** AI Workflow Orchestrator

**Status:** ✅ Completed

**Owner:** Sriganesh – AI Pipeline Engineer
