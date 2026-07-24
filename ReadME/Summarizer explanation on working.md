# Document Summarizer Module

## Overview

The **Document Summarizer** is the final stage of the MaskaStorage AI
Pipeline.

It generates a concise summary of a cleaned document using **Google
Gemini**.

Pipeline:

``` text
Web Scraper
    ↓
PDF Parser
    ↓
Text Cleaner
    ↓
Text Chunker
    ↓
Embedding Generator
    ↓
Metadata Generator
    ↓
Document Summarizer
```

## Purpose

The summarizer helps users quickly understand the contents of a saved
webpage or PDF without reading the full document.

## Folder Structure

``` text
backend/app/ai/summarizer/
├── __init__.py
├── summarizer.py
└── temp_summarizer.py
```

## Libraries Used

``` python
import os
from dotenv import load_dotenv
from google import genai
```

-   **os** -- Reads environment variables.
-   **python-dotenv** -- Loads `.env` so the API key is available.
-   **google-genai** -- Official Google SDK for Gemini.

## Why an LLM?

Summarization requires understanding the meaning of an entire document.
Unlike cleaning or chunking, this is a semantic task best handled by a
large language model.

## Why Gemini?

-   Excellent summarization quality
-   Fast responses
-   Easy API integration
-   Handles long documents well

## Model Used

`gemini-3.6-flash`

Why: - Fast - High quality - Suitable for production APIs - Configurable
through the constructor

## How summarizer.py Works

### load_dotenv()

Loads environment variables from `.env`.

### api_key = os.getenv(...)

Reads `GEMINI_API_KEY`.

### genai.Client(...)

Creates a reusable Gemini client.

### self.model

Stores the configured Gemini model.

### summarize(text)

1.  Validates the input.
2.  Builds a prompt.
3.  Sends the prompt to Gemini.
4.  Receives the generated summary.
5.  Returns:

``` python
{
    "summary": "..."
}
```

## Prompt

The prompt instructs Gemini to: - Keep the summary concise - Preserve
important ideas - Avoid inventing facts - Return only the summary

## temp_summarizer.py

Purpose: - Verify the API key loads correctly. - Verify the model is
accessible. - Verify summaries are generated successfully.

Workflow:

``` text
Sample Text
    ↓
DocumentSummarizer
    ↓
Gemini API
    ↓
Summary
```

## Responsibilities

Does: - Load Gemini - Generate summaries - Return structured output

Does NOT: - Scrape - Parse PDFs - Clean text - Chunk text - Generate
embeddings - Generate metadata - Store data

## Integration

``` text
Scraper/Parser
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
Backend
```

## Design Decisions

-   Official Google SDK
-   API key stored in `.env`
-   Client initialized once
-   Configurable model
-   Structured dictionary output

## Future Improvements

-   Bullet summaries
-   Variable summary length
-   Streaming
-   Retry logic

## Status

**Module:** Document Summarizer

**LLM:** Google Gemini

**Model:** gemini-3.6-flash

**Status:** ✅ Completed

**Owner:** Sriganesh -- AI Pipeline Engineer
