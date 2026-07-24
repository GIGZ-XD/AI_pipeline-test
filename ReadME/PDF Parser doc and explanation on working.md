# PDF Parser Documentation

## Overview

The PDF Parser is the second ingestion module of the AI pipeline. Its responsibility is to read a PDF document, extract all readable text from every page, and return the extracted content in a structured format.

Unlike the URL Scraper, which retrieves webpages from the internet, the PDF Parser works with PDF documents stored locally.

The parser **does not** perform:

* Text cleaning
* Chunking
* Embedding generation
* Metadata generation
* Summarization

Those tasks belong to later stages of the AI pipeline.

---

# Position in the AI Pipeline

```text
Local PDF
    │
    ▼
PDF Parser
    │
    ▼
Extracted Text
    │
    ▼
Cleaner
    │
    ▼
Chunker
    │
    ▼
Embeddings
    │
    ▼
Summarizer
```

The parser has only one responsibility:

> Convert a PDF into machine-readable text.

---

# Project Structure

```text
backend/
│
├── app/
│   ├── ai/
│   │   ├── parser.py
│   │   ├── temp_parser.py
│   │   └── __init__.py
│   │
│   └── __init__.py
```

---

# Why is `__init__.py` Present Here Too?

Every folder that behaves as a Python package contains an `__init__.py`.

Even if it is empty, it tells Python

> "This folder contains importable Python modules."

Without it, importing modules from the package can become inconsistent depending on the environment and project configuration.

Example:

```python
from app.ai.parser import PDFParser
```

works because Python recognizes `app` and `ai` as packages.

---

## Why is it Empty?

Most packages don't need initialization code.

Sometimes developers expose commonly used classes:

```python
from .parser import PDFParser
```

allowing

```python
from app.ai import PDFParser
```

instead of

```python
from app.ai.parser import PDFParser
```

Our project currently doesn't require that, so the file is intentionally empty.

---

# Source Code Walkthrough

```python
import os
import fitz
```

---

# Why `os`?

Python's built-in **os** module provides operating system functionality.

In this parser it is used for two tasks:

* Checking whether the PDF actually exists
* Extracting the filename from its full path

Instead of manually manipulating file paths,

```python
os.path.isfile(path)
```

and

```python
os.path.basename(path)
```

work correctly on Windows, Linux, and macOS.

---

# Why PyMuPDF (`fitz`)?

Several Python libraries can read PDFs.

| Library    | Purpose                    |
| ---------- | -------------------------- |
| PyPDF2     | Basic PDF reading          |
| pdfplumber | Tables and layouts         |
| PDFMiner   | Detailed text extraction   |
| PyMuPDF    | Fast, accurate PDF parsing |

PyMuPDF (imported as **fitz**) was chosen because it offers

* High extraction accuracy
* Excellent performance
* Easy API
* Support for images and annotations in future extensions
* Production-ready reliability

---

# Class Definition

```python
class PDFParser:
```

The parser is encapsulated inside a class.

Advantages:

* Organized code
* Easy reuse
* Easier future expansion
* Supports object-oriented design

Creating the parser:

```python
parser = PDFParser()
```

---

# Why is there no `__init__()`?

Unlike the URL Scraper, the PDF Parser has **no configuration** to initialize.

It doesn't need

* headers
* API keys
* database connections
* reusable objects

Therefore Python automatically provides a default constructor.

Writing

```python
def __init__(self):
    pass
```

would behave exactly the same.

So we simply omit it.

---

# Main Function

```python
def parse(self, pdf_path: str):
```

Input:

```text
PDF file path
```

Output:

```python
{
    ...
}
```

---

# File Existence Check

```python
if not os.path.isfile(pdf_path):
```

Before opening a file we verify that it actually exists.

Example:

```text
notes.pdf
```

↓

Exists

↓

Continue.

If

```text
random.pdf
```

does not exist,

Python raises

```python
FileNotFoundError
```

This prevents unnecessary crashes later.

---

# Extension Validation

```python
if not pdf_path.lower().endswith(".pdf"):
```

Even if a file exists,

it might be

```text
notes.txt
```

or

```text
image.png
```

Attempting to parse those as PDFs would fail.

Therefore we validate that the file extension is `.pdf`.

If not,

```python
raise ValueError(...)
```

is raised.

---

# Opening the PDF

```python
document = fitz.open(pdf_path)
```

PyMuPDF reads the document from disk.

Think of it like opening a book.

After this,

Python can access

* pages
* images
* fonts
* metadata

and other PDF components.

---

# Preparing Storage

```python
extracted_text = []
```

An empty list is created.

Why?

Each page is extracted individually.

Instead of one huge string,

we temporarily store

```text
Page 1

Page 2

Page 3
```

inside a list.

---

# Reading Every Page

```python
for page in document:
```

A PDF may contain

* 1 page
* 5 pages
* 200 pages

Instead of writing

