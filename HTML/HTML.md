# HTML: Complete Step-by-Step Guide for Beginners

Learn HTML from zero to building complete, accessible, search-friendly web pages. Every step has an explanation, a code example, and a challenge.

## How to use this guide

1. Work through the parts in order. Each one builds on the previous.
2. **Type the examples yourself** instead of copy-pasting. You learn faster.
3. Open each example in your browser and change things to see what happens.
4. Do the **Try it** challenges and the exercises at the end.

## Table of contents

1. [What is HTML?](#part-1-what-is-html)
2. [Set up your workspace](#part-2-set-up-your-workspace)
3. [Anatomy of an HTML document](#part-3-anatomy-of-an-html-document)
4. [Elements, tags, and attributes](#part-4-elements-tags-and-attributes)
5. [Text content](#part-5-text-content)
6. [Links and paths](#part-6-links-and-paths)
7. [Images](#part-7-images)
8. [Lists](#part-8-lists)
9. [Tables](#part-9-tables)
10. [Forms](#part-10-forms)
11. [Semantic HTML and page structure](#part-11-semantic-html-and-page-structure)
12. [Audio, video, and embeds](#part-12-audio-video-and-embeds)
13. [Interactive elements](#part-13-interactive-elements)
14. [The head: metadata, SEO, and social sharing](#part-14-the-head-metadata-seo-and-social-sharing)
15. [Connecting CSS and JavaScript](#part-15-connecting-css-and-javascript)
16. [Global attributes and data attributes](#part-16-global-attributes-and-data-attributes)
17. [Special characters and comments](#part-17-special-characters-and-comments)
18. [Accessibility](#part-18-accessibility)
19. [Best practices](#part-19-best-practices)
20. [Validating and debugging HTML](#part-20-validating-and-debugging-html)
21. [Final project: a complete website](#part-21-final-project-a-complete-website)
22. [Cheat sheet](#part-22-cheat-sheet)
23. [Common mistakes](#part-23-common-mistakes)
24. [Practice exercises](#part-24-practice-exercises)
25. [Resources and next steps](#part-25-resources-and-next-steps)

## Part 1: What is HTML?

**HTML** (HyperText Markup Language) is the language that gives web pages their **structure and meaning**. It tells the browser what each piece of content is: a heading, a paragraph, a link, an image, a form.

| Technology | Role | Analogy for a house |
| --- | --- | --- |
| HTML | Structure and content | Walls, rooms, doors |
| CSS | Presentation and layout | Paint, furniture |
| JavaScript | Behavior and interactivity | Electricity, plumbing |

### Key facts

- HTML is a **markup language**, not a programming language. It describes content and has no logic.
- Browsers read your HTML and turn it into the page you see.
- The current standard is **HTML5** (maintained as the "HTML Living Standard"), so you simply write "HTML".
- Every website on the internet is built on HTML.

### How a web page loads

```mermaid
sequenceDiagram
  participant You as Browser
  participant Server
  You->>Server: Request page (https://example.com)
  Server-->>You: Send HTML file
  You->>You: Read HTML, build the page
  You->>Server: Request CSS, JavaScript, images found in the HTML
  Server-->>You: Send those files
  You->>You: Display the finished page
```

## Part 2: Set up your workspace

### Tools you need

| Tool | Purpose |
| --- | --- |
| [VS Code](https://code.visualstudio.com/) | Free code editor |
| **Live Server** extension | Reloads the browser each time you save |
| **Prettier** extension | Formats your code |
| A modern browser (Chrome, Firefox, Edge, Safari) | Opens your pages |
| Browser DevTools (`F12`) | Inspect and debug HTML |

### Create your first project

1. Create a folder called `my-first-site`.
2. Open it in VS Code.
3. Create a file named `index.html`.
4. Type `!` and press **Tab**. VS Code (Emmet) generates a starter page.
5. Right-click the file and choose **Open with Live Server**.

Project structure:

```
my-first-site/
├── index.html
├── about.html
├── css/
│   └── styles.css
├── js/
│   └── script.js
└── images/
    └── logo.png
```

### Naming rules for files and folders

- Use **lowercase** and **hyphens**: `contact-us.html`, not `Contact Us.html`.
- No spaces or special characters.
- Name your homepage `index.html`. Web servers serve it automatically.

### Your first page

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>My First Page</title>
  </head>
  <body>
    <h1>Hello, World!</h1>
    <p>This is my first web page.</p>
  </body>
</html>
```

Save it and open it in the browser. You just built a web page.

## Part 3: Anatomy of an HTML document

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Page Title</title>
  </head>
  <body>
    <!-- Everything visible goes here -->
  </body>
</html>
```

| Part | Purpose |
| --- | --- |
| `<!DOCTYPE html>` | Tells the browser to use modern HTML rules. Always first line |
| `<html lang="en">` | The root element. `lang` sets the page language for screen readers, translators, and search engines |
| `<head>` | Information **about** the page (not displayed): title, metadata, links to CSS |
| `<meta charset="UTF-8">` | Character encoding. Lets you use accented letters, emoji, and all languages |
| `<meta name="viewport" ...>` | Makes the page display correctly on phones |
| `<title>` | Text in the browser tab and search results |
| `<body>` | Everything visible on the page |

### The document tree

The browser turns your HTML into a tree called the **DOM** (Document Object Model).

```
html
├── head
│   ├── meta
│   └── title
└── body
    ├── h1
    └── p
```

Elements inside others are **children**. The element containing them is the **parent**. CSS and JavaScript use this tree to find and change elements.

### Indentation

Indent children by two spaces. It makes your code readable and helps you spot missing closing tags.

```html
<body>
  <main>
    <p>Indented one level per parent</p>
  </main>
</body>
```

## Part 4: Elements, tags, and attributes

### Anatomy of an element

```html
<p class="intro">Hello, <strong>world</strong>!</p>
```

| Part | Example | Meaning |
| --- | --- | --- |
| Opening tag | `<p class="intro">` | Starts the element |
| Attribute | `class="intro"` | Extra information (name and value) |
| Content | `Hello, ...` | What is between the tags |
| Closing tag | `</p>` | Ends the element |
| Element | the whole thing | Opening tag + content + closing tag |

### Void (empty) elements

Some elements have no content and no closing tag:

```html
<br />
<hr />
<img src="photo.jpg" alt="A photo" />
<input type="text" />
<meta charset="UTF-8" />
<link rel="stylesheet" href="styles.css" />
```

The slash (`/`) is optional in HTML5, but many developers include it for consistency.

### Attributes

Attributes go in the **opening tag** as `name="value"`:

```html
<a href="https://example.com" target="_blank" title="Visit Example">Example</a>
<img src="cat.jpg" alt="A cat sleeping" width="400" height="300" />
<input type="email" name="email" required />
```

Rules:

- Always use **quotes** around values.
- Use lowercase attribute names.
- Some attributes are **boolean** (present means true): `required`, `disabled`, `checked`, `readonly`, `hidden`.

### Nesting rules

Elements must be closed in the **reverse order** they were opened.

```html
<!-- Correct -->
<p>This is <strong>important</strong> text.</p>

<!-- Wrong: tags cross each other -->
<p>This is <strong>important</p></strong>
```

### Block and inline elements

| Type | Behavior | Examples |
| --- | --- | --- |
| **Block** | Starts on a new line, takes the full width | `<div>`, `<p>`, `<h1>` to `<h6>`, `<ul>`, `<section>`, `<form>` |
| **Inline** | Flows within text, only as wide as its content | `<span>`, `<a>`, `<strong>`, `<em>`, `<img>`, `<code>` |

```html
<div>Block one</div>
<div>Block two (on a new line)</div>
<p>Text with an <a href="#">inline link</a> and <strong>bold word</strong> inside.</p>
```

Rule: **block elements can contain inline elements, but inline elements should not contain block elements.** (The exception is `<a>`, which can wrap block content in HTML5.)

### `<div>` and `<span>`: generic containers

They have no meaning of their own. Use them only when no semantic element fits, usually to group things for CSS or JavaScript.

```html
<div class="card">
  <p>Price: <span class="price">$19.99</span></p>
</div>
```

### Whitespace

Browsers collapse multiple spaces and line breaks into a single space.

```html
<p>This      text
has    lots of     spaces.</p>
```

Shows as: `This text has lots of spaces.`

**Try it:** create a page with an `<h1>`, two paragraphs, and a `<span>` around one word. Inspect it with DevTools and find the elements in the tree.

## Part 5: Text content

### Headings

Six levels, from most to least important:

```html
<h1>Main title of the page</h1>
<h2>Major section</h2>
<h3>Subsection</h3>
<h4>Sub-subsection</h4>
<h5>Minor heading</h5>
<h6>Smallest heading</h6>
```

Rules:

- Use **one `<h1>`** per page.
- Do not skip levels (for example, `<h2>` straight to `<h4>`).
- Choose headings for **structure**, not for size. Use CSS to change how they look.
- Headings create the outline that screen readers and search engines use.

### Paragraphs and line breaks

```html
<p>This is a paragraph. Browsers add space above and below it.</p>
<p>This is another paragraph.</p>

<p>
  123 Main Street<br />
  Davao City<br />
  Philippines
</p>

<hr />   <!-- a horizontal rule: a thematic break between sections -->
```

Use `<br />` only when a line break is part of the content (poems, addresses). Do not use it for spacing. Use CSS margins.

### Text formatting (semantic)

| Element | Meaning | Looks like |
| --- | --- | --- |
| `<strong>` | Strong importance | **Bold** |
| `<em>` | Emphasis (stress when spoken) | *Italic* |
| `<mark>` | Highlighted or relevant | Yellow highlight |
| `<small>` | Side comments, fine print | Smaller text |
| `<del>` | Deleted text | ~~Strikethrough~~ |
| `<ins>` | Inserted text | Underlined |
| `<sub>` | Subscript | H<sub>2</sub>O |
| `<sup>` | Superscript | E = mc<sup>2</sup> |
| `<code>` | Computer code | `monospace` |
| `<kbd>` | Keyboard input | <kbd>Ctrl</kbd> + <kbd>C</kbd> |
| `<samp>` | Sample program output | |
| `<var>` | A variable | *x* |
| `<abbr title="...">` | Abbreviation with a tooltip | |
| `<q>` | Short inline quote | "quoted" |
| `<cite>` | Title of a creative work | |
| `<time datetime="...">` | A date or time, machine-readable | |
| `<b>` and `<i>` | Visual style with no extra meaning (use sparingly) | **Bold**, *italic* |

```html
<p>This is <strong>very important</strong> and this is <em>emphasized</em>.</p>
<p>Water is H<sub>2</sub>O. Einstein wrote E = mc<sup>2</sup>.</p>
<p>Press <kbd>Ctrl</kbd> + <kbd>S</kbd> to save.</p>
<p>The <abbr title="World Wide Web Consortium">W3C</abbr> sets web standards.</p>
<p>Sale price: <del>$50</del> <ins>$35</ins></p>
<p>Our store opens on <time datetime="2026-12-25">December 25</time>.</p>
<p>As Shakespeare wrote, <q>To be, or not to be</q>.</p>
```

`<strong>` vs `<b>`: use `<strong>` when the text is genuinely important. Use CSS for purely visual bold.

### Quotations and code blocks

```html
<blockquote cite="https://example.com/source">
  <p>The best way to learn is by building things.</p>
  <footer>Someone Wise, <cite>A Book About Learning</cite></footer>
</blockquote>

<p>Use the <code>console.log()</code> function to print values.</p>

<pre><code>function greet(name) {
  return "Hello, " + name;
}</code></pre>
```

`<pre>` preserves spaces and line breaks. Combine it with `<code>` for code blocks.

### Address

```html
<address>
  Contact us:<br />
  <a href="mailto:hello@example.com">hello@example.com</a><br />
  <a href="tel:+639123456789">+63 912 345 6789</a>
</address>
```

### Line break opportunities

```html
<p>Super<wbr />cali<wbr />fragilistic<wbr />expialidocious</p>
```

`<wbr>` suggests where a very long word may break.

**Try it:** write a short article with one `<h1>`, two `<h2>` sections, a quote, a code sample, and a sentence containing `<strong>`, `<em>`, and `<mark>`.

## Part 6: Links and paths

The `<a>` (anchor) element creates hyperlinks, the "hyper" in HyperText.

### Basic link

```html
<a href="https://www.example.com">Visit Example</a>
```

### Types of links

```html
<!-- 1. External link (full URL) -->
<a href="https://developer.mozilla.org">MDN Web Docs</a>

<!-- 2. Internal link to another page of your site (relative path) -->
<a href="about.html">About us</a>
<a href="pages/contact.html">Contact</a>
<a href="../index.html">Back to home</a>

<!-- 3. Link to a section on the same page (anchor) -->
<a href="#pricing">Jump to pricing</a>
<h2 id="pricing">Pricing</h2>

<!-- 4. Link to a section on another page -->
<a href="about.html#team">Meet the team</a>

<!-- 5. Email link -->
<a href="mailto:hello@example.com">Email us</a>
<a href="mailto:hello@example.com?subject=Hello&body=Hi%20there">Email with subject</a>

<!-- 6. Phone link (works on phones) -->
<a href="tel:+639123456789">Call us</a>

<!-- 7. Download link -->
<a href="files/brochure.pdf" download>Download brochure</a>

<!-- 8. Link to the top of the page -->
<a href="#">Back to top</a>
```

### Opening in a new tab

```html
<a href="https://example.com" target="_blank" rel="noopener noreferrer">Opens in a new tab</a>
```

- `target="_blank"` opens a new tab.
- `rel="noopener noreferrer"` is a security best practice for links to other sites.
- Use new tabs sparingly. Many users prefer to choose themselves. If you do, tell people (for example, add "(opens in a new tab)").

### Wrapping other content in links

```html
<a href="product.html">
  <img src="shoe.jpg" alt="Red running shoe" width="200" />
  <p>Red Running Shoe</p>
</a>
```

### Good link text

| Bad | Good |
| --- | --- |
| `<a href="...">Click here</a>` | `<a href="...">Read the installation guide</a>` |
| `<a href="...">Link</a>` | `<a href="...">Download the 2026 price list (PDF)</a>` |

Link text should make sense on its own. Screen reader users often browse a list of links.

### File paths explained

| Path | Meaning | Example |
| --- | --- | --- |
| `file.html` | Same folder | `<a href="about.html">` |
| `folder/file.html` | Inside a subfolder | `<img src="images/logo.png">` |
| `../file.html` | One folder up | `<a href="../index.html">` |
| `../../file.html` | Two folders up | |
| `/file.html` | From the website root | `<a href="/about.html">` |
| `https://...` | Full web address | |

```
site/
├── index.html
├── about.html
├── images/
│   └── logo.png
└── blog/
    └── post1.html
```

From `blog/post1.html`:

```html
<a href="../index.html">Home</a>
<img src="../images/logo.png" alt="Logo" />
<a href="../about.html">About</a>
```

**Try it:** build a 3-page site (`index.html`, `about.html`, `contact.html`) with a navigation menu on each page linking to the others.

## Part 7: Images

### Basic image

```html
<img src="images/cat.jpg" alt="A grey cat sleeping on a sofa" width="600" height="400" />
```

| Attribute | Purpose |
| --- | --- |
| `src` | Path to the image (required) |
| `alt` | Text description (required for accessibility and SEO) |
| `width` and `height` | Size in pixels. Set both so the browser reserves space and avoids layout jumps |
| `loading="lazy"` | Loads the image only when it nears the screen |
| `decoding="async"` | Decodes without blocking rendering |

### Writing good alt text

| Situation | Alt text |
| --- | --- |
| Informative photo | Describe what matters: `alt="Chef plating pasta in a busy kitchen"` |
| Image that is a link | Describe the destination: `alt="Go to homepage"` |
| Purely decorative | Empty alt: `alt=""` (screen readers skip it) |
| Chart or diagram | Summarize the key takeaway, explain the details in nearby text |
| Image of text | Repeat the text |

Never write "image of" or "picture of". Screen readers already announce it.

### Lazy loading

```html
<img src="gallery-1.jpg" alt="Sunset over the sea" width="800" height="533" loading="lazy" />
```

Do **not** lazy load the main image at the top of the page.

### Figure and caption

```html
<figure>
  <img src="images/mountain.jpg" alt="Snow-capped mountain at sunrise" width="800" height="533" />
  <figcaption>Mount Apo at sunrise, Davao del Sur.</figcaption>
</figure>
```

### Responsive images

Serve different sizes to different screens:

```html
<img
  src="images/photo-800.jpg"
  srcset="images/photo-400.jpg 400w,
          images/photo-800.jpg 800w,
          images/photo-1600.jpg 1600w"
  sizes="(min-width: 1024px) 50vw, 100vw"
  alt="A busy street market"
  width="800"
  height="533"
/>
```

Serve different **crops or formats** with `<picture>`:

```html
<picture>
  <source media="(min-width: 768px)" srcset="images/hero-wide.webp" type="image/webp" />
  <source srcset="images/hero-square.webp" type="image/webp" />
  <img src="images/hero-square.jpg" alt="Our team at work" width="800" height="600" />
</picture>
```

The browser picks the first `<source>` that matches. The `<img>` is the fallback and is required.

### Image formats

| Format | Best for |
| --- | --- |
| JPEG (`.jpg`) | Photos |
| PNG | Graphics needing transparency |
| WebP | Smaller than JPEG and PNG, widely supported |
| AVIF | Smallest files, newer support |
| SVG | Logos, icons, and illustrations (scales perfectly) |
| GIF | Simple animations (prefer video for long ones) |

### Clickable image maps and SVG

```html
<!-- SVG inline: scalable and styleable with CSS -->
<svg width="48" height="48" viewBox="0 0 24 24" role="img" aria-label="Home">
  <path d="M3 12l9-9 9 9v9H3z" fill="currentColor" />
</svg>
```

**Try it:** add a figure with a caption, and a responsive `<picture>` using at least two sources.

## Part 8: Lists

### Unordered list (bullets)

```html
<ul>
  <li>Apples</li>
  <li>Bananas</li>
  <li>Cherries</li>
</ul>
```

### Ordered list (numbers)

```html
<ol>
  <li>Preheat the oven</li>
  <li>Mix the ingredients</li>
  <li>Bake for 30 minutes</li>
</ol>
```

Ordered list attributes:

```html
<ol start="5">...</ol>              <!-- begin counting at 5 -->
<ol reversed>...</ol>               <!-- count down -->
<ol type="A">...</ol>               <!-- A, B, C (also a, I, i) -->
<li value="10">Jump to ten</li>
```

### Nested lists

```html
<ul>
  <li>Fruits
    <ul>
      <li>Apple</li>
      <li>Mango</li>
    </ul>
  </li>
  <li>Vegetables
    <ol>
      <li>Carrot</li>
      <li>Broccoli</li>
    </ol>
  </li>
</ul>
```

A nested list goes **inside** an `<li>`, not directly inside the `<ul>`.

### Description list (terms and definitions)

```html
<dl>
  <dt>HTML</dt>
  <dd>The language that structures web pages.</dd>

  <dt>CSS</dt>
  <dd>The language that styles web pages.</dd>
</dl>
```

### Navigation menus are lists

```html
<nav aria-label="Main">
  <ul>
    <li><a href="index.html">Home</a></li>
    <li><a href="about.html">About</a></li>
    <li><a href="contact.html">Contact</a></li>
  </ul>
</nav>
```

CSS then turns this list into a horizontal menu. Using a list tells assistive technology how many items there are.

### Which list to use?

| If order matters | `<ol>` (steps, rankings) |
| --- | --- |
| If order does not matter | `<ul>` (features, menu items) |
| Terms with definitions | `<dl>` |

## Part 9: Tables

Use tables for **tabular data** (rows and columns of related information), never for page layout.

### Basic table

```html
<table>
  <caption>Monthly sales</caption>
  <thead>
    <tr>
      <th scope="col">Month</th>
      <th scope="col">Units</th>
      <th scope="col">Revenue</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">January</th>
      <td>120</td>
      <td>$2,400</td>
    </tr>
    <tr>
      <th scope="row">February</th>
      <td>150</td>
      <td>$3,000</td>
    </tr>
  </tbody>
  <tfoot>
    <tr>
      <th scope="row">Total</th>
      <td>270</td>
      <td>$5,400</td>
    </tr>
  </tfoot>
</table>
```

| Element | Purpose |
| --- | --- |
| `<table>` | The whole table |
| `<caption>` | Title of the table (helps accessibility) |
| `<thead>` `<tbody>` `<tfoot>` | Header, body, and footer groups |
| `<tr>` | A table row |
| `<th>` | A header cell (bold and centered by default) |
| `<td>` | A data cell |
| `scope="col"` or `scope="row"` | Tells assistive technology what a header applies to |

### Merging cells

```html
<table>
  <tr>
    <th colspan="2">Contact details</th>   <!-- spans 2 columns -->
  </tr>
  <tr>
    <td rowspan="2">Phones</td>            <!-- spans 2 rows -->
    <td>Mobile: 0912 345 6789</td>
  </tr>
  <tr>
    <td>Office: 082 123 4567</td>
  </tr>
</table>
```

### Styling and responsiveness

Tables have no borders or spacing by default. Add them with CSS (see `README-css.md`):

```css
table { border-collapse: collapse; width: 100%; }
th, td { border: 1px solid #ddd; padding: 0.5rem 0.75rem; text-align: left; }
thead { background: #f3f4f6; }
tbody tr:nth-child(even) { background: #fafafa; }
```

Wide tables on phones need horizontal scrolling:

```html
<div class="table-wrapper">
  <table>...</table>
</div>
```

```css
.table-wrapper { overflow-x: auto; }
```

**Try it:** build a weekly timetable with a caption, header row, header column, and one merged cell.

## Part 10: Forms

Forms collect input from users: sign-ups, logins, searches, checkouts, and contact messages.

### Basic form

```html
<form action="/submit" method="post">
  <label for="name">Name</label>
  <input type="text" id="name" name="name" />

  <label for="email">Email</label>
  <input type="email" id="email" name="email" />

  <button type="submit">Send</button>
</form>
```

### The `<form>` element

| Attribute | Purpose |
| --- | --- |
| `action` | URL that receives the data |
| `method` | `get` (data in the URL, for searches) or `post` (data in the request body, for sensitive or large data) |
| `enctype="multipart/form-data"` | Required when uploading files |
| `novalidate` | Turns off built-in browser validation |
| `autocomplete` | `on` or `off` for the whole form |

### Labels (always use them)

```html
<!-- Method 1: for and id -->
<label for="username">Username</label>
<input type="text" id="username" name="username" />

<!-- Method 2: wrapping -->
<label>
  Username
  <input type="text" name="username" />
</label>
```

Labels make forms usable with screen readers, and clicking the label focuses the input. **Never rely on placeholder text alone.**

### The `<input>` element and its types

```html
<input type="text" name="fullname" />
<input type="email" name="email" />
<input type="password" name="password" />
<input type="number" name="age" min="0" max="120" step="1" />
<input type="tel" name="phone" />
<input type="url" name="website" />
<input type="search" name="q" />
<input type="date" name="birthday" />
<input type="time" name="alarm" />
<input type="datetime-local" name="meeting" />
<input type="month" name="month" />
<input type="week" name="week" />
<input type="color" name="favorite" value="#2563eb" />
<input type="range" name="volume" min="0" max="100" value="50" />
<input type="file" name="avatar" accept="image/*" />
<input type="file" name="docs" accept=".pdf,.docx" multiple />
<input type="hidden" name="token" value="abc123" />
```

| Type | Gives you |
| --- | --- |
| `text` | Single-line text |
| `email` | Email validation, email keyboard on phones |
| `password` | Hidden characters |
| `number` | Numeric input with spinner, `min`, `max`, `step` |
| `tel` | Phone keypad on mobile |
| `url` | URL validation |
| `search` | Search field, often with a clear button |
| `date`, `time`, `datetime-local`, `month`, `week` | Native date and time pickers |
| `color` | Color picker |
| `range` | Slider |
| `file` | File upload |
| `hidden` | Invisible data sent with the form |

### Checkboxes and radio buttons

```html
<!-- Checkboxes: choose zero or more -->
<fieldset>
  <legend>Which toppings?</legend>
  <label><input type="checkbox" name="toppings" value="cheese" checked /> Cheese</label>
  <label><input type="checkbox" name="toppings" value="mushroom" /> Mushrooms</label>
  <label><input type="checkbox" name="toppings" value="olives" /> Olives</label>
</fieldset>

<!-- Radio buttons: choose exactly one (same name groups them) -->
<fieldset>
  <legend>Size</legend>
  <label><input type="radio" name="size" value="small" /> Small</label>
  <label><input type="radio" name="size" value="medium" checked /> Medium</label>
  <label><input type="radio" name="size" value="large" /> Large</label>
</fieldset>
```

`<fieldset>` and `<legend>` group related controls and give the group a name for assistive technology.

### Textarea

```html
<label for="message">Message</label>
<textarea id="message" name="message" rows="5" cols="40" maxlength="500"
          placeholder="Write your message..."></textarea>
```

### Select (dropdown)

```html
<label for="country">Country</label>
<select id="country" name="country">
  <option value="">Choose a country</option>
  <optgroup label="Asia">
    <option value="ph">Philippines</option>
    <option value="jp">Japan</option>
  </optgroup>
  <optgroup label="Europe">
    <option value="fr">France</option>
    <option value="de" selected>Germany</option>
  </optgroup>
</select>

<!-- Multiple selection -->
<select name="skills" multiple size="4">
  <option>HTML</option>
  <option>CSS</option>
  <option>JavaScript</option>
</select>
```

### Datalist (suggestions while typing)

```html
<label for="browser">Favorite browser</label>
<input list="browsers" id="browser" name="browser" />
<datalist id="browsers">
  <option value="Chrome"></option>
  <option value="Firefox"></option>
  <option value="Safari"></option>
  <option value="Edge"></option>
</datalist>
```

### Buttons

```html
<button type="submit">Submit</button>   <!-- sends the form -->
<button type="reset">Reset</button>     <!-- clears the form -->
<button type="button">Click me</button><!-- does nothing until JavaScript -->
```

A `<button>` inside a form defaults to `submit`. Always set `type` explicitly.

### Progress, meter, and output

```html
<label for="file">Upload progress</label>
<progress id="file" max="100" value="70">70%</progress>

<label for="disk">Disk usage</label>
<meter id="disk" min="0" max="100" low="60" high="85" optimum="30" value="75">75%</meter>
```

### Validation attributes

Browsers validate for free, with no JavaScript.

| Attribute | Purpose | Example |
| --- | --- | --- |
| `required` | Must be filled | `<input required>` |
| `minlength` `maxlength` | Text length limits | `minlength="8"` |
| `min` `max` | Number and date limits | `min="18" max="99"` |
| `step` | Allowed increments | `step="0.01"` |
| `pattern` | Regular expression | `pattern="[0-9]{4}"` |
| `type` | Format check (`email`, `url`) | `type="email"` |
| `title` | Hint shown with the pattern error | `title="Four digits"` |

### Other useful attributes

| Attribute | Purpose |
| --- | --- |
| `name` | Key sent to the server (**required** to be submitted) |
| `value` | Default or submitted value |
| `placeholder` | Hint text inside an empty field (not a replacement for a label) |
| `disabled` | Cannot be used or submitted |
| `readonly` | Visible and submitted, but not editable |
| `autofocus` | Focuses on page load (use sparingly) |
| `autocomplete` | Helps browsers autofill: `name`, `email`, `username`, `new-password`, `current-password`, `tel`, `street-address`, `postal-code`, `cc-number` |
| `multiple` | Allow several values (files, emails, select) |
| `accept` | Allowed file types |
| `inputmode` | Suggest a mobile keyboard: `numeric`, `decimal`, `email`, `tel` |

### Complete sign-up form

```html
<form action="/register" method="post">
  <h2>Create your account</h2>

  <p>
    <label for="fullname">Full name</label><br />
    <input type="text" id="fullname" name="fullname" autocomplete="name" required />
  </p>

  <p>
    <label for="email">Email</label><br />
    <input type="email" id="email" name="email" autocomplete="email" required />
  </p>

  <p>
    <label for="password">Password (at least 8 characters)</label><br />
    <input type="password" id="password" name="password" minlength="8"
           autocomplete="new-password" required />
  </p>

  <p>
    <label for="birthday">Birthday</label><br />
    <input type="date" id="birthday" name="birthday" max="2010-12-31" />
  </p>

  <fieldset>
    <legend>Account type</legend>
    <label><input type="radio" name="type" value="personal" checked /> Personal</label>
    <label><input type="radio" name="type" value="business" /> Business</label>
  </fieldset>

  <p>
    <label for="bio">About you</label><br />
    <textarea id="bio" name="bio" rows="4" maxlength="300"></textarea>
  </p>

  <p>
    <label>
      <input type="checkbox" name="terms" required />
      I agree to the <a href="/terms.html">terms and conditions</a>
    </label>
  </p>

  <button type="submit">Sign up</button>
</form>
```

### GET vs POST

| | GET | POST |
| --- | --- | --- |
| Data location | In the URL (`?q=html`) | In the request body |
| Visible in URL and history | Yes | No |
| Use for | Searches, filters (safe to bookmark and repeat) | Logins, registrations, payments, anything that changes data |
| Size limit | Small | Large |

> HTML only collects and sends data. A server (for example your Express API) must receive and process it. **Never trust browser validation alone.** Always validate on the server too.

**Try it:** build a contact form with name, email, a topic dropdown, a message box, and a required consent checkbox. Try submitting it empty to see built-in validation.

## Part 11: Semantic HTML and page structure

**Semantic elements** describe their meaning, not just their appearance. They help screen readers, search engines, and other developers understand your page.

### Page layout elements

```html
<body>
  <header>
    <a href="/" class="logo">Brightly</a>
    <nav aria-label="Main">
      <ul>
        <li><a href="#home">Home</a></li>
        <li><a href="#blog">Blog</a></li>
      </ul>
    </nav>
  </header>

  <main>
    <article>
      <header>
        <h1>How to Learn HTML</h1>
        <p>By Ana Cruz, <time datetime="2026-03-03">March 3, 2026</time></p>
      </header>

      <section>
        <h2>Start with the basics</h2>
        <p>...</p>
      </section>

      <section>
        <h2>Build projects</h2>
        <p>...</p>
      </section>

      <footer>
        <p>Tags: html, beginners</p>
      </footer>
    </article>

    <aside>
      <h2>Related posts</h2>
      <ul>
        <li><a href="#">Intro to CSS</a></li>
      </ul>
    </aside>
  </main>

  <footer>
    <p>&copy; 2026 Brightly</p>
  </footer>
</body>
```

| Element | Meaning | Notes |
| --- | --- | --- |
| `<header>` | Introductory content or navigation aids | Page header or the header of a section or article |
| `<nav>` | Major navigation links | Label several navs with `aria-label` |
| `<main>` | The main content of the page | **Only one** per page |
| `<section>` | A thematic group of content, usually with a heading | |
| `<article>` | Self-contained content that makes sense on its own | Blog post, product card, comment |
| `<aside>` | Related but tangential content | Sidebar, pull quote |
| `<footer>` | Footer for the page or a section | Copyright, links, authorship |
| `<figure>` and `<figcaption>` | A self-contained illustration with a caption | |
| `<address>` | Contact information | |
| `<time>` | A date or time | `datetime` attribute is machine-readable |
| `<mark>` | Highlighted text | |
| `<details>` and `<summary>` | Expandable content | See Part 13 |

### `<div>` soup vs semantic HTML

```html
<!-- Hard to understand -->
<div class="header">
  <div class="nav">
    <div class="link">Home</div>
  </div>
</div>
<div class="main">...</div>

<!-- Clear meaning -->
<header>
  <nav>
    <a href="/">Home</a>
  </nav>
</header>
<main>...</main>
```

### Choosing the right element

| You want | Use | Not |
| --- | --- | --- |
| A clickable action | `<button>` | `<div onclick>` |
| Navigation to another page | `<a href>` | `<span onclick>` |
| A list of items | `<ul>` or `<ol>` | Several `<div>` or `<br>` |
| A page title | `<h1>` | `<p>` styled big |
| Tabular data | `<table>` | `<div>` grid for data |
| A group of related fields | `<fieldset>` | `<div>` |
| Emphasis | `<em>` / `<strong>` | `<i>` / `<b>` for meaning |

### Benefits

- **Accessibility:** screen readers jump between landmarks (`header`, `nav`, `main`, `footer`).
- **SEO:** search engines understand your content structure.
- **Maintainability:** code is self-documenting.
- **Free features:** `<button>`, `<details>`, and form elements bring keyboard support and behavior without JavaScript.

## Part 12: Audio, video, and embeds

### Video

```html
<video controls width="640" height="360" poster="images/video-cover.jpg" preload="metadata">
  <source src="videos/intro.webm" type="video/webm" />
  <source src="videos/intro.mp4" type="video/mp4" />
  <track kind="captions" src="videos/intro-en.vtt" srclang="en" label="English" default />
  Your browser does not support the video tag.
</video>
```

| Attribute | Purpose |
| --- | --- |
| `controls` | Show play, pause, volume, and fullscreen controls |
| `poster` | Image shown before playing |
| `preload` | `none`, `metadata`, or `auto` |
| `autoplay` | Start automatically (browsers require `muted` too, and it can annoy users) |
| `muted` | Start silent |
| `loop` | Repeat |
| `playsinline` | Play inside the page on iPhones |
| `<track>` | Captions or subtitles (important for accessibility) |

Background video example:

```html
<video autoplay muted loop playsinline aria-hidden="true">
  <source src="videos/background.mp4" type="video/mp4" />
</video>
```

### Audio

```html
<audio controls preload="none">
  <source src="audio/podcast.ogg" type="audio/ogg" />
  <source src="audio/podcast.mp3" type="audio/mpeg" />
  Your browser does not support audio.
</audio>
```

Provide a **transcript** for spoken audio.

### Embeds with `<iframe>`

```html
<!-- YouTube video -->
<iframe
  width="560"
  height="315"
  src="https://www.youtube.com/embed/VIDEO_ID"
  title="Video title describing the content"
  loading="lazy"
  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
  allowfullscreen
></iframe>

<!-- Google Map -->
<iframe
  src="https://www.google.com/maps/embed?pb=..."
  title="Map of our store location"
  width="600"
  height="450"
  loading="lazy"
  referrerpolicy="no-referrer-when-downgrade"
></iframe>
```

Always give iframes a `title`. Only embed trusted sources. For untrusted content use the `sandbox` attribute.

Make an embed responsive with CSS:

```css
.video-wrapper iframe { width: 100%; height: auto; aspect-ratio: 16 / 9; }
```

### Other embedding elements

| Element | Use |
| --- | --- |
| `<canvas>` | Draw graphics with JavaScript |
| `<svg>` | Vector graphics |
| `<object>` and `<embed>` | Embed PDFs and other plugin-style content |

```html
<a href="files/report.pdf">Download the report (PDF)</a>
```

Linking to a PDF is usually better than embedding it.

## Part 13: Interactive elements

### Details and summary (accordion with no JavaScript)

```html
<details>
  <summary>What is your return policy?</summary>
  <p>You can return any item within 30 days for a full refund.</p>
</details>

<details open>
  <summary>Open by default</summary>
  <p>This panel starts expanded.</p>
</details>
```

FAQ example with a group (shared `name` makes them behave like an accordion where only one opens in supporting browsers):

```html
<details name="faq">
  <summary>How do I place an order?</summary>
  <p>Add items to your cart and check out.</p>
</details>
<details name="faq">
  <summary>Which payment methods do you accept?</summary>
  <p>Cards and bank transfer.</p>
</details>
```

### Dialog (modal window)

```html
<button id="open">Delete account</button>

<dialog id="confirm">
  <form method="dialog">
    <h2>Are you sure?</h2>
    <p>This cannot be undone.</p>
    <button value="cancel">Cancel</button>
    <button value="confirm">Delete</button>
  </form>
</dialog>

<script>
  const dialog = document.getElementById('confirm');
  document.getElementById('open').addEventListener('click', () => dialog.showModal());
  dialog.addEventListener('close', () => console.log('Chose:', dialog.returnValue));
</script>
```

`showModal()` gives you a backdrop, focus trapping, and the `Esc` key to close, all built in.

### Popover (simple pop-up with no JavaScript)

```html
<button popovertarget="tip">Show tip</button>
<div id="tip" popover>This is a popover. Click outside to close it.</div>
```

### Search, time, and other helpers

```html
<search>
  <form action="/search" method="get">
    <label for="q">Search</label>
    <input type="search" id="q" name="q" />
    <button>Go</button>
  </form>
</search>
```

### Content editable and drag

```html
<p contenteditable="true">You can edit this text in the browser.</p>
<div draggable="true">Drag me</div>
```

### Template and slot (for web components)

```html
<template id="row">
  <li class="item"></li>
</template>
```

`<template>` content is not displayed. JavaScript clones it to create elements.

## Part 14: The head: metadata, SEO, and social sharing

Everything inside `<head>` describes the page.

```html
<head>
  <!-- Required basics -->
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Learn HTML Step by Step | Brightly</title>

  <!-- SEO -->
  <meta name="description" content="A complete beginner guide to HTML with examples, exercises, and projects." />
  <link rel="canonical" href="https://example.com/learn-html" />
  <meta name="robots" content="index, follow" />
  <meta name="author" content="Ana Cruz" />

  <!-- Icons and theme -->
  <link rel="icon" href="/favicon.ico" sizes="any" />
  <link rel="icon" href="/icon.svg" type="image/svg+xml" />
  <link rel="apple-touch-icon" href="/apple-touch-icon.png" />
  <meta name="theme-color" content="#2563eb" />

  <!-- Open Graph: previews on Facebook, LinkedIn, Messenger -->
  <meta property="og:type" content="article" />
  <meta property="og:title" content="Learn HTML Step by Step" />
  <meta property="og:description" content="A complete beginner guide to HTML." />
  <meta property="og:image" content="https://example.com/images/og-cover.jpg" />
  <meta property="og:url" content="https://example.com/learn-html" />

  <!-- Twitter / X card -->
  <meta name="twitter:card" content="summary_large_image" />

  <!-- Styles and scripts -->
  <link rel="stylesheet" href="css/styles.css" />
  <script src="js/script.js" defer></script>
</head>
```

### Title and description tips

| Element | Best practice |
| --- | --- |
| `<title>` | Unique for every page, 50 to 60 characters, most important words first |
| Meta description | Unique, 120 to 160 characters, written to make people click |
| `<h1>` | One per page, matches the page topic |
| Canonical link | Points to the preferred URL when the same content has several |
| Alt text | Describes images, helps image search |
| URLs | Short, lowercase, hyphen-separated: `/learn-html-basics` |

### Preloading and performance hints

```html
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preload" href="fonts/inter.woff2" as="font" type="font/woff2" crossorigin />
<link rel="dns-prefetch" href="https://analytics.example.com" />
```

### Structured data (optional, helps rich search results)

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "Learn HTML Step by Step",
  "author": { "@type": "Person", "name": "Ana Cruz" },
  "datePublished": "2026-03-03"
}
</script>
```

### The `<base>` element

```html
<base href="https://example.com/" target="_blank" />
```

Sets a base URL for all relative links. Use it carefully, because it affects every link on the page.

## Part 15: Connecting CSS and JavaScript

### CSS

```html
<!-- External file (best) -->
<link rel="stylesheet" href="css/styles.css" />

<!-- Internal -->
<style>
  body { font-family: system-ui, sans-serif; }
</style>

<!-- Inline (avoid) -->
<p style="color: red;">Red text</p>
```

### JavaScript

```html
<!-- External file, placed in the head with defer (recommended) -->
<head>
  <script src="js/script.js" defer></script>
</head>

<!-- Or at the end of the body -->
<body>
  ...
  <script src="js/script.js"></script>
</body>

<!-- ES modules -->
<script type="module" src="js/main.js"></script>

<!-- Inline -->
<script>
  console.log('Hello from the page');
</script>

<!-- Fallback when JavaScript is off -->
<noscript>Please enable JavaScript to use this site.</noscript>
```

| Attribute | Behavior |
| --- | --- |
| (none) | Pauses HTML parsing while the script downloads and runs |
| `defer` | Downloads in parallel, runs after the HTML is parsed, keeps order (**best default**) |
| `async` | Downloads in parallel, runs as soon as ready, no order guarantee (analytics, ads) |
| `type="module"` | Modern modules, deferred automatically |

### Connecting HTML elements to JavaScript

```html
<button id="greet">Say hello</button>
<p id="output"></p>

<script>
  document.getElementById('greet').addEventListener('click', () => {
    document.getElementById('output').textContent = 'Hello, world!';
  });
</script>
```

### Connecting HTML elements to CSS

```html
<p id="intro" class="lead highlight">Styled paragraph</p>
```

```css
#intro { margin-top: 2rem; }          /* id: unique element */
.lead { font-size: 1.25rem; }         /* class: reusable */
.highlight { background: yellow; }
```

## Part 16: Global attributes and data attributes

Global attributes work on **any** element.

| Attribute | Purpose | Example |
| --- | --- | --- |
| `id` | Unique identifier (links, CSS, JS) | `id="contact"` |
| `class` | One or more reusable labels | `class="card featured"` |
| `style` | Inline CSS | `style="color: red"` |
| `title` | Tooltip text | `title="More info"` |
| `lang` | Language of the element | `lang="fr"` |
| `dir` | Text direction | `dir="rtl"` |
| `hidden` | Hide the element | `<p hidden>` |
| `tabindex` | Keyboard focus order | `tabindex="0"` or `-1` |
| `contenteditable` | Make editable | |
| `draggable` | Make draggable | |
| `spellcheck` | Enable or disable spellcheck | |
| `translate` | Allow or block translation | `translate="no"` |
| `inert` | Make a section non-interactive | |
| `popover` | Turn into a popover | |
| `aria-*` and `role` | Accessibility (Part 18) | |
| `data-*` | Custom data | below |

### Rules for `id`

- Must be **unique** on the page.
- Use letters, numbers, hyphens, and underscores. Start with a letter.
- Use it for anchors, labels, and JavaScript hooks. Prefer classes for styling.

### Data attributes

Store custom information on elements for JavaScript or CSS.

```html
<button data-product-id="42" data-price="19.99" data-action="add-to-cart">
  Add to cart
</button>

<script>
  const btn = document.querySelector('[data-action="add-to-cart"]');
  btn.addEventListener('click', () => {
    console.log(btn.dataset.productId);  // "42"
    console.log(btn.dataset.price);      // "19.99"
  });
</script>
```

```css
[data-status="error"] { color: crimson; }
```

### Language changes within a page

```html
<p>The French say <span lang="fr">bonjour</span>.</p>
```

## Part 17: Special characters and comments

### Character entities

Some characters have a special meaning in HTML, so you write them as **entities**.

| Character | Entity | Name |
| --- | --- | --- |
| `<` | `&lt;` | Less than |
| `>` | `&gt;` | Greater than |
| `&` | `&amp;` | Ampersand |
| `"` | `&quot;` | Double quote |
| `'` | `&apos;` | Apostrophe |
| (space) | `&nbsp;` | Non-breaking space |
| `©` | `&copy;` | Copyright |
| `®` | `&reg;` | Registered |
| `™` | `&trade;` | Trademark |
| `€` | `&euro;` | Euro |
| `£` | `&pound;` | Pound |
| `→` | `&rarr;` | Right arrow |
| `—` | `&mdash;` | Em dash |
| `…` | `&hellip;` | Ellipsis |

```html
<p>Use &lt;p&gt; to create a paragraph.</p>
<p>Salt &amp; pepper</p>
<p>&copy; 2026 My Company. All rights reserved.</p>
<p>10&nbsp;km</p>   <!-- keeps "10" and "km" on the same line -->
```

With `<meta charset="UTF-8">` you can also type characters like `©`, `é`, `€`, and emoji directly.

### Comments

```html
<!-- This comment is not shown in the page -->

<!--
  Multi-line comment.
  Use comments to explain WHY, or to temporarily disable code.
-->
```

Comments are visible in "View Source", so never put secrets in them.

## Part 18: Accessibility

Accessible HTML works for everyone, including people using screen readers, keyboards, voice control, or magnification. It also improves SEO.

### The golden rules

| Rule | How |
| --- | --- |
| Use semantic elements | `<button>`, `<nav>`, `<main>`, headings, lists |
| Give every image an `alt` | Describe it, or `alt=""` if decorative |
| Label every form control | `<label for="...">` |
| Keep a logical heading order | One `<h1>`, no skipped levels |
| Make everything keyboard accessible | Tab, Enter, Space, Esc must work |
| Do not rely on color alone | Add text or icons |
| Provide captions and transcripts | For video and audio |
| Set the page language | `<html lang="en">` |
| Use descriptive link text | Not "click here" |
| Ensure enough color contrast | 4.5:1 for normal text |

### Skip link

Lets keyboard users jump past the navigation:

```html
<body>
  <a href="#main" class="skip-link">Skip to main content</a>
  <header>...</header>
  <main id="main">...</main>
</body>
```

```css
.skip-link { position: absolute; left: -9999px; }
.skip-link:focus { left: 1rem; top: 1rem; background: #fff; padding: 0.5rem 1rem; z-index: 1000; }
```

### Landmarks

Screen reader users jump between these regions: `<header>`, `<nav>`, `<main>`, `<aside>`, `<footer>`, and `<form>` or `<section>` with an accessible name.

```html
<nav aria-label="Main">...</nav>
<nav aria-label="Footer">...</nav>
```

### ARIA: the first rule

**ARIA** (Accessible Rich Internet Applications) adds extra meaning when native HTML cannot.

> **First rule of ARIA: do not use ARIA if a native HTML element does the job.**

```html
<!-- Bad: needs lots of ARIA and JavaScript to behave like a button -->
<div role="button" tabindex="0">Save</div>

<!-- Good -->
<button type="button">Save</button>
```

Useful ARIA attributes:

```html
<button aria-label="Close dialog">×</button>            <!-- name for icon-only button -->
<button aria-expanded="false" aria-controls="menu">Menu</button>
<ul id="menu" hidden>...</ul>

<input aria-describedby="pw-help" type="password" />
<p id="pw-help">Use at least 8 characters.</p>

<div role="alert">Your changes were saved.</div>         <!-- announced immediately -->
<div aria-live="polite" id="status"></div>               <!-- announces updates politely -->
<span aria-hidden="true">★</span>                        <!-- hide decorative content from screen readers -->
```

### Forms and errors

```html
<label for="email">Email</label>
<input type="email" id="email" name="email" required
       aria-describedby="email-error" aria-invalid="true" />
<p id="email-error" role="alert">Please enter a valid email address.</p>
```

### Tab order

- Natural order follows the HTML order, so write your HTML in a logical sequence.
- `tabindex="0"` adds an element to the tab order.
- `tabindex="-1"` makes it focusable by script but not by Tab.
- **Never use positive values** (`tabindex="5"`).

### Test accessibility

1. Unplug your mouse and navigate with the **Tab** key only.
2. Zoom the page to 200%.
3. Use a screen reader (NVDA on Windows, VoiceOver on Mac, TalkBack on Android).
4. Run **Lighthouse** in Chrome DevTools, or the **axe DevTools** extension.
5. Check contrast with the [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/).

## Part 19: Best practices

| Practice | Why |
| --- | --- |
| Start every page with `<!DOCTYPE html>` | Avoids quirks mode |
| Declare `lang`, `charset`, and `viewport` | Language, encoding, mobile support |
| Use semantic elements | Meaning, accessibility, SEO |
| One `<h1>`, logical heading order | Document outline |
| Always close tags and use lowercase | Predictable parsing |
| Quote all attribute values | Avoids bugs |
| Indent consistently | Readability |
| Give images `alt`, `width`, and `height` | Accessibility and no layout shift |
| Label every form field | Usability |
| Keep structure (HTML), style (CSS), and behavior (JS) separate | Maintainability |
| Prefer classes over IDs for styling | Flexible and low specificity |
| Name classes by purpose (`.alert`) not looks (`.red-box`) | Easier to change later |
| Use relative paths for your own files | Site works anywhere |
| Compress and size images appropriately | Faster pages |
| Add descriptive `<title>` and meta description | Search results |
| Validate your HTML | Catches errors |
| Do not use deprecated tags | See below |

### Deprecated elements: do not use

| Old | Use instead |
| --- | --- |
| `<font>`, `<basefont>` | CSS `font-*` |
| `<center>` | CSS `text-align`, Flexbox |
| `<marquee>`, `<blink>` | CSS animation |
| `<big>`, `<strike>`, `<u>` for styling | CSS |
| `<frame>`, `<frameset>` | `<iframe>` or a proper layout |
| Table layouts | CSS Grid and Flexbox |
| Attributes like `bgcolor`, `align`, `border` | CSS |

## Part 20: Validating and debugging HTML

### Validate

Paste your code or URL into the **[W3C Markup Validator](https://validator.w3.org/)**. It reports unclosed tags, bad nesting, and invalid attributes.

### Use DevTools

1. Right-click an element and choose **Inspect**.
2. The **Elements** panel shows the DOM the browser actually built. If it differs from your file, you have an error.
3. Hover elements to see their size and box model.
4. Edit text and attributes live to experiment.

### Common errors and fixes

| Symptom | Likely cause |
| --- | --- |
| Whole page looks wrong after one edit | Unclosed tag or a stray `<`. Check the nearest edit |
| Page text is garbled (`Ã©`) | Missing `<meta charset="UTF-8">`, or the file is not saved as UTF-8 |
| Page tiny on a phone | Missing viewport meta tag |
| Image does not show | Wrong path or filename (case matters on servers), missing file |
| Link goes to the wrong place | Relative path error (`../`), missing `https://` on external links |
| `#anchor` link does nothing | No element with that `id` |
| Form data not received | Missing `name` attributes, wrong `action` or `method` |
| Label does not focus the input | `for` does not match the input's `id` |
| Radio buttons do not exclude each other | They need the **same** `name` |
| Styles not applied | Stylesheet link path wrong, or `<link>` not inside `<head>` |
| Script does not run | Wrong path, or it runs before the element exists (use `defer`) |
| Duplicate `id` | Each `id` must be unique, otherwise JavaScript and anchors misbehave |

### Browser quirks of HTML parsing

Browsers are forgiving. They fix many mistakes silently, which hides bugs. For example, a `<div>` inside a `<p>` closes the paragraph early. Validate regularly instead of trusting that it "looks fine".

## Part 21: Final project: a complete website

Build a small personal website with three pages. This uses nearly everything from this guide.

### Folder structure

```
my-website/
├── index.html
├── projects.html
├── contact.html
├── css/
│   └── styles.css
├── js/
│   └── script.js
└── images/
    ├── profile.jpg
    └── project-1.jpg
```

### `index.html`

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Ana Cruz | Web Developer</title>
    <meta name="description" content="Portfolio of Ana Cruz, a web developer who builds fast, accessible websites." />
    <meta name="theme-color" content="#2563eb" />
    <meta property="og:title" content="Ana Cruz | Web Developer" />
    <meta property="og:description" content="Fast, accessible websites." />
    <link rel="icon" href="images/favicon.svg" type="image/svg+xml" />
    <link rel="stylesheet" href="css/styles.css" />
    <script src="js/script.js" defer></script>
  </head>

  <body>
    <a href="#main" class="skip-link">Skip to main content</a>

    <header class="site-header">
      <a href="index.html" class="logo">Ana Cruz</a>
      <nav aria-label="Main">
        <ul>
          <li><a href="index.html" aria-current="page">Home</a></li>
          <li><a href="projects.html">Projects</a></li>
          <li><a href="contact.html">Contact</a></li>
        </ul>
      </nav>
    </header>

    <main id="main">
      <section class="hero" aria-labelledby="hero-title">
        <img
          src="images/profile.jpg"
          alt="Portrait of Ana Cruz smiling at her desk"
          width="240"
          height="240"
        />
        <div>
          <h1 id="hero-title">Hi, I'm Ana. I build websites.</h1>
          <p>
            I am a <strong>web developer</strong> who loves <em>clean code</em> and accessible design.
          </p>
          <p>
            <a href="projects.html" class="button">See my projects</a>
            <a href="files/ana-cruz-cv.pdf" download>Download CV (PDF)</a>
          </p>
        </div>
      </section>

      <section aria-labelledby="skills-title">
        <h2 id="skills-title">Skills</h2>
        <ul>
          <li>HTML and semantic markup</li>
          <li>CSS, Flexbox, Grid, Tailwind CSS</li>
          <li>JavaScript, React, Node.js</li>
        </ul>

        <h3>Learning progress</h3>
        <p>
          <label for="react-progress">React</label>
          <progress id="react-progress" max="100" value="65">65%</progress>
        </p>
      </section>

      <section aria-labelledby="exp-title">
        <h2 id="exp-title">Experience</h2>
        <table>
          <caption>Work history</caption>
          <thead>
            <tr>
              <th scope="col">Year</th>
              <th scope="col">Role</th>
              <th scope="col">Company</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td><time datetime="2026">2026</time></td>
              <th scope="row">Frontend Developer</th>
              <td>Brightly</td>
            </tr>
            <tr>
              <td><time datetime="2024">2024</time></td>
              <th scope="row">Junior Developer</th>
              <td>Pixel Studio</td>
            </tr>
          </tbody>
        </table>
      </section>

      <section aria-labelledby="faq-title">
        <h2 id="faq-title">FAQ</h2>
        <details>
          <summary>Are you available for freelance work?</summary>
          <p>Yes, from January. <a href="contact.html">Contact me</a> to discuss your project.</p>
        </details>
        <details>
          <summary>Which tools do you use?</summary>
          <p>VS Code, Git, Figma, and a lot of coffee.</p>
        </details>
      </section>
    </main>

    <footer class="site-footer">
      <address>
        <a href="mailto:ana@example.com">ana@example.com</a>
      </address>
      <p><small>&copy; 2026 Ana Cruz. All rights reserved.</small></p>
    </footer>
  </body>
</html>
```

### `projects.html` (key section)

```html
<main id="main">
  <h1>Projects</h1>

  <article>
    <header>
      <h2>Student Budget Optimizer</h2>
      <p><time datetime="2026-02-15">February 2026</time></p>
    </header>

    <figure>
      <img
        src="images/project-1.jpg"
        alt="Screenshot of the budget app showing a monthly spending chart"
        width="800"
        height="500"
        loading="lazy"
      />
      <figcaption>The home screen of the budget app.</figcaption>
    </figure>

    <p>A mobile app built with Expo and React Native that helps students stay within budget.</p>

    <h3>Tech stack</h3>
    <ul>
      <li>Expo and React Native</li>
      <li>Node.js and Express</li>
      <li>PostgreSQL</li>
    </ul>

    <p>
      <a href="https://github.com/example/budget" target="_blank" rel="noopener noreferrer">
        View on GitHub (opens in a new tab)
      </a>
    </p>
  </article>
</main>
```

### `contact.html` (key section)

```html
<main id="main">
  <h1>Contact me</h1>
  <p>Fill in the form and I will reply within two days.</p>

  <form action="https://example.com/contact" method="post">
    <p>
      <label for="name">Your name</label><br />
      <input type="text" id="name" name="name" autocomplete="name" required />
    </p>

    <p>
      <label for="email">Email</label><br />
      <input type="email" id="email" name="email" autocomplete="email" required />
    </p>

    <p>
      <label for="topic">Topic</label><br />
      <select id="topic" name="topic" required>
        <option value="">Choose a topic</option>
        <option value="project">New project</option>
        <option value="job">Job offer</option>
        <option value="other">Something else</option>
      </select>
    </p>

    <fieldset>
      <legend>Preferred reply</legend>
      <label><input type="radio" name="reply" value="email" checked /> Email</label>
      <label><input type="radio" name="reply" value="phone" /> Phone</label>
    </fieldset>

    <p>
      <label for="message">Message</label><br />
      <textarea id="message" name="message" rows="6" minlength="10" required></textarea>
    </p>

    <p>
      <label>
        <input type="checkbox" name="consent" required />
        I agree to be contacted about my message.
      </label>
    </p>

    <button type="submit">Send message</button>
  </form>
</main>
```

### `css/styles.css` (minimal styling so it looks decent)

```css
*, *::before, *::after { box-sizing: border-box; }

body {
  margin: 0;
  font-family: system-ui, sans-serif;
  line-height: 1.6;
  color: #1f2937;
}

main, .site-header, .site-footer { max-width: 60rem; margin-inline: auto; padding: 1.5rem 1rem; }

.skip-link { position: absolute; left: -9999px; }
.skip-link:focus { left: 1rem; top: 1rem; background: #fff; padding: 0.5rem 1rem; }

.site-header { display: flex; justify-content: space-between; align-items: center; }
.site-header ul { display: flex; gap: 1.25rem; list-style: none; margin: 0; padding: 0; }
.logo { font-weight: 800; text-decoration: none; color: inherit; }
a[aria-current="page"] { font-weight: 700; }

.hero { display: flex; flex-wrap: wrap; align-items: center; gap: 2rem; }
.hero img { border-radius: 50%; }

.button { background: #2563eb; color: #fff; padding: 0.6rem 1.2rem; border-radius: 999px; text-decoration: none; }

table { border-collapse: collapse; width: 100%; }
th, td { border: 1px solid #e5e7eb; padding: 0.5rem 0.75rem; text-align: left; }
caption { text-align: left; font-weight: 600; padding-bottom: 0.5rem; }

form p { margin: 0 0 1rem; }
input, select, textarea { width: 100%; max-width: 28rem; padding: 0.5rem; font: inherit; }
input[type="radio"], input[type="checkbox"] { width: auto; }
button { padding: 0.6rem 1.2rem; font: inherit; cursor: pointer; }

figure { margin: 0 0 1rem; }
figure img { max-width: 100%; height: auto; }

.site-footer { border-top: 1px solid #e5e7eb; text-align: center; }
```

### `js/script.js`

```js
// Confirm external links that open in a new tab are announced to users
document.querySelectorAll('a[target="_blank"]').forEach((link) => {
  link.setAttribute('rel', 'noopener noreferrer');
});

// Simple form feedback
const form = document.querySelector('form');
if (form) {
  form.addEventListener('submit', (event) => {
    if (!form.checkValidity()) return;      // let the browser show its messages
    event.preventDefault();                  // demo only: remove to really submit
    alert('Thanks! Your message was validated successfully.');
    form.reset();
  });
}
```

**Skills this project used:** document structure, metadata and SEO, headings, paragraphs, text formatting, links and paths, images with alt and lazy loading, figures, lists, tables, forms with validation, semantic layout, details and summary, progress, accessibility (skip link, landmarks, labels), CSS and JavaScript linking.

## Part 22: Cheat sheet

### Document

| Tag | Purpose |
| --- | --- |
| `<!DOCTYPE html>` | HTML5 document |
| `<html lang>` | Root |
| `<head>` | Metadata |
| `<title>` | Page title |
| `<meta>` | Metadata |
| `<link>` | External resources (CSS, icons) |
| `<style>` | Internal CSS |
| `<script>` | JavaScript |
| `<body>` | Visible content |

### Text

| Tag | Purpose |
| --- | --- |
| `<h1>` to `<h6>` | Headings |
| `<p>` | Paragraph |
| `<br>` | Line break |
| `<hr>` | Thematic break |
| `<strong>` `<em>` | Importance, emphasis |
| `<mark>` `<small>` `<del>` `<ins>` | Highlight, fine print, deleted, inserted |
| `<sub>` `<sup>` | Subscript, superscript |
| `<code>` `<pre>` `<kbd>` | Code, preformatted, keyboard |
| `<blockquote>` `<q>` `<cite>` | Quotes |
| `<abbr>` `<time>` `<address>` | Abbreviation, date, contact |

### Structure

| Tag | Purpose |
| --- | --- |
| `<header>` `<footer>` | Intro, outro |
| `<nav>` | Navigation |
| `<main>` | Main content (one per page) |
| `<section>` `<article>` `<aside>` | Sections, standalone content, side content |
| `<figure>` `<figcaption>` | Illustration and caption |
| `<div>` `<span>` | Generic containers |
| `<details>` `<summary>` | Expandable content |
| `<dialog>` | Modal or dialog |

### Media and links

| Tag | Purpose |
| --- | --- |
| `<a href>` | Link |
| `<img>` | Image |
| `<picture>` `<source>` | Responsive images |
| `<video>` `<audio>` `<track>` | Media and captions |
| `<iframe>` | Embed another page |
| `<svg>` `<canvas>` | Graphics |

### Lists and tables

| Tag | Purpose |
| --- | --- |
| `<ul>` `<ol>` `<li>` | Lists |
| `<dl>` `<dt>` `<dd>` | Description list |
| `<table>` `<caption>` | Table and title |
| `<thead>` `<tbody>` `<tfoot>` | Table sections |
| `<tr>` `<th>` `<td>` | Row, header cell, data cell |

### Forms

| Tag | Purpose |
| --- | --- |
| `<form>` | Form container |
| `<label>` | Field label |
| `<input>` | Many field types |
| `<textarea>` | Multi-line text |
| `<select>` `<option>` `<optgroup>` | Dropdown |
| `<datalist>` | Suggestions |
| `<button>` | Button |
| `<fieldset>` `<legend>` | Group of fields |
| `<progress>` `<meter>` `<output>` | Progress, gauge, result |

### Most common attributes

| Attribute | Used on |
| --- | --- |
| `href` | `<a>`, `<link>` |
| `src` | `<img>`, `<script>`, `<video>`, `<audio>`, `<iframe>` |
| `alt` | `<img>` |
| `id`, `class` | Everything |
| `name`, `value`, `type` | Form controls |
| `for` | `<label>` |
| `required`, `disabled`, `readonly`, `checked` | Form controls |
| `placeholder` | Text inputs |
| `target`, `rel` | `<a>` |
| `width`, `height` | `<img>`, `<video>`, `<iframe>`, `<canvas>` |
| `lang` | `<html>` and any element |
| `aria-*` | Accessibility |
| `data-*` | Custom data |

## Part 23: Common mistakes

| Mistake | Fix |
| --- | --- |
| Missing `<!DOCTYPE html>` | Always first line |
| Missing `lang`, `charset`, `viewport` | Add them in every page |
| More than one `<h1>`, or skipping heading levels | One `<h1>`, then `<h2>`, `<h3>` in order |
| Using headings for size | Style with CSS |
| `<img>` without `alt` | Always write `alt` (empty if decorative) |
| "Click here" links | Descriptive link text |
| Using `<br>` for spacing | Use CSS margin and padding |
| Using `<div>` for everything | Choose semantic elements |
| Clickable `<div>` instead of `<button>` | Use `<button>` or `<a>` |
| Layout with tables | Use CSS Flexbox and Grid |
| Inputs without labels | Add `<label for>` |
| Relying on `placeholder` as a label | Use a visible label |
| Missing `name` on form fields | Add `name`, or nothing is submitted |
| Radio buttons with different names | Give a group the same `name` |
| Duplicate `id` values | IDs must be unique |
| Block element inside inline element (like `<div>` inside `<span>`) | Reorder them |
| Unclosed or badly nested tags | Indent and validate |
| Uppercase filenames, spaces in filenames | Use `lowercase-with-hyphens.html` |
| Absolute local paths (`C:\...`) | Use relative paths |
| Large uncompressed images | Resize, compress, use WebP |
| Inline styles everywhere | External CSS |
| Putting secrets in comments or hidden fields | Never expose secrets in HTML |
| Trusting browser validation only | Validate on the server too |

## Part 24: Practice exercises

Do these in order. Each builds on earlier skills.

1. **Hello page.** Create a page with a title, one `<h1>`, two paragraphs, and a horizontal rule. *(Parts 3 to 5)*
2. **About me.** Write a short biography using headings, bold, italic, a quote, and a list of hobbies. *(Part 5, 8)*
3. **Recipe page.** Title, intro, an image with a caption, an unordered ingredient list, an ordered method list, and a nutrition table. *(Parts 7 to 9)*
4. **Three-page site.** `index.html`, `about.html`, `contact.html`, each with the same navigation using relative links. *(Part 6)*
5. **Photo gallery.** 6 images in `<figure>` elements with captions, lazy loading, and responsive `srcset`. *(Part 7)*
6. **Timetable.** A weekly class schedule table with a caption, header row, header column, and a merged cell. *(Part 9)*
7. **Registration form.** Name, email, password, birthday, gender radios, country dropdown, interests checkboxes, bio textarea, and a required terms checkbox. *(Part 10)*
8. **Survey form.** Use `fieldset`, `legend`, a range slider, a number input, a datalist, and a file upload. *(Part 10)*
9. **Semantic blog post.** `header`, `nav`, `main`, `article`, `section`, `aside`, `footer`, and `<time>`. Check the outline in DevTools. *(Part 11)*
10. **Media page.** Embed a YouTube video, an `<audio>` clip with a transcript, and a video with captions. *(Part 12)*
11. **FAQ page** using `<details>` and `<summary>`, plus a `<dialog>` that opens with a button. *(Part 13)*
12. **SEO and sharing.** Add a title, description, favicon, canonical link, and Open Graph tags to a page. *(Part 14)*
13. **Accessibility audit.** Run Lighthouse on any earlier page, fix every issue, and navigate it using only the keyboard. *(Part 18)*
14. **Validate everything.** Run all your pages through the W3C validator and fix all errors. *(Part 20)*
15. **Capstone.** Build a complete multi-page website (portfolio, small business, or restaurant) with semantic structure, a contact form, optimized images, good metadata, and no validation errors. Style it with CSS (see `README-css.md` or `README-tailwind.md`) and publish it on GitHub Pages, Netlify, or Vercel.

## Part 25: Resources and next steps

| Resource | Use |
| --- | --- |
| [MDN Web Docs: HTML](https://developer.mozilla.org/en-US/docs/Web/HTML) | The best reference and tutorials |
| [web.dev Learn HTML](https://web.dev/learn/html) | Free structured course |
| [HTML Living Standard](https://html.spec.whatwg.org/) | The official specification |
| [W3C Validator](https://validator.w3.org/) | Check your HTML |
| [Can I use](https://caniuse.com/) | Browser support tables |
| [WebAIM](https://webaim.org/) | Accessibility guides and tools |
| [A11y Project Checklist](https://www.a11yproject.com/checklist/) | Practical accessibility checklist |
| [Emmet cheat sheet](https://docs.emmet.io/cheat-sheet/) | Type HTML much faster in VS Code |
| [Google Lighthouse](https://developer.chrome.com/docs/lighthouse) | Audit performance, SEO, and accessibility |
| [freeCodeCamp Responsive Web Design](https://www.freecodecamp.org/learn/2022/responsive-web-design/) | Free hands-on course |

### Emmet shortcuts (type, then press Tab)

| Type | Result |
| --- | --- |
| `!` | Full HTML5 starter page |
| `ul>li*3` | A list with 3 items |
| `a[href=#]` | A link |
| `div.card>h2+p` | A div with class `card` containing a heading and paragraph |
| `nav>ul>li*4>a` | A navigation menu with 4 links |
| `table>tr*3>td*4` | A 3-row, 4-column table |
| `form>input+button` | A form with an input and a button |

### Next steps

1. Learn **CSS** to style your pages: see `README-css.md`.
2. Learn **Tailwind CSS** for faster styling: see `README-tailwind.md`.
3. Learn **JavaScript** to make pages interactive.
4. Learn a framework such as **React**.
5. Learn **backend** basics (Node.js, Express, PostgreSQL) to process forms and store data.
6. Build real projects and publish them on GitHub.

## License

MIT