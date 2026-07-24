# Text Chunker Module

## Overview

The **Text Chunker** is the fourth stage of the MaskaStorage AI
Pipeline.

After the Web Scraper or PDF Parser extracts text and the Text Cleaner
normalizes it, the Chunker divides the cleaned document into smaller,
meaningful pieces called **chunks**. These chunks are later converted
into vector embeddings for semantic search.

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
Text Chunker   ← This Module
      │
      ▼
Embeddings
```

------------------------------------------------------------------------

# Why Chunking is Needed

Embedding an entire book, research paper or long article as a single
vector is inefficient and reduces retrieval quality.

Instead, the document is divided into overlapping chunks.

Example:

``` text
Large Document
      │
      ▼
Chunk 1
Chunk 2
Chunk 3
Chunk 4
```

Each chunk receives its own embedding, making retrieval far more
accurate.

------------------------------------------------------------------------

# Folder Structure

``` text
backend/
└── app/
    └── ai/
        └── chunker/
            ├── chunker.py
            ├── temp_chunker.py
            └── __init__.py
```

------------------------------------------------------------------------

# Libraries Used

``` python
from langchain_text_splitters import RecursiveCharacterTextSplitter
```

## Why LangChain?

Rather than manually splitting text every N characters, LangChain
attempts to preserve semantic meaning by splitting in this order:

1.  Paragraphs (`\\n\\n`)
2.  Lines (`\\n`)
3.  Sentences (`.`)
4.  Spaces
5.  Characters (only as a last resort)

This produces much more meaningful chunks.

------------------------------------------------------------------------

# chunker.py

This is the production module.

The backend imports this class whenever cleaned text needs to be
converted into chunks.

------------------------------------------------------------------------

# Class

``` python
class TextChunker:
```

Encapsulates all chunking logic into a reusable component.

This keeps the architecture consistent with:

-   WebScraper
-   PDFParser
-   TextCleaner
-   TextChunker

------------------------------------------------------------------------

# **init**()

``` python
def __init__(
    self,
    chunk_size=1000,
    chunk_overlap=200
):
```

## Why use **init**?

`__init__()` is the constructor.

It runs automatically whenever an object is created.

Example:

``` python
chunker = TextChunker()
```

During creation, the Recursive Character Text Splitter is initialized
only once.

------------------------------------------------------------------------

# chunk_size

``` python
chunk_size=1000
```

Maximum number of characters allowed in each chunk.

Example:

``` text
1000 characters

↓

Chunk 1
```

------------------------------------------------------------------------

# chunk_overlap

``` python
chunk_overlap=200
```

The last 200 characters of one chunk are repeated in the next.

Why?

Suppose one sentence gets split.

Without overlap:

``` text
Chunk 1
The capital of France is

Chunk 2
Paris.
```

With overlap:

``` text
Chunk 1
The capital of France is Paris.

Chunk 2
France is Paris...
```

Important context is preserved.

------------------------------------------------------------------------

# Separators

``` python
separators=[
    "\\n\\n",
    "\\n",
    ". ",
    " ",
    ""
]
```

The splitter tries these separators in order.

## 1. Paragraphs

Preferred split location.

## 2. New Lines

If paragraphs are too large.

## 3. Sentences

Keeps complete thoughts together.

## 4. Spaces

If sentence splitting isn't enough.

## 5. Characters

Used only when no better separator exists.

------------------------------------------------------------------------

# chunk()

``` python
def chunk(self, text: str) -> list:
```

Accepts cleaned text and returns structured chunks.

------------------------------------------------------------------------

# Input Validation

``` python
if not isinstance(text, str):
```

Ensures only strings are accepted.

------------------------------------------------------------------------

``` python
if not text.strip():
```

Rejects empty documents.

------------------------------------------------------------------------

# Splitting

``` python
chunks = self.splitter.split_text(text)
```

LangChain performs recursive semantic splitting using the configured
rules.

------------------------------------------------------------------------

# Structured Output

Instead of returning plain strings, each chunk becomes:

``` python
{
    "chunk_id": 1,
    "text": "...",
    "length": 987
}
```

## Why?

Future modules can easily attach:

-   embeddings
-   metadata
-   retrieval score
-   source information

without changing the data structure.

------------------------------------------------------------------------

# Loop

``` python
for index, chunk in enumerate(chunks):
```

Processes every generated chunk.

`enumerate()` automatically provides the chunk number.

------------------------------------------------------------------------

# Return

Returns a list of dictionaries.

Example:

``` python
[
    {
        "chunk_id":1,
        "text":"...",
        "length":987
    },
    {
        "chunk_id":2,
        "text":"...",
        "length":991
    }
]
```

------------------------------------------------------------------------

# Exception Handling

Unexpected errors are converted into:

``` text
Chunking Error: ...
```

making backend debugging easier.

------------------------------------------------------------------------

# temp_chunker.py

## Purpose

`temp_chunker.py` is **only for development and testing**.

It allows the Chunker to be tested independently without running the
frontend or backend.

Workflow:

``` text
Sample Text
     │
     ▼
temp_chunker.py
     │
     ▼
TextChunker.chunk()
     │
     ▼
Display Chunks
```

It prints:

-   Total chunks
-   Chunk ID
-   Chunk length
-   Preview of each chunk

Once backend integration is complete, this file can be removed or
replaced by automated unit tests.

------------------------------------------------------------------------

# Responsibilities

The Chunker **does**:

-   Split cleaned text
-   Preserve context with overlap
-   Return structured chunk objects

The Chunker **does not**:

-   Generate embeddings
-   Summarize text
-   Store data
-   Generate metadata
-   Call any LLM

------------------------------------------------------------------------

# Integration

``` text
URL
 │
 ▼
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
Embeddings
 │
 ▼
Summarizer
 │
 ▼
Metadata
```

------------------------------------------------------------------------

# Design Decisions

-   Used LangChain's `RecursiveCharacterTextSplitter` instead of manual
    splitting.
-   Configurable `chunk_size` and `chunk_overlap`.
-   Preserved semantic boundaries whenever possible.
-   Returned structured dictionaries instead of raw strings for future
    extensibility.

------------------------------------------------------------------------

# Future Improvements

-   Token-based chunking for specific embedding models.
-   Adaptive chunk sizes.
-   Document/page metadata per chunk.
-   Source document references.

------------------------------------------------------------------------

# Status

**Module:** Text Chunker

**Status:** ✅ Completed

**Owner:** Sriganesh -- AI Pipeline Engineer
