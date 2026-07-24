# URL Scraper Documentation

## Overview

The URL Scraper is the first stage of the AI pipeline. Its responsibility is to retrieve a webpage from the internet, extract its primary readable content, and return it in a structured format for downstream AI processing.

The scraper **does not** clean text, generate embeddings, summarize content, or perform chunking. Its sole responsibility is content retrieval and extraction.

---

# Position in the AI Pipeline

```text
User URL
    │
    ▼
URL Scraper
    │
    ▼
Extracted Text + Metadata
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

Each module has a single responsibility, making the pipeline modular, maintainable, and easy to test.

---

# Project Structure

```text
backend/
│
├── app/
│   ├── ai/
│   │   ├── scraper.py
│   │   ├── parser.py
│   │   ├── ...
│   │   └── __init__.py
│   │
│   └── __init__.py
│
└── ...
```

---

# Why is `__init__.py` Present?

Python organizes code into **packages**.

An `__init__.py` file tells Python:

> "Treat this directory as a Python package."

Without it, importing modules can become inconsistent, especially in larger projects.

Example:

```python
from app.ai.scraper import WebScraper
```

works because Python recognizes `app` and `ai` as packages.

---

## Why is it Empty?

Most packages don't need initialization logic.

An empty file is perfectly valid.

Sometimes developers place exports inside it:

```python
from .scraper import WebScraper
```

which allows

```python
from app.ai import WebScraper
```

instead of

```python
from app.ai.scraper import WebScraper
```

Our project currently doesn't require that, so the file remains empty.

---

# Source Code Walkthrough

## Imports

```python
import requests
import trafilatura
```

---

## Why `requests`?

Python includes a built-in HTTP library called `urllib`.

Example:

```python
urllib.request.urlopen(url)
```

However, the **requests** library was chosen because it offers:

* Cleaner syntax
* Better readability
* Excellent error handling
* Industry-wide adoption
* Simpler API

Instead of writing several lines of boilerplate, we simply use

```python
requests.get(url)
```

which is more readable and maintainable.

---

## Why `trafilatura`?

Several libraries exist for webpage processing.

| Library         | Purpose                         |
| --------------- | ------------------------------- |
| BeautifulSoup   | Parse HTML                      |
| Selenium        | Browser automation              |
| Playwright      | Browser automation              |
| Newspaper3k     | News extraction                 |
| **Trafilatura** | High-quality article extraction |

BeautifulSoup gives access to the HTML structure but requires manually removing unwanted elements such as navigation bars, advertisements, comments, and footers.

Trafilatura is designed specifically to identify the main readable content of webpages.

Instead of returning

```text
Menu
Advertisement
Sidebar
Footer
Comments
Article
```

it returns

```text
Article
```

Since our AI pipeline only requires meaningful text, Trafilatura is the most suitable choice.

---

# Class Definition

```python
class WebScraper:
```

The scraper is implemented as a class.

Advantages:

* Keeps scraping logic organized
* Easy to instantiate multiple scrapers
* Allows future extensions
* Follows object-oriented design

Example:

```python
scraper = WebScraper()
```

---

# Constructor

```python
def __init__(self):
```

The constructor executes automatically whenever a new object is created.

Example:

```python
scraper = WebScraper()
```

Immediately calls

```python
__init__()
```

---

# HTTP Headers

```python
self.headers = {
    "User-Agent": (
        "Mozilla/5.0 ..."
    )
}
```

---

## Why store headers here?

Every HTTP request requires the same headers.

If they were placed inside `scrape()`, they would have to be recreated every time.

By storing them in the constructor:

* Code duplication is avoided
* Future modifications become easier
* The scraper remains configurable

This follows the **DRY (Don't Repeat Yourself)** principle.

---

## Why specify a User-Agent?

Whenever a browser visits a website, it identifies itself.

Examples:

* Chrome
* Firefox
* Safari

Without specifying one, Python sends

```text
python-requests/x.x.x
```

Many websites detect this as an automated script and may:

* Block the request
* Rate limit the connection
* Return different content

Using a browser User-Agent makes the request appear similar to a request from a normal browser.

---

# Main Function

```python
def scrape(self, url: str):
```

This is the primary function of the scraper.

Input:

```text
Website URL
```

Output:

```python
{
    "url": "...",
    "title": "...",
    "author": "...",
    "date": "...",
    "text": "..."
}
```

---

# Downloading the Webpage

```python
response = requests.get(
    url,
    headers=self.headers,
    timeout=15
)
```

This sends an HTTP GET request to the server.

Flow:

```text
Our Program
      │
      ▼
HTTP GET Request
      │
      ▼
Website
      │
      ▼
