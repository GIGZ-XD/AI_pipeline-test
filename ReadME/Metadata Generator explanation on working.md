# Metadata Generator Module

## Overview

The **Metadata Generator** is the sixth stage of the MaskaStorage AI
Pipeline.

Its purpose is to extract useful information **about** a document
without changing the document itself. This metadata helps organize,
filter, search, and display saved knowledge inside the application.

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
Embedding Generator
      │
      ▼
Metadata Generator  ← This Module
      │
      ▼
Summarizer
```

------------------------------------------------------------------------

# What is Metadata?

Metadata is **data about data**.

Example document:

``` text
Artificial Intelligence is transforming healthcare...
```

Generated metadata:

``` json
{
  "language": "en",
  "word_count": 2458,
  "character_count": 15678,
  "reading_time_minutes": 12,
  "keywords": [
    "Artificial Intelligence",
    "Healthcare"
  ]
}
```

The document remains unchanged; only descriptive information is
produced.

------------------------------------------------------------------------

# Folder Structure

``` text
backend/
└── app/
    └── ai/
        └── metadata/
            ├── metadata.py
            ├── temp_metadata.py
            └── __init__.py
```

------------------------------------------------------------------------

# Libraries Used

``` python
from datetime import datetime
from langdetect import detect
import yake
```

## Why these libraries?

### datetime

Used to record when metadata was generated.

### langdetect

Detects the language of the document automatically.

### YAKE

**Yet Another Keyword Extractor**

Chosen because it:

-   Works offline
-   Does not require an LLM
-   Is lightweight
-   Produces high-quality keywords

------------------------------------------------------------------------

# metadata.py

This is the production module responsible for metadata generation.

------------------------------------------------------------------------

# Class

``` python
class MetadataGenerator:
```

Encapsulates all metadata generation logic inside a reusable class,
keeping the design consistent with the other AI modules.

------------------------------------------------------------------------

# **init**()

``` python
def __init__(self):
```

Runs automatically when:

``` python
generator = MetadataGenerator()
```

Inside the constructor:

``` python
self.keyword_extractor = yake.KeywordExtractor(
    lan="en",
    n=2,
    top=10
)
```

### Why?

The keyword extractor is created once and reused.

### Parameters

-   `lan="en"` → English keyword extraction.
-   `n=2` → Allows one-word and two-word key phrases.
-   `top=10` → Returns the ten highest-ranked keywords.

------------------------------------------------------------------------

# generate()

``` python
def generate(...)
```

Generates metadata for a cleaned document.

Inputs:

-   text
-   filename (optional)
-   title (optional)
-   chunk_count (optional)

Returns:

A metadata dictionary.

------------------------------------------------------------------------

# Input Validation

``` python
if not isinstance(text, str):
```

Ensures the input is a string.

------------------------------------------------------------------------

``` python
if not text.strip():
```

Rejects empty documents.

------------------------------------------------------------------------

# Word Count

``` python
words = text.split()
word_count = len(words)
```

Splits the document into words and counts them.

------------------------------------------------------------------------

# Character Count

``` python
character_count = len(text)
```

Counts every character in the document.

------------------------------------------------------------------------

# Reading Time

``` python
reading_time = max(
    1,
    round(word_count / 200)
)
```

Assumes an average reading speed of **200 words per minute**.

`max(1, ...)` guarantees at least one minute for very short documents.

------------------------------------------------------------------------

# Language Detection

``` python
language = detect(text)
```

Automatically detects the document language.

If detection fails:

``` python
language = "unknown"
```

This prevents the pipeline from crashing.

------------------------------------------------------------------------

# Keyword Extraction

``` python
keywords = self.keyword_extractor.extract_keywords(text)
```

Returns keyword-score pairs.

Example:

``` python
[
    ("Artificial Intelligence", 0.01),
    ("Healthcare", 0.03)
]
```

Only the keywords are kept:

``` python
keywords = [
    keyword
    for keyword, score in keywords
]
```

------------------------------------------------------------------------

# Metadata Dictionary

Builds a structured result:

``` python
{
    "title": "...",
    "filename": "...",
    "language": "...",
    "word_count": ...,
    "character_count": ...,
    "reading_time_minutes": ...,
    "chunk_count": ...,
    "keywords": [...],
    "processed_at": "..."
}
```

This format is easy for the backend to store and the frontend to
display.

------------------------------------------------------------------------

# processed_at

``` python
datetime.utcnow().isoformat()
```

Stores the generation timestamp using the ISO-8601 standard.

------------------------------------------------------------------------

# Return

Returns the completed metadata dictionary.

------------------------------------------------------------------------

# Exception Handling

Unexpected failures become:

``` text
Metadata Generation Error: ...
```

making debugging easier.

------------------------------------------------------------------------

# temp_metadata.py

## Purpose

`temp_metadata.py` is a development-only testing script.

It allows metadata generation to be tested independently of the frontend
and backend.

Workflow:

``` text
Sample Text
      │
      ▼
temp_metadata.py
      │
      ▼
MetadataGenerator.generate()
      │
      ▼
Display Metadata
```

The script prints:

-   Title
-   Filename
-   Language
-   Word count
-   Character count
-   Reading time
-   Chunk count
-   Keywords
-   Processing timestamp

Once backend integration is complete, this file can be removed or
replaced with automated tests.

------------------------------------------------------------------------

# Responsibilities

The Metadata Generator **does**:

-   Detect language
-   Count words
-   Count characters
-   Estimate reading time
-   Extract keywords
-   Generate processing metadata

The Metadata Generator **does not**:

-   Modify document text
-   Generate embeddings
-   Summarize documents
-   Store data in databases
-   Query vector databases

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
Metadata Generator
      │
      ▼
Summarizer
```

------------------------------------------------------------------------

# Design Decisions

-   Used deterministic algorithms instead of an LLM.
-   Selected YAKE for lightweight offline keyword extraction.
-   Loaded the keyword extractor once inside `__init__()`.
-   Returned a structured dictionary for easy backend integration.
-   Made filename, title and chunk count optional for flexibility.

------------------------------------------------------------------------

# Future Improvements

-   Support multilingual keyword extraction.
-   Include page count and author automatically.
-   Add document classification (research paper, article, notes, etc.).
-   Add readability metrics.

------------------------------------------------------------------------

# Status

**Module:** Metadata Generator

**Status:** ✅ Completed

**Owner:** Sriganesh -- AI Pipeline Engineer
