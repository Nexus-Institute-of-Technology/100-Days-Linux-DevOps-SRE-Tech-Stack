# Python Web Scraping — First Overview and Live Demonstration

**NIT Academy | Python Web Scraping Course | Lesson 1**

## 1. Learning objectives

By the end of this introductory demonstration, students should be able to explain web scraping, inspect an HTML element, install Python libraries, run a simple scraper on Rocky Linux or RHEL, and understand the data extraction workflow. Detailed programming concepts will be covered in subsequent lessons.

## 2. What is web scraping?

When you visit a website, your browser receives HTML and renders it into a visual page. Some websites also use JavaScript to load additional content.

Web scraping means using software to retrieve and extract useful information from websites instead of copying it manually.

Imagine collecting book titles, prices and ratings from an online bookstore. Rather than copying each item into Excel, we can automate the process using Python.

## 3. The five-step workflow

| Step | What happens | Tool |
|---|---|---|
| Request | Python requests a webpage | Requests |
| Receive | The server returns HTML | HTTP response |
| Parse | HTML is converted into a searchable structure | Beautiful Soup |
| Extract | Python identifies the desired tags and attributes | Beautiful Soup |
| Save | Extracted data can be stored for analysis | List, CSV or DataFrame |

```text
Python → HTTP Request → Website
Python ← HTML Response ← Website
              ↓
        Beautiful Soup
              ↓
     Titles, Prices, Ratings
              ↓
       Terminal / CSV / Excel
```

## 4. Our first project: Online bookstore

Practice website: <https://books.toscrape.com/>

This fictional bookstore is designed for scraping practice. It provides book titles, prices and star ratings. Our first program will extract the books on the first page (normally 20 books). We will print the results rather than save them to a file in this introductory exercise.

## 5. Inspect the website before writing code

1. Open the practice website in Chrome or Firefox.
2. Right-click a book and select **Inspect**.
3. In Developer Tools, locate the surrounding `article` element.
4. Look for the class `product_pod`.
5. Expand the element and locate the title, price and rating.

A simplified example of the relevant HTML is:

```html
<article class="product_pod">
    <p class="star-rating Three"></p>
    <h3><a title="A Light in the Attic">A Light in the Attic</a></h3>
    <p class="price_color">£51.77</p>
</article>
```

| Data | HTML pattern |
|---|---|
| Book container | `article.product_pod` |
| Title | `h3` → `a` → `title` attribute |
| Price | `p.price_color` |
| Rating | Second class on `p.star-rating` |

**Teaching moment:** Scraping is detective work. Inspect the page, identify the repeating pattern, and tell Python to extract it.

## 6. Prepare your Linux environment

Run these commands on your Rocky Linux or RHEL virtual machine.

```bash
python3 --version
python3 -m pip --version
```

If Python or pip is missing, install the required packages as root or with sudo:

```bash
sudo dnf install -y python3 python3-pip
```

If you are already logged in as root, sudo is unnecessary. Prefer an ordinary user account for the project itself.

Create a project directory and an isolated Python virtual environment:

```bash
mkdir -p ~/web-scraping-lab
cd ~/web-scraping-lab
python3 -m venv scrape-env
source scrape-env/bin/activate
python -m pip install requests beautifulsoup4
```

Your prompt should now show `(scrape-env)`.

| Library | Purpose |
|---|---|
| requests | Downloads webpage content |
| beautifulsoup4 | Parses HTML and extracts information |

The installation name is `beautifulsoup4`, but the Python import name is `bs4`.

## 7. Create your first Python scraper

```bash
vi scrape.py
```

Press `i` to enter insert mode. Paste only the Python code below, not the Markdown backticks. Press Esc, type `:wq` and press Enter to save.

```python
import requests
from bs4 import BeautifulSoup

url = "https://books.toscrape.com/"
response = requests.get(url, timeout=30)
response.raise_for_status()
response.encoding = "utf-8"

soup = BeautifulSoup(response.text, "html.parser")

for book in soup.find_all("article", class_="product_pod"):
    title = book.h3.a["title"]
    price = book.find("p", class_="price_color").text
    rating = book.find("p", class_="star-rating")["class"][1]
    print(title, "|", price, "|", rating)
```