```python
page1
page2
page3
```

we loop through every page automatically.

---

# Extracting Text

```python
page.get_text()
```

This tells PyMuPDF

> "Extract every readable character from this page."

The result is plain text.

Example:

```text
Artificial Intelligence

AI is the simulation...
```

---

# Appending Each Page

```python
extracted_text.append(...)
```

After every iteration,

the list grows.

Example:

```python
[
    Page1,
    Page2,
    Page3
]
```

---

# Closing the PDF

```python
document.close()
```

Why close it?

Opening a PDF consumes system resources.

Closing it

* releases memory
* closes file handles
* prevents resource leaks

This is considered good programming practice.

---

# Returning Structured Data

```python
return {
```

The parser returns

```python
{
    "filename": ...,
    "page_count": ...,
    "text": ...
}
```

---

# Why `os.path.basename()`?

Suppose the path is

```text
/home/sriganesh/Documents/report.pdf
```

We usually don't want the full path.

Instead,

```python
os.path.basename()
```

returns

```text
report.pdf
```

which is much cleaner.

---

# Why `len(extracted_text)`?

Remember,

```python
[
Page1,
Page2,
Page3
]
```

contains one entry per page.

Therefore

```python
len(...)
```

returns

```text
3
```

which becomes the page count.

---

# Why `"\n".join(extracted_text)`?

Without joining,

we would return

```python
[
Page1,
Page2,
Page3
]
```

Instead,

we combine everything into one continuous document.

Result:

```text
Page1 text...

Page2 text...

Page3 text...
```

This is much easier for downstream AI modules to process.

---

# Error Handling

## File Not Found

```python
except FileNotFoundError
```

Handles missing PDFs.

---

## Invalid File

```python
except ValueError
```

Handles incorrect file types.

---

## Unexpected Errors

```python
except Exception
```

Handles everything else, including corrupted PDFs and parsing failures.

Returning a descriptive RuntimeError makes debugging easier.

---

# Understanding `temp_parser.py`

```python
from parser import PDFParser
```

Imports the parser class.

---

```python
parser = PDFParser()
```

Creates a parser object.

---

```python
pdf_path = input("Enter PDF path: ")
```

Allows the developer to manually enter a PDF path.

Example:

```text
/home/user/report.pdf
```

---

```python
result = parser.parse(pdf_path)
```

Calls the parser.

The parser returns the dictionary.

---

```python
print(result["filename"])
```

Displays the extracted filename.

---

```python
print(result["page_count"])
```

Displays the number of pages.

---

```python
print(len(result["text"]))
```

Displays the total number of extracted characters.

This is useful for verifying that extraction worked correctly.

---

```python
print(result["text"][:1000])
```

Prints only the first 1000 characters.

Why?

Some PDFs contain thousands of pages.

Printing the entire document would flood the terminal.

A preview is sufficient for verification.

---

# Why Do We Need `temp_parser.py`?

`temp_parser.py` is **not part of the production pipeline**.

It is a **developer testing utility**.

Its purpose is to verify that the parser works correctly before integrating it into the API or the rest of the pipeline.

Benefits:

* Quick manual testing
* Easy debugging
* No need to start the backend server
* Helps verify extraction quality
* Confirms page count and extracted text

Once the parser is integrated into the application, this file may be kept for future testing or removed if automated tests replace it.

---

# Design Decisions

| Decision                   | Reason                                                    |
| -------------------------- | --------------------------------------------------------- |
| Separate `PDFParser` class | Encapsulates PDF parsing logic                            |
| No `__init__()`            | No initialization or persistent state is required         |
| Use `os`                   | Cross-platform file validation and filename handling      |
| Use PyMuPDF (`fitz`)       | Fast, accurate, production-ready PDF text extraction      |
| Validate file existence    | Prevents unnecessary parsing errors                       |
| Validate `.pdf` extension  | Ensures correct input type                                |
| Extract page by page       | Works for PDFs of any size                                |
| Store pages in a list      | Makes page counting simple before combining text          |
| Join pages into one string | Produces clean output for downstream AI processing        |
| Return a dictionary        | Structured, self-documenting data format                  |
| Separate error types       | Easier debugging and clearer error reporting              |
| Keep `temp_parser.py`      | Lightweight utility for manual testing during development |

---

# Summary

The PDF Parser converts local PDF documents into structured machine-readable text for the AI pipeline. It validates the input file, opens it using PyMuPDF, extracts text from every page, combines the extracted pages into a single document, and returns the filename, page count, and full text as a dictionary.

The implementation intentionally focuses on a single responsibility: **PDF text extraction**. It avoids performing cleaning, chunking, embeddings, or summarization, allowing those stages to remain independent. Supporting files such as `__init__.py` ensure the package is importable, while `temp_parser.py` provides a simple way to manually test and verify the parser without running the complete backend. This modular design keeps the codebase clean, maintainable, and easy for future contributors to understand and extend.