HTML Response
```

---

## Why `timeout=15`?

Without a timeout:

```text
Website never responds
```

↓

Program waits forever.

With a timeout:

```text
Wait 15 seconds

↓

Stop waiting

↓

Raise Timeout Exception
```

This prevents the application from hanging indefinitely.

---

# Response Validation

```python
response.raise_for_status()
```

The server responds with an HTTP status code.

Examples:

| Code | Meaning               |
| ---- | --------------------- |
| 200  | Success               |
| 404  | Page Not Found        |
| 403  | Forbidden             |
| 500  | Internal Server Error |

Instead of manually checking these values, `raise_for_status()` automatically raises an exception whenever the response indicates an error.

---

# Retrieving HTML

```python
downloaded = response.text
```

At this point, the entire HTML source code has been downloaded.

Example:

```html
<html>

<nav>Navigation</nav>

<h1>Artificial Intelligence</h1>

<p>Article Content...</p>

<footer>Footer</footer>

</html>
```

The variable `downloaded` contains this HTML as a string.

---

# Extracting Readable Content

```python
text = trafilatura.extract(downloaded)
```

This is the core of the scraper.

Trafilatura analyzes the HTML and removes:

* Navigation bars
* Advertisements
* Sidebars
* Footers
* Comment sections
* Other boilerplate HTML

Only the primary readable content is retained.

---

# Extracting Metadata

```python
metadata = trafilatura.extract_metadata(downloaded)
```

Metadata extraction attempts to retrieve information embedded within the webpage.

Examples include:

* Article title
* Author name
* Publication date

If metadata is unavailable, these values become `None`.

---

# Validating Extracted Content

```python
if text is None:
    raise Exception("No readable content found.")
```

Certain webpages contain no meaningful article.

Examples:

* Login pages
* Image galleries
* JavaScript-only applications
* Empty pages

Instead of returning invalid data, the scraper raises an exception.

---

# Returning the Result

```python
return {
    "url": url,
    "title": metadata.title if metadata else None,
    "author": metadata.author if metadata else None,
    "date": metadata.date if metadata else None,
    "text": text
}
```

A dictionary is returned containing all extracted information.

Example:

```python
{
    "url": "https://example.com",
    "title": "Artificial Intelligence",
    "author": "John Doe",
    "date": "2026-07-22",
    "text": "Artificial Intelligence is..."
}
```

---

# Why Return a Dictionary?

Instead of

```python
data[0]
```

we can access values using descriptive names:

```python
data["title"]
data["text"]
```

Advantages:

* More readable
* Easier to maintain
* Self-documenting
* Convenient for downstream modules

---

# Error Handling

## Network Errors

```python
except requests.exceptions.RequestException as e:
```

Handles failures occurring before webpage extraction.

Examples:

* Invalid URL
* Connection timeout
* DNS failure
* SSL errors
* Internet unavailable

Returns:

```text
Network Error: <details>
```

---

## Scraping Errors

```python
except Exception as e:
```

Handles problems occurring after the webpage has been downloaded.

Examples:

* No readable content
* Extraction failure
* Metadata parsing issues

Returns:

```text
Scraping Error: <details>
```

Separating these exceptions helps identify whether the issue lies with the network or the webpage itself.

---

# Design Decisions

| Decision                      | Reason                                                                         |
| ----------------------------- | ------------------------------------------------------------------------------ |
| Implemented as a class        | Encapsulates scraping logic and improves reusability                           |
| Empty `__init__.py`           | Marks directories as Python packages and enables clean imports                 |
| Headers stored in constructor | Avoids repeating the same configuration in every request                       |
| Browser User-Agent            | Prevents websites from treating requests as suspicious bots                    |
| `requests` library            | Clean, readable, and industry-standard HTTP client                             |
| `trafilatura`                 | Optimized for extracting readable article content from webpages                |
| Return dictionary             | Provides structured, self-descriptive output                                   |
| Exceptions                    | Makes error handling consistent across the pipeline                            |
| Single Responsibility         | Keeps scraping separate from cleaning, chunking, embeddings, and summarization |

---

# Summary

The URL Scraper serves as the entry point of the AI pipeline. It accepts a webpage URL, downloads the HTML using the `requests` library, and extracts the main readable content and available metadata using `trafilatura`. The extracted information is returned as a structured dictionary that can be consumed by later stages of the pipeline.

Key design choices—such as using a browser User-Agent, configuring headers in the constructor, organizing the code into a class, keeping `__init__.py` for package structure, and separating network errors from scraping errors—make the module reliable, maintainable, and easy to extend.

By limiting the scraper to a single responsibility (content retrieval and extraction), the overall pipeline remains modular, allowing later components such as the cleaner, chunker, embedding generator, and summarizer to operate independently without being coupled to the scraping logic.

