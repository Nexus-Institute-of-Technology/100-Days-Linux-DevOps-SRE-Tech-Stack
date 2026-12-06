# HTML Structure
## NIT Academy | Python Web Scraping Course
### Using Developer Tools to Inspect Webpages

---

## 1. Learning Objectives

By the end of this lesson, students should be able to:

- Understand the basic structure of an HTML webpage.
- Identify HTML tags, elements, attributes and content.
- Open browser Developer Tools (DevTools).
- Inspect visible webpage elements and locate their HTML.
- Navigate the hierarchical structure of a webpage.
- Identify useful elements for Python web scraping.

## 2. Why Learn HTML for Web Scraping?

Web scraping involves extracting information from websites. Before writing a Python scraper, we need to understand how the information is organized inside a webpage.

HTML (HyperText Markup Language) describes the structure of a webpage. XML is another markup language that uses tags, primarily to represent structured data.

For example, a webpage may contain headings, paragraphs, links, tables and images. By identifying their HTML elements, we can tell Python which information to extract.

## 3. Understanding Basic HTML Structure

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <title>NIT Academy</title>
  </head>
  <body>
    <div class="course">
      <h1>Python Web Scraping</h1>
      <p>Welcome to NIT Academy!</p>
    </div>
  </body>
</html>
```

| Element | Purpose |
|---|---|
| `<!DOCTYPE html>` | Declares the HTML document type |
| `<html>` | Root element of the HTML document |
| `<head>` | Contains document metadata and resources |
| `<title>` | Defines the browser tab title |
| `<body>` | Contains the main webpage content |
| `<div>` | Groups related elements |
| `<h1>` | Main heading |
| `<p>` | Paragraph |

## 4. Opening Tags, Closing Tags and Content

Consider the following example:

```html
<p>Welcome to NIT Academy!</p>
```

| Component | Example | Meaning |
|---|---|---|
| Opening tag | `<p>` | Beginning of the paragraph |
| Content | `Welcome to NIT Academy!` | Text inside the paragraph |
| Closing tag | `</p>` | End of the paragraph |

The forward slash in the closing tag indicates the end of the element.

**Technical note:** Not every HTML element has a closing tag. Void elements such as `<img>`, `<br>` and `<input>` are exceptions.

## 5. HTML Attributes

Attributes provide additional information about an element. They appear inside the opening tag.

```html
<p class="description" id="intro">Learn Python today.</p>
```

| Attribute | Value | Purpose |
|---|---|---|
| `class` | `description` | Groups elements, often for styling or selection |
| `id` | `intro` | Identifies a particular element; intended to be unique |

Another example:

```html
<html lang="en">
```

The `lang` attribute identifies the document language.

Attributes are useful in web scraping because they help us locate specific elements rather than extracting every element of the same type.

## 6. Understanding the HTML Hierarchy (DOM Tree)

HTML elements can be nested inside other elements. The browser represents the document as a tree called the Document Object Model (DOM).

```text
html
├── head
│   └── title
└── body
    └── div (class="course")
        ├── h1
        └── p
