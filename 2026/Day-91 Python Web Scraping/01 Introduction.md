# Python Web Scraping — Installing Required Libraries

**NIT Academy | Python Web Scraping Course**

## 1. Learning objectives

- Install Requests, Beautiful Soup and Selenium.
- Understand static and dynamic web scraping.
- Understand the purpose of ChromeDriver.
- Verify Python packages and troubleshoot installation issues.

## 2. Required libraries

| Library | Installation command | Purpose |
|---|---|---|
| Requests | `pip install requests` | Send HTTP requests and retrieve website content. |
| Beautiful Soup | `pip install beautifulsoup4` | Parse HTML and extract information. |
| Selenium | `pip install selenium` | Automate a browser and interact with dynamic websites. |

These packages are available from the Python Package Index (PyPI):

- https://pypi.org/project/requests/
- https://pypi.org/project/beautifulsoup4/
- https://pypi.org/project/selenium/

## 3. Prepare the Python environment
![alt text](image.png)
**Additional lab recommendation:** On Linux, use a virtual environment to isolate project dependencies.

```bash
mkdir -p ~/web-scraping
cd ~/web-scraping
python3 -m venv venv
source venv/bin/activate
python -m pip --version
```
Breaking down the syntax
The two venv words are different things:

- The first venv is the name of a module inside Python's standard library.
- The second venv is just the folder name. You could write python3 -m venv myenv or python3 -m venv .venv, and it works the same way.

>What -m means
`-m tells Python`: "find this module in your libraries and run it as a program." Python searches its own installed modules, so you don't need a command on your PATH.
>What is source venv/bin/activate 
means "run the commands in this file as if I had typed them here." The short form is a dot: . venv/bin/activate does the same thing.

## 4. Install Requests

Requests allows Python to send HTTP requests to websites and retrieve their responses.

```bash
python -m pip install requests
```

Example:

```python
import requests

response = requests.get('https://example.com', timeout=30)
response.raise_for_status()
print(response.status_code)
print(response.text)
```

The response contains the HTML returned by the server. Requests does not execute JavaScript.

## 5. Install Beautiful Soup

Beautiful Soup makes it easier to navigate HTML tags and extract information such as headings, links and text. It also supports XML with an appropriate parser.

```bash
python -m pip install beautifulsoup4
```

Example:

```python
import requests
from bs4 import BeautifulSoup

response = requests.get('https://example.com', timeout=30)
response.raise_for_status()
soup = BeautifulSoup(response.text, 'html.parser')
print(soup.title.get_text())
```

Requests retrieves the content; Beautiful Soup parses it.

## 6. Install Selenium

Some websites use JavaScript to render content after the initial page loads. Selenium controls a real browser, allowing Python to interact with such pages.

```bash
python -m pip install selenium
```

Selenium can open webpages, click buttons, enter text into forms and inspect rendered content.

## 7. Chrome and ChromeDriver

ChromeDriver enables Selenium to communicate with Google Chrome.

**Modern setup note:** The original lecture recommends downloading ChromeDriver manually. Modern Selenium includes Selenium Manager, which normally handles compatible driver discovery and downloads automatically when needed. A supported browser and any necessary network access must be available. If manual installation is necessary, select a driver compatible with the installed browser, not simply the newest driver.

Official resources:

- https://www.selenium.dev/documentation/selenium_manager/
- https://googlechromelabs.github.io/chrome-for-testing/

Example for a Linux VM using headless Chrome (requires a working Chrome installation or supported browser setup):

```python
from selenium import webdriver
from selenium.webdriver.chrome.options import Options

options = Options()
options.add_argument('--headless')

with webdriver.Chrome(options=options) as driver:
    driver.get('https://example.com')
    print(driver.title)
```

Run browser automation as a regular user rather than root.

## 8. Static vs. dynamic web scraping

| Feature | Static scraping | Dynamic scraping |
|---|---|---|
| Tools | Requests + Beautiful Soup | Selenium |
| Content | HTML returned by the server | Browser-rendered content |
| Executes JavaScript | No | Yes, through the browser |
| Browser required | No | Yes |
| Typical use | Extract headings, links and text | Interact with buttons, forms and JavaScript-driven pages |

```text
Static website:
Python -> Requests -> HTTP response -> Beautiful Soup -> Extracted data

Dynamic website:
Python -> Selenium -> Browser / WebDriver -> Rendered page -> Extracted data
```

Some dynamic websites also provide data through HTTP APIs, which may be accessible without browser automation.

## 9. Install all three libraries together

```bash
python -m pip install requests beautifulsoup4 selenium
```

Verify the installation:

```bash
python -m pip list
python -c "import requests; from bs4 import BeautifulSoup; import selenium; print('All libraries imported successfully')"
```

## 10. Troubleshooting PIP

If a package installs successfully but Python cannot import it, the package may have been installed into a different Python environment.

```bash
which python3
which pip
python3 --version
python3 -m pip --version
```

The lecture suggests trying `pip3` if `pip` points to a different Python installation. A more reliable approach is to invoke pip using the exact Python interpreter you intend to run:

```bash
python3 -m pip install requests beautifulsoup4 selenium
```

If using a virtual environment, activate it first and use `python -m pip`.

### Anaconda users

Activate your intended Conda environment, then install packages if needed:

```bash
conda install -c conda-forge requests beautifulsoup4 selenium
```

If using Spyder, ensure its Python interpreter matches the environment where the packages were installed. Restart its kernel after installation if necessary.

## 11. Save project dependencies

Additional practical step for reproducible student projects:

```bash
python -m pip freeze > requirements.txt
```

Another student can install the recorded dependencies using:

```bash
python -m pip install -r requirements.txt
```

## 12. Knowledge check

1. What is PyPI?
2. What is the purpose of Requests?
3. Why do we use Beautiful Soup?
4. Can Requests execute JavaScript?
5. What is the purpose of Selenium?
6. What is ChromeDriver?
7. Why might an installed package fail to import?
8. Why should we use a Python virtual environment?

## 13. Golden rules

- PIP installs Python packages.
- Requests retrieves website content.
- Beautiful Soup parses HTML and extracts data.
- Selenium automates a browser to access rendered content.
- Use the correct Python environment when installing packages.
- Respect website access rules, privacy and rate limits when scraping.

---

**NIT Academy — Python Web Scraping Course**
