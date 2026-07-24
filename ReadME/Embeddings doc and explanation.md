# Embedding Generator Module

## Overview

The **Embedding Generator** is the fifth stage of the MaskaStorage AI
Pipeline.

Its job is to convert each text chunk into a dense numerical vector
(embedding). These vectors capture the semantic meaning of the text and
are later stored in the vector database for similarity search.

Pipeline:

``` text
Web Scraper
      │
      ▼
PDF Parser
      │
      ▼
Text Cleaner
      │
      ▼
Text Chunker
      │
      ▼
Embedding Generator  ← This Module
      │
      ▼
Vector Database
```

------------------------------------------------------------------------

# Why are Embeddings Needed?

Computers cannot understand plain text the way humans do.

Example chunk:

``` text
Artificial Intelligence is transforming healthcare.
```

The embedding model converts it into a vector:

``` text
[0.0069, -0.0142, 0.0871, ...]
```

This numerical representation preserves the **meaning** of the sentence,
allowing semantic search instead of simple keyword matching.

------------------------------------------------------------------------

# Folder Structure

``` text
backend/
└── app/
    └── ai/
        └── embeddings/
            ├── embeddings.py
            ├── temp_embeddings.py
            └── __init__.py
```

------------------------------------------------------------------------

# Library Used

``` python
from sentence_transformers import SentenceTransformer
```

## Why Sentence Transformers?

We chose **Sentence Transformers** because it:

-   Generates high-quality semantic embeddings
-   Runs locally (no paid API required)
-   Integrates easily with Hugging Face models
-   Is widely used in production RAG systems

### Model Used

``` text
BAAI/bge-small-en-v1.5
```

Reasons for choosing it:

-   384-dimensional embeddings
-   Fast inference
-   Excellent retrieval performance
-   Lightweight enough for local development

------------------------------------------------------------------------

# embeddings.py

This is the production module responsible for embedding generation.

------------------------------------------------------------------------

# Class

``` python
class EmbeddingGenerator:
```

The class encapsulates the embedding model and generation logic,
matching the architecture of the previous modules.

------------------------------------------------------------------------

# **init**()

``` python
def __init__(self, model_name="BAAI/bge-small-en-v1.5"):
```

## Purpose

The constructor runs automatically when an object is created.

Example:

``` python
generator = EmbeddingGenerator()
```

Inside the constructor:

``` python
self.model = SentenceTransformer(model_name)
```

The model is downloaded (only the first time), loaded into memory once,
and reused for every embedding request.

Loading the model once is much faster than loading it for every chunk.

------------------------------------------------------------------------

# generate()

``` python
def generate(self, chunks: list) -> list:
```

Accepts a list of chunk dictionaries and returns the same chunks with
embeddings attached.

------------------------------------------------------------------------

# Input Validation

``` python
if not isinstance(chunks, list):
```

Ensures the input is a list.

------------------------------------------------------------------------

``` python
if len(chunks) == 0:
```

Rejects empty inputs.

------------------------------------------------------------------------

# Processing Each Chunk

``` python
for chunk in chunks:
```

Processes one chunk at a time.

Each chunk is expected to contain:

``` python
{
    "chunk_id": ...,
    "text": ...,
    "length": ...
}
```

------------------------------------------------------------------------

# Check Required Field

``` python
if "text" not in chunk:
```

Every chunk must contain text.

Without it, an embedding cannot be generated.

------------------------------------------------------------------------

# Generate Embedding

``` python
embedding = self.model.encode(
    chunk["text"],
    normalize_embeddings=True
)
```

The embedding model converts the chunk into a 384-dimensional vector.

## Why normalize_embeddings=True?

Normalization scales vectors to a consistent length, making cosine
similarity comparisons more accurate and improving retrieval quality.

------------------------------------------------------------------------

# Convert to List

``` python
embedding.tolist()
```

The model returns a NumPy array.

Converting it to a Python list makes it JSON serializable and easier to
store in databases such as MongoDB.

------------------------------------------------------------------------

# Structured Output

Instead of replacing the chunk, we enrich it:

``` python
{
    "chunk_id": 1,
    "text": "...",
    "length": 987,
    "embedding": [...]
}
```

Keeping the original text makes downstream retrieval and debugging much
easier.

------------------------------------------------------------------------

# Return

Returns a list of enriched chunks ready for storage or retrieval.

------------------------------------------------------------------------

# Exception Handling

Unexpected errors are wrapped as:

``` text
Embedding Generation Error: ...
```

This gives the backend meaningful error messages.

------------------------------------------------------------------------

# temp_embeddings.py

## Purpose

`temp_embeddings.py` is a development-only script used to verify that
the embedding model loads correctly and generates vectors.

It avoids running the complete backend during development.

Workflow:

``` text
Sample Chunks
      │
      ▼
temp_embeddings.py
      │
      ▼
EmbeddingGenerator.generate()
      │
      ▼
Display Embedding Information
```

The script prints:

-   Total chunks processed
-   Chunk ID
-   Chunk length
-   Embedding dimension
-   First few embedding values

Only the first 10 values are displayed because a complete embedding
contains 384 numbers.

------------------------------------------------------------------------

# What Happened During the First Run?

The first execution downloaded:

-   Model weights
-   Tokenizer
-   Configuration files

These are cached locally (typically under `~/.cache/huggingface/`), so
subsequent runs load the model much faster.

The warning about an unauthenticated Hugging Face request is expected
during development and does not affect functionality.

------------------------------------------------------------------------

# Responsibilities

The Embedding Generator **does**:

-   Load the embedding model
-   Generate semantic embeddings
-   Return structured chunk data with embeddings

The Embedding Generator **does not**:

-   Chunk text
-   Summarize documents
-   Generate metadata
-   Store vectors
-   Query the vector database

------------------------------------------------------------------------

# Integration

``` text
Web Scraper
      │
      ▼
PDF Parser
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
Vector Database (Retrieval Team)
```

------------------------------------------------------------------------

# Design Decisions

-   Used Sentence Transformers instead of cloud APIs.
-   Selected `BAAI/bge-small-en-v1.5` for speed and quality.
-   Loaded the model once inside `__init__()`.
-   Preserved chunk metadata alongside embeddings.
-   Normalized embeddings for better similarity search.

------------------------------------------------------------------------

# Future Improvements

-   Batch multiple chunks into a single `encode()` call for faster
    processing.
-   Support GPU acceleration automatically when available.
-   Make the embedding model configurable through application settings.

------------------------------------------------------------------------

# Status

**Module:** Embedding Generator

**Status:** ✅ Completed

**Owner:** Sriganesh -- AI Pipeline Engineer