```

- `html` is the root element.
- `head` and `body` are children of `html`.
- `div` is a child of `body`.
- `h1` and `p` are children of `div` and siblings of each other.

The path to the paragraph can be understood as:

```text
html → body → div → p
```

The hierarchy resembles nested Python dictionaries or JSON objects as a learning analogy. However, HTML and the DOM are not dictionaries: multiple sibling elements can have the same tag name.

## 7. Using Browser Developer Tools (DevTools)

Developer Tools allow us to inspect the structure of a webpage without needing to download its source code manually.

### Method 1 — Right-click and Inspect

1. Open a webpage in Google Chrome.
2. Right-click a heading, paragraph or table cell.
3. Select **Inspect**.
4. Chrome opens DevTools and highlights the corresponding HTML element in the **Elements** panel.

### Method 2 — Keyboard Shortcuts

| Action | Windows / Linux (Chrome) | macOS (Chrome) |
|---|---|---|
| Open DevTools | `F12` or `Ctrl+Shift+I` | `Command+Option+I` |
| Open Console | `Ctrl+Shift+J` | `Command+Option+J` |
| Select an element | `Ctrl+Shift+C` | `Command+Shift+C` |

If the Console opens, select the **Elements** tab to inspect HTML.

Firefox provides similar tools under its **Inspector** tab. Right-clicking an element and selecting **Inspect** is a convenient method in either browser.

## 8. Practical Lab — Inspecting the S&P 500 Companies Webpage

Open the following practice webpage:

https://en.wikipedia.org/wiki/List_of_S%26P_500_companies

### Step 1 — Inspect the introductory paragraph

Right-click the introductory text and select **Inspect**. Identify the paragraph tag (`<p>`) and its content.

### Step 2 — Explore the hierarchy

Expand and collapse elements using the small arrows in the Elements panel. Start with `html`, expand `body`, and follow the nested elements until you locate the paragraph.

### Step 3 — Hover over elements

Move your mouse over different HTML elements in DevTools. Observe how the browser highlights the corresponding areas of the visible webpage.

### Step 4 — Inspect the companies table

Locate the table containing the companies and inspect a company name or ticker symbol.

Look for these common table elements:

| Tag | Meaning |
|---|---|
| `<table>` | Table |
| `<thead>` | Table header section |
| `<tbody>` | Table body section |
| `<tr>` | Table row |
| `<th>` | Header cell |
| `<td>` | Data cell |
| `<a>` | Hyperlink |

The exact webpage structure and attributes may change over time. Use DevTools to verify them rather than assuming a particular path or class name.

## 9. Additional Practice — Connecting HTML to Python

The following example extends the lecture using Beautiful Soup, installed in the previous lesson.

```python
from bs4 import BeautifulSoup

html = '''
<div class="course">
    <h1>Python Web Scraping</h1>
    <p id="intro">Welcome to NIT Academy!</p>
</div>
'''

soup = BeautifulSoup(html, 'html.parser')

print(soup.find('h1').get_text())
print(soup.find('p', id='intro').get_text())
```

Expected output:

```text
Python Web Scraping
Welcome to NIT Academy!
```

This demonstrates why identifying tags and attributes in DevTools is useful before writing scraping code.

### Useful CSS Selectors

| Selector | Selects |
|---|---|
| `p` | Paragraph elements |
| `.course` | Elements with class `course` |
| `#intro` | Element with ID `intro` |
| `div p` | Paragraphs nested inside a div |
| `table tr` | Rows inside tables |

## 10. View Page Source vs. Inspect

| View Page Source | Inspect / DevTools |
|---|---|
| Shows the original HTML source received by the browser | Shows the current DOM |
| Useful for examining initial HTML | Useful for examining rendered and dynamically updated content |
| Does not reflect subsequent JavaScript changes | Can reflect changes made by JavaScript |

This distinction will become important when we study static and dynamic web scraping. Requests retrieves HTTP responses, Beautiful Soup parses HTML, and Selenium can automate a browser that executes JavaScript.

## 11. Knowledge Check

1. What does HTML stand for?
2. What is the difference between an opening tag and a closing tag?
3. What is an HTML attribute?
4. What is the difference between a class and an ID?
5. What is the DOM tree?
6. How do you inspect an element in Chrome?
7. What is the difference between the Elements and Console panels?
8. Which HTML tags represent table rows and data cells?
9. Why might the current DOM differ from the original HTML source?
10. How does understanding HTML help us write a Python scraper?

## 12. Golden Rules

- Inspect the webpage before writing a scraper.
- Identify the tag containing the required data.
- Check its attributes and parent elements.
- Understand the hierarchy before selecting elements.
- Verify whether the required content is present in the original HTML or loaded dynamically.
- Respect website access restrictions and applicable terms when collecting data.

## 13. Key Takeaway

**HTML organizes webpage content. DevTools helps us locate that content. Beautiful Soup helps Python extract it.**

---

**NIT Academy — Python Web Scraping Course**
