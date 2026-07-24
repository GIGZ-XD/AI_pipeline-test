# Text Cleaner Module

## Overview

The **Text Cleaner** is the third stage of the AI Pipeline in
**MaskaStorage**.

Its purpose is to normalize text extracted from either the **Web
Scraper** or **PDF Parser** before it is passed to the Chunker. The
cleaner improves consistency while preserving the original meaning of
the content.

Pipeline:

``` text
Web Scraper
      │
      ▼
PDF Parser
      │
      ▼
Text Cleaner   ← This Module
      │
      ▼
Chunker
```

------------------------------------------------------------------------

## Folder Structure

``` text
backend/
└── app/
    └── ai/
        └── cleaner/
            ├── cleaner.py
            ├── temp_cleaner.py
            └── __init__.py
```

------------------------------------------------------------------------

# cleaner.py

This is the production module. It is imported by the backend whenever
extracted text needs to be cleaned.

## Import

``` python
import re
```

### Why?

`re` is Python's Regular Expression module. It is used to efficiently
search, replace and normalize text patterns.

------------------------------------------------------------------------

## Class

``` python
class TextCleaner:
```

### Why use a class?

Encapsulating the cleaning logic inside a class makes the module
reusable, maintainable and consistent with the rest of the AI pipeline.

Other modules follow the same pattern:

-   WebScraper
-   PDFParser
-   TextCleaner

------------------------------------------------------------------------

## Module Docstring

Explains:

-   What the module is responsible for
-   What it intentionally does **not** do

This follows the **Single Responsibility Principle**.

------------------------------------------------------------------------

## clean() Method

``` python
def clean(self, text: str) -> str:
```

### Parameters

-   **self** -- Reference to the current object.
-   **text** -- Raw text extracted from a webpage or PDF.

### Return Type

Returns a cleaned **string**.

------------------------------------------------------------------------

## Step-by-Step Explanation

### 1. Input Validation

``` python
if not isinstance(text, str):
    raise ValueError(...)
```

Ensures the cleaner only accepts strings.

------------------------------------------------------------------------

### 2. Replace Tabs

``` python
text = text.replace("\t", " ")
```

Converts tab characters into spaces.

------------------------------------------------------------------------

### 3. Normalize Line Endings

``` python
text = text.replace("\r", "\n")
```

Standardizes Windows, Linux and macOS line endings.

------------------------------------------------------------------------

### 4. Remove Non-Printable Characters

``` python
re.sub(r"[^\x20-\x7E\n]", "", text)
```

Removes invisible control characters while preserving printable text and
newlines.

------------------------------------------------------------------------

### 5. Remove Multiple Spaces

``` python
re.sub(r"[ ]{2,}", " ", text)
```

Collapses repeated spaces into a single space.

------------------------------------------------------------------------

### 6. Normalize Blank Lines

``` python
re.sub(r"\n{3,}", "\n\n", text)
```

Keeps paragraph spacing while removing excessive blank lines.

------------------------------------------------------------------------

### 7. Trim Whitespace

``` python
text.strip()
```

Removes whitespace from the beginning and end of the text.

------------------------------------------------------------------------

### 8. Return Clean Text

``` python
return text
```

Returns normalized text without changing its meaning.

------------------------------------------------------------------------

### Exception Handling

``` python
except Exception as e:
    raise RuntimeError(...)
```

Provides a meaningful error message if cleaning fails.

------------------------------------------------------------------------

# temp_cleaner.py

## Purpose

`temp_cleaner.py` is a **development-only testing script**.

It allows the cleaner to be tested independently without running the
frontend or backend.

Example workflow:

``` text
Raw Sample Text
        │
        ▼
 temp_cleaner.py
        │
        ▼
TextCleaner.clean()
        │
        ▼
 View Cleaned Output
```

Once the backend integrates this module, `temp_cleaner.py` can be
deleted or replaced with formal unit tests.

------------------------------------------------------------------------

# Responsibilities

The cleaner **does**:

-   Remove unnecessary whitespace
-   Replace tabs
-   Normalize line breaks
-   Remove non-printable characters
-   Preserve paragraphs

The cleaner **does not**:

-   Chunk text
-   Generate embeddings
-   Summarize content
-   Generate metadata
-   Change wording or meaning

------------------------------------------------------------------------

# Integration

The output of this module becomes the input for the **Chunker**.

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
Chunker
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

# Libraries Used

-   Python `re` (Regular Expressions)

------------------------------------------------------------------------

# Status

**Module:** Text Cleaner

**Status:** ✅ Completed

**Owner:** Sriganesh -- AI Pipeline Engineer
