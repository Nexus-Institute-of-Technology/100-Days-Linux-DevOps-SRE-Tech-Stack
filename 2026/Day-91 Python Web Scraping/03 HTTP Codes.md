# HTTP Status Codes
## NIT Academy | Python Web Scraping Course

## 1. Learning objectives

- Understand HTTP requests and responses.
- Recognize the five categories of HTTP status codes.
- Distinguish successful requests, redirects, client errors and server errors.
- Check response status codes using Python Requests before scraping.

## 2. What is an HTTP status code?

When Python sends an HTTP request to a website, the server normally returns an HTTP response. This response includes a status code that describes the outcome of the request. It may also contain headers and a response body, such as HTML.

Not every request succeeds. A page may have moved, a URL may be incorrect, or a server may be experiencing problems.

```text
Python application → HTTP request → Web server
Python application ← HTTP response ← Web server
                      Status code + headers + body
```

## 3. Five categories of HTTP status codes

| Range | Category | Meaning | Example |
|---|---|---|---|
| 1xx | Informational | Request processing is continuing | 100 Continue |
| 2xx | Successful | Request was successfully handled | 200 OK |
| 3xx | Redirection | Further action or another location may be needed | 301 Moved Permanently |
| 4xx | Client error | The request cannot be fulfilled as submitted | 404 Not Found |
| 5xx | Server error | The server could not fulfill the request | 500 Internal Server Error |

A 4xx response does not necessarily mean your Python code is defective. A resource may have been removed, or access may be restricted. Similarly, a 5xx response may indicate a temporary server-side problem.

## 4. Common status codes for web scraping

| Code | Meaning | What students should check |
|---|---|---|
| 200 | OK | Check that the expected content is present. |
| 201 | Created | A resource was created successfully. |
| 204 | No Content | Success, but no response body to parse. |
| 301 | Moved Permanently | Check the new URL. |
| 302 | Found | A temporary redirect may have occurred. |
| 400 | Bad Request | Check request syntax and parameters. |
| 401 | Unauthorized | Valid authentication may be required. |
| 403 | Forbidden | Respect access restrictions. |
| 404 | Not Found | Check whether the requested resource exists. |
| 429 | Too Many Requests | Slow down and respect Retry-After when provided. |
| 500 | Internal Server Error | The server encountered an error. |
| 502 | Bad Gateway | An upstream server returned an invalid response. |
| 503 | Service Unavailable | The service may be temporarily unavailable. |
| 504 | Gateway Timeout | An upstream server did not respond in time. |

## 5. Practical lab — Checking status codes

### Step 1 — Prepare the Python environment on Rocky Linux / RHEL

If Python or pip is missing, install the required packages:

```bash
sudo dnf install -y python3 python3-pip
```

Create an isolated project environment:

```bash
mkdir -p ~/web-scraping/status-codes
cd ~/web-scraping/status-codes
python3 -m venv venv
source venv/bin/activate
python -m pip install requests
```

### Step 2 — Create a Python file

```bash
vi status_codes.py
```

Press `i`, paste the following code, press `Esc`, and enter `:wq`.

```python
import requests

urls = [
    "https://books.toscrape.com/",
    "https://books.toscrape.com/nonexistent-page-12345/",
]

for url in urls:
    response = requests.get(url, timeout=15)
    print(url)
    print("Status code:", response.status_code)
    print("Reason:", response.reason)
    print()
```

### Step 3 — Run the program

```bash
python status_codes.py
```

Illustrative expected output:

```text
https://books.toscrape.com/
Status code: 200
Reason: OK

https://books.toscrape.com/nonexistent-page-12345/
Status code: 404
Reason: Not Found
```

The exact response depends on the website and network conditions. These examples have not been live-tested.

## 6. Understanding the Python code

| Code | Purpose |
|---|---|
| `import requests` | Imports the HTTP library. |
| `requests.get(url, timeout=15)` | Sends an HTTP GET request with a timeout. |
| `response.status_code` | Returns the numeric HTTP status code. |
| `response.reason` | Returns the response reason phrase, when available. |
| `response.text` | Returns the decoded response body. |

## 7. Handling errors before scraping

A scraper should check whether a request succeeded before extracting data.

```python
import requests

url = "https://books.toscrape.com/"

try:
    response = requests.get(url, timeout=15)
    response.raise_for_status()

    if response.status_code == 200:
        print("Page received. Ready to inspect HTML.")
    else:
        print("Unexpected status:", response.status_code)

except requests.exceptions.HTTPError as error:
    print("HTTP error:", error)
except requests.exceptions.RequestException as error:
    print("Request failed:", error)
```

`raise_for_status()` raises an exception for 4xx and 5xx responses. DNS failures, connection errors and timeouts may occur without any HTTP response at all.

## 8. Additional classroom demonstration — Redirects

Requests follows redirects by default for GET requests. Therefore, a final 200 response may have followed an earlier 301 or 302 response.

```python
import requests

response = requests.get("https://books.toscrape.com/", timeout=15)
print("Final URL:", response.url)
print("Final status:", response.status_code)
print("Redirect history:", [r.status_code for r in response.history])
```

## 9. Troubleshooting

| Problem | Recommended action |
|---|---|
| ModuleNotFoundError | Activate the virtual environment and install Requests. |
| 404 | Verify the URL. |
| 403 | Check whether access is permitted; do not bypass restrictions. |
| 429 | Reduce request frequency and respect server limits. |
| 5xx | Wait and retry cautiously if appropriate. |
| Connection error or timeout | Check connectivity, DNS and server availability. |
| 200 but no expected data | Inspect HTML; the page may use JavaScript or have a different structure. |

## 10. Student knowledge check

1. What is an HTTP status code?
2. What are the five categories of HTTP status codes?
3. What does 200 OK mean?
4. What does 404 Not Found mean?
5. What is the difference between 4xx and 5xx responses?
6. Which Python attribute returns the status code?
7. What should a scraper do when it receives 429?
8. Does a 200 response guarantee that the desired data is present?
9. What is the purpose of `raise_for_status()`?
10. Can a connection timeout occur without an HTTP status code?

## 11. Golden rules

- Check the HTTP response before parsing HTML.
- A successful HTTP request does not guarantee successful data extraction.
- Respect access restrictions and rate limits.
- Use timeouts and handle exceptions.
- Do not assume every error is caused by your Python code.

**Requests retrieves the webpage. HTTP status codes tell us the outcome. Beautiful Soup helps us extract the data.**

---

*Lesson based on the supplied lecture transcript. Additional status-code examples, the Rocky Linux lab, error handling and redirect demonstrations have been added for classroom practice. The practice bookstore replaces the original lecture's example website for consistency with the introductory lab.*