Alternatively, use `nano scrape.py` if nano is installed. Save with Ctrl+O, Enter, then Ctrl+X.

## 8. Run the application

```bash
python scrape.py
```

Expected example output (not a live test):

```text
A Light in the Attic | £51.77 | Three
Tipping the Velvet | £53.74 | One
...
```

The program should print one line for each book on the first page, normally 20 lines.

## 9. Understand the code at a high level

| Code | Purpose |
|---|---|
| `import requests` | Loads the HTTP library |
| `from bs4 import BeautifulSoup` | Loads the HTML parser |
| `requests.get(url, timeout=30)` | Requests the webpage with a timeout |
| `response.raise_for_status()` | Reports unsuccessful HTTP responses |
| `response.encoding = "utf-8"` | Decodes this page correctly, including pound signs |
| `BeautifulSoup(response.text, "html.parser")` | Creates a searchable HTML structure |
| `find_all(...)` | Finds all matching book elements |
| `for book in ...` | Processes each book individually |
| `print(...)` | Displays extracted information |

Do not worry about memorizing the syntax yet. The goal is to understand the complete workflow before studying each component.

## 10. Troubleshooting

| Problem | Possible cause and solution |
|---|---|
| ModuleNotFoundError | Activate the virtual environment and install the missing library with `python -m pip` |
| ConnectionError or timeout | Check internet access, DNS and website availability with `curl -I https://books.toscrape.com/` |
| HTTPError | Check the returned HTTP status and website availability |
| Nothing printed | Check `response.status_code` and inspect whether the HTML pattern still matches |
| IndentationError | Ensure the four statements inside the loop are indented consistently |
| Garbled pound signs | Check response encoding |

To return to the project later:

```bash
cd ~/web-scraping-lab
source scrape-env/bin/activate
python scrape.py
```

To leave the virtual environment:

```bash
deactivate
```

## 11. Where we go next

| Course topic | What students will learn |
|---|---|
| HTML and DevTools | Identify tags, attributes, classes and nested elements |
| Requests | Download static webpages and understand HTTP responses |
| Beautiful Soup | Parse HTML and extract structured information |
| Pagination | Follow next-page links to collect the full bookstore catalog (designed with 50 pages and 1,000 books) |
| Recursion | Explore recursive traversal of linked content where appropriate; pagination can also use a simple loop |
| CSV and DataFrames | Save and analyze extracted data |
| JavaScript and Selenium | Automate a real browser to access dynamically rendered content |

Dynamic practice website: <https://quotes.toscrape.com/js/>

Unlike the bookstore example, this page uses JavaScript to render quotes. Requests does not execute JavaScript, and Beautiful Soup only parses the content supplied to it. Selenium can run a browser and access rendered content. Some dynamic sites also offer an appropriate API that can be used instead.

## 12. Responsible web scraping

- Review website terms and robots.txt before scraping real websites. Robots.txt is not itself legal permission.
- Use reasonable request rates and delays when making repeated requests.
- Prefer official APIs where available.
- Respect privacy and access restrictions.
- Do not overload websites or bypass access controls.

## 13. Classroom knowledge check

1. What is web scraping?
2. What is the purpose of Requests?
3. What is the purpose of Beautiful Soup?
4. Why do we inspect a webpage before writing a scraper?
5. What does the `product_pod` class identify?
6. Why do we use a virtual environment?
7. What three pieces of information does our scraper extract?
8. Does this program collect all 1,000 books or only the first page?
9. Why might JavaScript-driven pages require a different approach?
10. How could the extracted information be useful in a real project?

## 14. Golden rule

**Inspect → Identify the pattern → Request → Parse → Extract → Save.**

Requests retrieves the webpage. Beautiful Soup helps us understand and extract its content. Python automates the process.

---

**NIT Academy — Python Web Scraping Course**
