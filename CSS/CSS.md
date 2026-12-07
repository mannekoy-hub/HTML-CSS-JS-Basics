# CSS: Complete Step-by-Step Guide for Beginners

Learn CSS from zero to building responsive, modern web pages. Every step has a short explanation, a code example, and a result you can try yourself.

## How to use this guide

1. Work through the parts in order. Each one builds on the previous.
2. **Type the examples yourself** instead of copy-pasting. You learn faster.
3. Do the **Try it** challenges. They are the practice that makes it stick.
4. Keep the browser DevTools open (press `F12`) and experiment live.

## Table of contents

1. [What is CSS?](#part-1-what-is-css)
2. [Set up your workspace](#part-2-set-up-your-workspace)
3. [CSS syntax and selectors](#part-3-css-syntax-and-selectors)
4. [The cascade, specificity, and inheritance](#part-4-the-cascade-specificity-and-inheritance)
5. [Units and values](#part-5-units-and-values)
6. [Colors](#part-6-colors)
7. [The box model](#part-7-the-box-model)
8. [Typography](#part-8-typography)
9. [Backgrounds, borders, and shadows](#part-9-backgrounds-borders-and-shadows)
10. [Display and visibility](#part-10-display-and-visibility)
11. [Positioning](#part-11-positioning)
12. [Flexbox](#part-12-flexbox)
13. [CSS Grid](#part-13-css-grid)
14. [Responsive design](#part-14-responsive-design)
15. [Transitions, transforms, and animations](#part-15-transitions-transforms-and-animations)
16. [CSS variables and dark mode](#part-16-css-variables-and-dark-mode)
17. [Pseudo-classes and pseudo-elements](#part-17-pseudo-classes-and-pseudo-elements)
18. [Styling forms and buttons](#part-18-styling-forms-and-buttons)
19. [Modern CSS features](#part-19-modern-css-features)
20. [Accessibility](#part-20-accessibility)
21. [Organizing your CSS](#part-21-organizing-your-css)
22. [Debugging CSS](#part-22-debugging-css)
23. [Final project: a responsive landing page](#part-23-final-project-a-responsive-landing-page)
24. [Cheat sheet](#part-24-cheat-sheet)
25. [Common mistakes](#part-25-common-mistakes)
26. [Practice exercises](#part-26-practice-exercises)
27. [Resources](#part-27-resources)

## Part 1: What is CSS?

**CSS** (Cascading Style Sheets) controls how HTML looks: colors, fonts, spacing, layout, and animation.

| Technology | Role | Analogy for a house |
| --- | --- | --- |
| HTML | Structure and content | Walls, rooms, doors |
| CSS | Presentation and layout | Paint, furniture, decoration |
| JavaScript | Behavior and interactivity | Electricity, plumbing |

Without CSS, a page looks like a plain document. With CSS, the same HTML becomes a designed experience.

### The three ways to add CSS

**1. External stylesheet (best practice)**

`index.html`:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>My First Page</title>
    <link rel="stylesheet" href="styles.css" />
  </head>
  <body>
    <h1>Hello, CSS!</h1>
  </body>
</html>
```

`styles.css`:

```css
h1 {
  color: royalblue;
}
```

**2. Internal stylesheet** (inside `<style>`, fine for demos):

```html
<head>
  <style>
    h1 { color: royalblue; }
  </style>
</head>
```

**3. Inline style** (avoid, hard to maintain and override):

```html
<h1 style="color: royalblue;">Hello</h1>
```

| Method | Use when |
| --- | --- |
| External | Always, for real projects. One file styles many pages and the browser caches it |
| Internal | Quick experiments or single-file demos |
| Inline | Rare dynamic cases, such as a value set by JavaScript |

## Part 2: Set up your workspace

### Tools

| Tool | Purpose |
| --- | --- |
| [VS Code](https://code.visualstudio.com/) | Code editor |
| **Live Server** extension | Auto-refreshes the browser when you save |
| **Prettier** extension | Formats your code consistently |
| Browser DevTools (`F12`) | Inspect and edit CSS live |

### Project folder

```
my-first-site/
├── index.html
└── styles.css
```

### Your first styled page

`index.html`:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Welcome</title>
    <link rel="stylesheet" href="styles.css" />
  </head>
  <body>
    <h1>Welcome to my page</h1>
    <p class="intro">I am learning CSS and it is fun.</p>
  </body>
</html>
```

`styles.css`:

```css
body {
  font-family: Arial, sans-serif;
  background-color: #f4f4f9;
  margin: 0;
  padding: 2rem;
}

h1 {
  color: #2d3748;
}

.intro {
  color: #4a5568;
  font-size: 1.25rem;
}
```

**Try it:** change the background color and the heading color, save, and watch the browser update.

## Part 3: CSS syntax and selectors

### Anatomy of a rule

```css
selector {
  property: value;
  property: value;
}
```

```css
p {
  color: red;        /* property: value; is called a declaration */
  font-size: 18px;
}
```

| Part | Example | Meaning |
| --- | --- | --- |
| Selector | `p` | Which elements to style |
| Property | `color` | What to change |
| Value | `red` | What to change it to |
| Declaration | `color: red;` | One property and value pair |
| Declaration block | `{ ... }` | All declarations for the selector |

### Comments

```css
/* This is a comment. The browser ignores it. */
```

### Basic selectors

```html
<h1>Title</h1>
<p>Plain paragraph</p>
<p class="highlight">Highlighted paragraph</p>
<p id="special">Special paragraph</p>
```

```css
/* Type (element) selector: every <p> */
p { color: black; }

/* Class selector: elements with class="highlight" (reusable) */
.highlight { background-color: yellow; }

/* ID selector: the single element with id="special" (unique) */
#special { font-weight: bold; }

/* Universal selector: everything */
* { box-sizing: border-box; }
```

| Selector | Syntax | Notes |
| --- | --- | --- |
| Type | `p` | Targets all elements of that tag |
| Class | `.name` | Reusable, **preferred for styling** |
| ID | `#name` | Must be unique per page, avoid for styling |
| Universal | `*` | Every element |

### Grouping selectors

```css
h1, h2, h3 {
  font-family: Georgia, serif;
}
```

### Combinators

```html
<nav class="menu">
  <ul>
    <li><a href="#">Home</a></li>
    <li><a href="#">About</a></li>
  </ul>
</nav>
<p>First</p>
<p>Second</p>
<p>Third</p>
```

```css
/* Descendant: any <a> anywhere inside .menu */
.menu a { text-decoration: none; }

/* Child: only direct children */
.menu > ul { list-style: none; }

/* Adjacent sibling: the <p> immediately after an <h2> */
h2 + p { font-weight: bold; }

/* General sibling: all <p> after an <h2> */
h2 ~ p { color: gray; }
```

### Attribute selectors

```css
a[target="_blank"] { color: green; }
input[type="email"] { border: 1px solid blue; }
a[href^="https"] { color: darkgreen; }   /* starts with */
a[href$=".pdf"] { color: crimson; }      /* ends with */
a[href*="shop"] { font-weight: bold; }   /* contains */
```

### Multiple classes

```html
<button class="btn btn-primary">Save</button>
```

```css
.btn { padding: 0.5rem 1rem; border-radius: 6px; }
.btn-primary { background: royalblue; color: white; }
```

An element can have many classes. Combine small reusable classes instead of writing one giant class.

**Try it:** create three paragraphs, give one a class `warning` with a red background, and style only the first paragraph inside a `div` using `div p:first-child`.

## Part 4: The cascade, specificity, and inheritance

When rules conflict, the browser decides the winner using three things, in this order of importance.

### 1. Importance

`!important` beats everything normal. Avoid it. It makes CSS hard to maintain.

### 2. Specificity

A score based on the selector type. More specific wins.

| Selector type | Weight | Example |
| --- | --- | --- |
| Inline style | 1000 | `style="color: red"` |
| ID | 100 | `#header` |
| Class, attribute, pseudo-class | 10 | `.card`, `[type="text"]`, `:hover` |
| Element, pseudo-element | 1 | `p`, `::before` |

```css
p { color: black; }              /* specificity 1 */
.note { color: blue; }           /* specificity 10 */
p.note { color: green; }         /* specificity 11 */
#intro { color: red; }           /* specificity 100 */
```

```html
<p id="intro" class="note">Which color am I?</p>
```

Answer: **red**, because the ID has the highest specificity.

### 3. Source order

If specificity is equal, the **last** rule wins.

```css
p { color: blue; }
p { color: red; }   /* red wins */
```

### Inheritance

Some properties pass from parent to child automatically.

| Inherited | Not inherited |
| --- | --- |
| `color`, `font-family`, `font-size`, `line-height`, `text-align`, `visibility` | `margin`, `padding`, `border`, `background`, `width`, `height` |

```css
body {
  font-family: Arial, sans-serif;   /* every child inherits this */
  color: #333;
}
```

Force or control inheritance:

```css
.child {
  border: inherit;    /* take the parent's value */
  color: initial;     /* reset to the browser default */
  margin: unset;      /* inherit if inheritable, otherwise initial */
}
```

### Practical advice

- Prefer **classes** for styling. Keep specificity low and flat.
- Avoid IDs for styles and avoid `!important`.
- Do not write long selector chains like `body div.container ul li a`.

## Part 5: Units and values

### Absolute and relative units

| Unit | Relative to | Use for |
| --- | --- | --- |
| `px` | Screen pixel | Borders, shadows, fine details |
| `rem` | Root font size (default 16px) | Font sizes, spacing (**recommended**) |
| `em` | The element's own font size | Spacing that scales with the text |
| `%` | Parent's size | Widths, fluid layouts |
| `vw` / `vh` | 1% of viewport width / height | Full-screen sections |
| `dvh` | Dynamic viewport height | Full-height on mobile (handles browser bars) |
| `ch` | Width of the `0` character | Readable text widths, like `max-width: 65ch` |
| `fr` | Share of free space in Grid | Grid columns |

Why `rem`: it respects the user's browser font-size setting, which is better for accessibility.

```css
html { font-size: 100%; }          /* 16px by default, leave it alone */

h1 { font-size: 2.5rem; }          /* 40px */
p { font-size: 1rem; margin-bottom: 1.5rem; }
.container { max-width: 60rem; }
.hero { min-height: 100dvh; }
```

### Math with calc, min, max, clamp

```css
.sidebar { width: calc(100% - 250px); }

.box { width: min(90%, 40rem); }     /* the smaller of the two */
.box2 { width: max(50%, 20rem); }    /* the larger of the two */

/* clamp(minimum, preferred, maximum): fluid, no media queries */
h1 { font-size: clamp(1.75rem, 4vw + 1rem, 3.5rem); }
```

## Part 6: Colors

### Color formats

```css
.demo {
  color: red;                       /* named color */
  color: #ff5733;                   /* hex */
  color: #f53;                      /* short hex */
  color: rgb(255 87 51);            /* red green blue (0 to 255) */
  color: rgb(255 87 51 / 0.5);      /* with 50% transparency */
  color: hsl(11 100% 60%);          /* hue, saturation, lightness */
  color: hsl(11 100% 60% / 0.5);    /* with transparency */
}
```

**HSL is the easiest to reason about:**

| Part | Range | Meaning |
| --- | --- | --- |
| Hue | 0 to 360 | Color wheel: 0 red, 120 green, 240 blue |
| Saturation | 0% to 100% | Gray to vivid |
| Lightness | 0% to 100% | Black to white |

Make a lighter or darker shade by changing only the lightness:

```css
.btn { background: hsl(220 80% 50%); }
.btn:hover { background: hsl(220 80% 40%); }
```

### Where colors are used

```css
.card {
  color: #1a202c;                   /* text */
  background-color: #ffffff;        /* background */
  border: 1px solid #e2e8f0;        /* border */
  box-shadow: 0 2px 8px rgb(0 0 0 / 0.1);
}

a { color: currentColor; }          /* uses the element's current text color */
```

### Contrast

Text must be readable against its background. Aim for a contrast ratio of at least **4.5:1** for normal text (WCAG AA). Check with the DevTools color picker or [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/).

## Part 7: The box model

Every element is a rectangular box made of four layers.

```
┌───────────────────── margin ─────────────────────┐
│  ┌────────────────── border ─────────────────┐   │
│  │  ┌─────────────── padding ────────────┐   │   │
│  │  │  ┌──────────── content ─────────┐  │   │   │
│  │  │  │      text, images, etc.      │  │   │   │
│  │  │  └──────────────────────────────┘  │   │   │
│  │  └────────────────────────────────────┘   │   │
│  └───────────────────────────────────────────┘   │
└──────────────────────────────────────────────────┘
```

| Layer | Purpose | Property |
| --- | --- | --- |
| Content | The actual text or image | `width`, `height` |
| Padding | Space **inside**, between content and border | `padding` |
| Border | The edge line | `border` |
| Margin | Space **outside**, between this and other elements | `margin` |

```css
.box {
  width: 300px;
  padding: 20px;
  border: 2px solid #333;
  margin: 30px;
}
```

### Shorthand

```css
.a { margin: 10px; }                    /* all four sides */
.b { margin: 10px 20px; }               /* vertical | horizontal */
.c { margin: 10px 20px 30px; }          /* top | horizontal | bottom */
.d { margin: 10px 20px 30px 40px; }     /* top | right | bottom | left (clockwise) */

.e { margin-top: 10px; padding-left: 1rem; }   /* single sides */
.f { margin: 0 auto; }                  /* center a block horizontally (needs a width) */
```

### box-sizing (the most important reset)

By default, `width` covers only the content, so padding and border make the box bigger than expected.

```css
/* Default (content-box): total width = 300 + 40 + 4 = 344px */
.box { width: 300px; padding: 20px; border: 2px solid; }

/* border-box: total width stays 300px, padding and border fit inside */
*, *::before, *::after {
  box-sizing: border-box;
}
```

Put the `border-box` rule at the top of every stylesheet. It makes sizing predictable.

### Margin collapse

Vertical margins of adjacent blocks combine into the **larger** one instead of adding.

```css
.a { margin-bottom: 30px; }
.b { margin-top: 20px; }
/* Gap between them is 30px, not 50px */
```

Tip: use one direction consistently (for example only `margin-bottom`), or use `gap` in Flexbox and Grid, which never collapses.

### Overflow

```css
.box {
  height: 100px;
  overflow: hidden;   /* clip extra content */
  /* overflow: scroll;  always show scrollbars */
  /* overflow: auto;    scrollbars only when needed */
}
```

**Try it:** make a card 300px wide with 24px padding, a 1px border, and 16px margin. Open DevTools and hover the element to see the box model diagram.

## Part 8: Typography

```css
body {
  font-family: "Inter", system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
  font-size: 1rem;
  line-height: 1.6;
  color: #2d3748;
}
```

| Property | Example | Notes |
| --- | --- | --- |
| `font-family` | `Georgia, serif` | List fallbacks, ending with a generic family |
| `font-size` | `1.125rem` | Use `rem` |
| `font-weight` | `400`, `700`, `bold` | 100 to 900 |
| `font-style` | `italic` | |
| `line-height` | `1.6` | Unitless, 1.4 to 1.7 is readable for body text |
| `letter-spacing` | `0.05em` | Space between letters |
| `word-spacing` | `0.1em` | Space between words |
| `text-align` | `left`, `center`, `right`, `justify` | |
| `text-transform` | `uppercase`, `capitalize` | |
| `text-decoration` | `underline`, `none` | |
| `text-indent` | `2rem` | |
| `white-space` | `nowrap` | Prevent wrapping |

### Generic font families

| Generic | Looks like |
| --- | --- |
| `serif` | Times New Roman, Georgia |
| `sans-serif` | Arial, Helvetica |
| `monospace` | Courier, Consolas (code) |
| `system-ui` | The operating system's default font |

### Using Google Fonts

In your HTML `<head>`:

```html
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link
  href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap"
  rel="stylesheet"
/>
```

In CSS:

```css
body { font-family: "Inter", sans-serif; }
```

### Truncating long text

```css
/* Single line with an ellipsis */
.title {
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

/* Limit to 3 lines */
.excerpt {
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
```

### Readable line length

Long lines are tiring to read. Keep paragraphs to about 60 to 75 characters:

```css
article p { max-width: 65ch; }
```

### Links

```css
a {
  color: royalblue;
  text-decoration: none;
}
a:hover { text-decoration: underline; }
a:visited { color: purple; }
```

## Part 9: Backgrounds, borders, and shadows

### Backgrounds

```css
.hero {
  background-color: #1a202c;
  background-image: url("hero.jpg");
  background-size: cover;          /* fill the area, crop if needed */
  background-position: center;
  background-repeat: no-repeat;
}

/* Shorthand */
.hero2 { background: #1a202c url("hero.jpg") center / cover no-repeat; }
```

| `background-size` | Effect |
| --- | --- |
| `cover` | Fills the box, may crop |
| `contain` | Whole image visible, may leave gaps |
| `100% auto` | Full width, automatic height |

### Gradients

```css
.linear {
  background: linear-gradient(to right, #667eea, #764ba2);
}

.angled {
  background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
}

.radial {
  background: radial-gradient(circle, #fff 0%, #4a5568 100%);
}

/* Text over an image: darken it for readability */
.overlay {
  background:
    linear-gradient(rgb(0 0 0 / 0.5), rgb(0 0 0 / 0.5)),
    url("hero.jpg") center / cover;
}
```

### Borders

```css
.box {
  border: 2px solid #333;          /* width | style | color */
  border-top: 4px solid crimson;   /* single side */
  border-radius: 8px;              /* rounded corners */
}

.circle { border-radius: 50%; }    /* with equal width and height */
.pill { border-radius: 9999px; }
```

Border styles: `solid`, `dashed`, `dotted`, `double`, `none`.

### Outline

Like a border but takes no space and ignores the box model:

```css
button:focus-visible {
  outline: 3px solid royalblue;
  outline-offset: 2px;
}
```

### Shadows

```css
.card {
  /* x-offset | y-offset | blur | spread | color */
  box-shadow: 0 4px 12px rgb(0 0 0 / 0.15);
}

.layered {
  box-shadow:
    0 1px 2px rgb(0 0 0 / 0.1),
    0 8px 24px rgb(0 0 0 / 0.12);
}

h1 { text-shadow: 2px 2px 4px rgb(0 0 0 / 0.3); }
```

### Opacity and filters

```css
.faded { opacity: 0.5; }                /* affects the whole element and children */
.blur { filter: blur(4px); }
.gray { filter: grayscale(100%); }
.glass { backdrop-filter: blur(10px); background: rgb(255 255 255 / 0.3); }
```

### Images

```css
img {
  max-width: 100%;       /* never overflow the container */
  height: auto;
  display: block;
}

.avatar {
  width: 80px;
  height: 80px;
  border-radius: 50%;
  object-fit: cover;     /* crop to fill without stretching */
}
```

## Part 10: Display and visibility

The `display` property decides how an element behaves in the layout.

| Value | Behavior |
| --- | --- |
| `block` | Starts on a new line, takes full width. `width`, `height`, margin work. (`div`, `p`, `h1`) |
| `inline` | Flows in text, only as wide as content. `width` and `height` are ignored. (`span`, `a`) |
| `inline-block` | Flows inline but accepts width, height, and vertical margin |
| `none` | Removed from the page completely |
| `flex` | Flexbox container (Part 12) |
| `grid` | Grid container (Part 13) |

```css
span.badge {
  display: inline-block;
  padding: 0.25rem 0.75rem;
  background: gold;
  border-radius: 999px;
}

.hidden { display: none; }
```

### display: none vs visibility: hidden vs opacity: 0

| Property | Visible? | Takes up space? | Clickable? |
| --- | --- | --- | --- |
| `display: none` | No | No | No |
| `visibility: hidden` | No | Yes | No |
| `opacity: 0` | No | Yes | Yes |

### Screen-reader-only text

Hide visually but keep it for assistive technology:

```css
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  clip-path: inset(50%);
  white-space: nowrap;
}
```

## Part 11: Positioning

```css
.element { position: relative; top: 10px; left: 20px; }
```

| Value | Behavior |
| --- | --- |
| `static` | Default. Normal flow. `top`, `left`, etc. have no effect |
| `relative` | Normal flow, can be nudged. **Becomes the anchor for absolute children** |
| `absolute` | Removed from flow, positioned relative to the nearest positioned ancestor |
| `fixed` | Stays in place relative to the viewport while scrolling |
| `sticky` | Normal flow until it reaches a scroll threshold, then sticks |

### The absolute + relative pattern

```html
<div class="card">
  <span class="badge">New</span>
  <h3>Product</h3>
</div>
```

```css
.card {
  position: relative;       /* anchor */
  padding: 1.5rem;
  border: 1px solid #ddd;
}

.badge {
  position: absolute;       /* positioned inside .card */
  top: 0.75rem;
  right: 0.75rem;
  background: crimson;
  color: white;
  padding: 0.25rem 0.5rem;
  border-radius: 4px;
}
```

### Sticky header

```css
.header {
  position: sticky;
  top: 0;
  background: white;
  z-index: 100;
}
```

### Fixed button

```css
.chat-button {
  position: fixed;
  bottom: 1.5rem;
  right: 1.5rem;
}
```

### Center anything with absolute

```css
.modal {
  position: fixed;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
}
```

### z-index

Controls stacking order. Higher numbers appear on top. It only works on positioned elements (anything except `static`), and on flex or grid items.

```css
.dropdown { position: absolute; z-index: 10; }
.modal { position: fixed; z-index: 100; }
```

Keep a simple scale (10, 100, 1000) and document it. Avoid `z-index: 99999`.

## Part 12: Flexbox

Flexbox arranges items in **one dimension** (a row or a column). It is the go-to tool for navbars, centering, toolbars, and card rows.

### Step 1: Make a flex container

```html
<div class="row">
  <div class="item">1</div>
  <div class="item">2</div>
  <div class="item">3</div>
</div>
```

```css
.row {
  display: flex;
}
```

The children now sit side by side.

### Step 2: Container properties

| Property | Values | What it does |
| --- | --- | --- |
| `flex-direction` | `row`, `column`, `row-reverse`, `column-reverse` | Main axis direction |
| `justify-content` | `flex-start`, `center`, `flex-end`, `space-between`, `space-around`, `space-evenly` | Alignment along the **main** axis |
| `align-items` | `stretch`, `flex-start`, `center`, `flex-end`, `baseline` | Alignment along the **cross** axis |
| `flex-wrap` | `nowrap`, `wrap` | Allow items to wrap to new lines |
| `gap` | `1rem` | Space between items |
| `align-content` | same as justify | Spacing of wrapped lines |

```css
.row {
  display: flex;
  flex-direction: row;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
}
```

> **Main axis** is the direction of `flex-direction` (horizontal for `row`). **Cross axis** is perpendicular. This is why `justify-content` and `align-items` swap their visual direction in `column` mode.

### Step 3: Item properties

| Property | Meaning |
| --- | --- |
| `flex-grow` | How much extra space the item takes (`0` by default) |
| `flex-shrink` | How much it shrinks when space is tight (`1` by default) |
| `flex-basis` | Starting size before growing or shrinking |
| `flex` | Shorthand: `flex: grow shrink basis` |
| `align-self` | Override `align-items` for one item |
| `order` | Change visual order |

```css
.item { flex: 1; }                /* all items share space equally */
.sidebar { flex: 0 0 250px; }     /* fixed 250px, no grow, no shrink */
.main { flex: 1; }                /* fills the rest */
.special { align-self: flex-end; }
```

### Example 1: perfect centering

```css
.center {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100dvh;
}
```

### Example 2: navigation bar

```html
<header class="navbar">
  <a class="logo" href="#">Brand</a>
  <nav class="links">
    <a href="#">Home</a>
    <a href="#">Shop</a>
    <a href="#">Contact</a>
  </nav>
</header>
```

```css
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 2rem;
  background: #1a202c;
}

.navbar a { color: white; text-decoration: none; }

.links {
  display: flex;
  gap: 1.5rem;
}
```

### Example 3: wrapping card row

```css
.cards {
  display: flex;
  flex-wrap: wrap;
  gap: 1.5rem;
}

.card {
  flex: 1 1 250px;     /* grow, shrink, start at 250px, wrap when too narrow */
}
```

### Example 4: sticky footer

```css
body {
  min-height: 100dvh;
  display: flex;
  flex-direction: column;
}

main { flex: 1; }      /* pushes the footer to the bottom */
```

**Try it:** build a card with an image, title, and a button pinned to the bottom using `flex-direction: column` and `margin-top: auto` on the button.

## Part 13: CSS Grid

Grid arranges items in **two dimensions** (rows and columns together). Use it for page layouts, galleries, and dashboards.

### Step 1: Make a grid

```html
<div class="grid">
  <div>1</div><div>2</div><div>3</div>
  <div>4</div><div>5</div><div>6</div>
</div>
```

```css
.grid {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;    /* three equal columns */
  gap: 1rem;
}
```

### Step 2: Defining columns and rows

```css
.a { grid-template-columns: repeat(3, 1fr); }              /* same as 1fr 1fr 1fr */
.b { grid-template-columns: 250px 1fr; }                   /* sidebar + content */
.c { grid-template-columns: 1fr 2fr 1fr; }                 /* middle twice as wide */
.d { grid-template-rows: auto 1fr auto; }                  /* header, body, footer */
```

`fr` means "fraction of the free space".

### Step 3: Responsive grid with no media queries

```css
.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 1.5rem;
}
```

Columns are at least 220px wide, as many as fit, and they stretch to fill the row. On a phone you get one column, on a desktop four or five. This single rule replaces many media queries.

### Step 4: Placing items

```css
.hero { grid-column: 1 / -1; }          /* span from first to last line (full width) */
.wide { grid-column: span 2; }          /* span two columns */
.tall { grid-row: span 2; }
```

### Step 5: Named areas

```html
<div class="layout">
  <header>Header</header>
  <nav>Nav</nav>
  <main>Main</main>
  <aside>Aside</aside>
  <footer>Footer</footer>
</div>
```

```css
.layout {
  display: grid;
  grid-template-columns: 200px 1fr 200px;
  grid-template-rows: auto 1fr auto;
  grid-template-areas:
    "header header header"
    "nav    main   aside"
    "footer footer footer";
  min-height: 100dvh;
  gap: 1rem;
}

header { grid-area: header; }
nav    { grid-area: nav; }
main   { grid-area: main; }
aside  { grid-area: aside; }
footer { grid-area: footer; }
```

### Alignment in Grid

```css
.grid {
  justify-items: center;     /* horizontal alignment inside cells */
  align-items: center;       /* vertical alignment inside cells */
  place-items: center;       /* shorthand for both */
}
```

### Flexbox or Grid?

| Use Flexbox when | Use Grid when |
| --- | --- |
| Laying out items in **one row or column** | Laying out **rows and columns** together |
| Content decides the size | Layout decides the size |
| Navbars, buttons, toolbars, centering | Page layouts, galleries, dashboards |

They work together. A grid for the page, flexbox inside each card.

## Part 14: Responsive design

Responsive design makes one page work well on phones, tablets, and desktops.

### Step 1: The viewport meta tag (required)

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
```

Without it, phones pretend to be wide desktops and shrink your page.

### Step 2: Mobile-first approach

Write styles for the **smallest screen first**, then add enhancements for larger screens with `min-width`.

```css
/* Base: mobile */
.cards {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1rem;
}

/* Tablet and up */
@media (min-width: 640px) {
  .cards { grid-template-columns: repeat(2, 1fr); }
}

/* Desktop and up */
@media (min-width: 1024px) {
  .cards { grid-template-columns: repeat(3, 1fr); }
}
```

### Common breakpoints

| Name | Min width | Typical device |
| --- | --- | --- |
| Small | 640px | Large phones, landscape |
| Medium | 768px | Tablets |
| Large | 1024px | Laptops |
| X-Large | 1280px | Desktops |

Pick breakpoints where **your content** starts to look bad, not just for specific devices.

### Media query features

```css
@media (min-width: 768px) { }                    /* at least 768px wide */
@media (max-width: 767px) { }                    /* up to 767px wide */
@media (min-width: 600px) and (max-width: 900px) { }
@media (orientation: landscape) { }
@media (prefers-color-scheme: dark) { }          /* user prefers dark mode */
@media (prefers-reduced-motion: reduce) { }      /* user wants less animation */
@media (hover: hover) { }                        /* device has real hover */
@media print { }                                 /* printing */
```

### Responsive navigation example

```html
<nav class="nav">
  <a href="#">Home</a>
  <a href="#">Shop</a>
  <a href="#">Contact</a>
</nav>
```

```css
.nav {
  display: flex;
  flex-direction: column;     /* stacked on mobile */
  gap: 0.5rem;
}

@media (min-width: 768px) {
  .nav {
    flex-direction: row;      /* side by side on larger screens */
    gap: 2rem;
  }
}
```

### Fluid typography and spacing

```css
h1 { font-size: clamp(1.75rem, 5vw, 3.5rem); }
.section { padding: clamp(2rem, 6vw, 6rem) 1rem; }
```

### Responsive images

```css
img { max-width: 100%; height: auto; }
```

```html
<img
  src="photo-800.jpg"
  srcset="photo-400.jpg 400w, photo-800.jpg 800w, photo-1600.jpg 1600w"
  sizes="(min-width: 1024px) 50vw, 100vw"
  alt="A mountain at sunrise"
/>
```

### Container queries

Style a component based on **its container's** width instead of the whole screen. Great for reusable cards.

```css
.card-wrapper {
  container-type: inline-size;
}

.card { display: block; }

@container (min-width: 400px) {
  .card {
    display: flex;
    gap: 1rem;
  }
}
```

### Testing

Use the browser DevTools device toolbar (`Ctrl+Shift+M` or `Cmd+Shift+M`) and also test on a real phone.

## Part 15: Transitions, transforms, and animations

### Transitions: smooth change between two states

```css
.button {
  background: royalblue;
  color: white;
  padding: 0.75rem 1.5rem;
  border-radius: 8px;
  transition: background-color 0.2s ease, transform 0.2s ease;
}

.button:hover {
  background: navy;
  transform: translateY(-2px);
}
```

Syntax: `transition: property duration timing-function delay;`

| Timing function | Feel |
| --- | --- |
| `ease` | Default, slow-fast-slow |
| `linear` | Constant speed |
| `ease-in` | Starts slow |
| `ease-out` | Ends slow (good for entrances) |
| `ease-in-out` | Slow at both ends |

> Avoid `transition: all`. List the exact properties. Animate `transform` and `opacity` for the smoothest performance.

### Transforms

```css
.box {
  transform: translate(20px, 10px);   /* move */
  transform: scale(1.1);              /* resize */
  transform: rotate(45deg);           /* rotate */
  transform: skewX(10deg);
  transform: translateX(10px) rotate(5deg) scale(1.1);   /* combine */
  transform-origin: top left;         /* pivot point */
}
```

### Keyframe animations: multi-step motion

```css
@keyframes fade-in-up {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.card {
  animation: fade-in-up 0.6s ease-out both;
}
```

```css
@keyframes spin {
  to { transform: rotate(360deg); }
}

.spinner {
  width: 40px;
  height: 40px;
  border: 4px solid #e2e8f0;
  border-top-color: royalblue;
  border-radius: 50%;
  animation: spin 1s linear infinite;
}
```

Animation shorthand: `animation: name duration timing-function delay iteration-count direction fill-mode;`

### Respect reduced motion

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

### Smooth scrolling

```css
html { scroll-behavior: smooth; }
```

## Part 16: CSS variables and dark mode

### Custom properties (variables)

Declare once, reuse everywhere, change in one place.

```css
:root {
  --color-primary: #2563eb;
  --color-text: #1f2937;
  --color-bg: #ffffff;
  --radius: 8px;
  --space: 1rem;
}

.button {
  background: var(--color-primary);
  border-radius: var(--radius);
  padding: var(--space);
}

.card {
  color: var(--color-text);
  background: var(--color-bg);
  /* fallback value if the variable is missing */
  border: 1px solid var(--color-border, #e5e7eb);
}
```

Variables can be overridden for part of the page:

```css
.danger-zone {
  --color-primary: #dc2626;     /* buttons inside turn red */
}
```

### Dark mode with variables

```css
:root {
  --bg: #ffffff;
  --text: #111827;
  --card: #f3f4f6;
}

@media (prefers-color-scheme: dark) {
  :root {
    --bg: #0f172a;
    --text: #f1f5f9;
    --card: #1e293b;
  }
}

body {
  background: var(--bg);
  color: var(--text);
}

.card { background: var(--card); }
```

### Manual dark mode toggle

```css
:root {
  color-scheme: light dark;
  --bg: #ffffff;
  --text: #111827;
}

:root[data-theme="dark"] {
  --bg: #0f172a;
  --text: #f1f5f9;
}
```

```html
<button id="toggle">Toggle theme</button>
<script>
  document.getElementById('toggle').addEventListener('click', () => {
    const root = document.documentElement;
    root.dataset.theme = root.dataset.theme === 'dark' ? 'light' : 'dark';
  });
</script>
```

## Part 17: Pseudo-classes and pseudo-elements

### Pseudo-classes (`:`) select an element in a certain state or position

```css
a:hover { color: crimson; }               /* mouse over */
button:active { transform: scale(0.98); } /* being pressed */
input:focus { border-color: royalblue; }  /* has keyboard focus */
input:focus-visible { outline: 3px solid royalblue; }  /* keyboard focus only */
input:disabled { opacity: 0.5; }
input:checked + label { font-weight: bold; }
input:invalid { border-color: crimson; }
input:required { border-left: 3px solid orange; }
input::placeholder { color: #9ca3af; }

li:first-child { font-weight: bold; }
li:last-child { border-bottom: none; }
li:nth-child(odd) { background: #f9fafb; }     /* zebra stripes */
li:nth-child(3n) { color: gray; }              /* every 3rd */
p:not(.special) { opacity: 0.8; }
```

### Pseudo-elements (`::`) style a part of an element or add content

```css
p::first-line { font-weight: bold; }
p::first-letter { font-size: 2rem; }
::selection { background: gold; color: black; }

/* ::before and ::after insert decorative content (content is required) */
.required::after {
  content: " *";
  color: crimson;
}

.quote::before {
  content: "\201C";      /* opening quote */
  font-size: 2rem;
}

/* Decorative underline bar */
h2::after {
  content: "";
  display: block;
  width: 3rem;
  height: 4px;
  background: royalblue;
  margin-top: 0.5rem;
}
```

> Never put meaningful content in `::before` or `::after`. Screen readers may skip it.

### Animated underline link

```css
.link {
  position: relative;
  text-decoration: none;
}

.link::after {
  content: "";
  position: absolute;
  left: 0;
  bottom: -2px;
  width: 100%;
  height: 2px;
  background: currentColor;
  transform: scaleX(0);
  transform-origin: left;
  transition: transform 0.25s ease;
}

.link:hover::after { transform: scaleX(1); }
```

## Part 18: Styling forms and buttons

```html
<form class="form">
  <label for="email">Email</label>
  <input id="email" type="email" placeholder="you@example.com" required />

  <label for="msg">Message</label>
  <textarea id="msg" rows="4"></textarea>

  <label class="check">
    <input type="checkbox" /> Subscribe to updates
  </label>

  <button type="submit">Send</button>
</form>
```

```css
.form {
  display: grid;
  gap: 0.75rem;
  max-width: 28rem;
}

.form label { font-weight: 600; }

input[type="email"],
input[type="text"],
textarea {
  width: 100%;
  padding: 0.65rem 0.85rem;
  font: inherit;                    /* inputs do not inherit fonts by default */
  border: 1px solid #cbd5e1;
  border-radius: 8px;
  background: white;
  transition: border-color 0.15s, box-shadow 0.15s;
}

input:focus-visible,
textarea:focus-visible {
  outline: none;
  border-color: #2563eb;
  box-shadow: 0 0 0 3px rgb(37 99 235 / 0.25);
}

input:invalid:not(:placeholder-shown) { border-color: #dc2626; }

.check { display: flex; align-items: center; gap: 0.5rem; }
input[type="checkbox"] { accent-color: #2563eb; }

button {
  padding: 0.7rem 1.25rem;
  font: inherit;
  font-weight: 600;
  color: white;
  background: #2563eb;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: background-color 0.15s, transform 0.1s;
}

button:hover { background: #1d4ed8; }
button:active { transform: scale(0.98); }
button:disabled { opacity: 0.5; cursor: not-allowed; }
button:focus-visible { outline: 3px solid #93c5fd; outline-offset: 2px; }
```

## Part 19: Modern CSS features

### CSS nesting

```css
.card {
  padding: 1rem;
  border-radius: 8px;

  & h3 { margin: 0; }

  &:hover { box-shadow: 0 8px 24px rgb(0 0 0 / 0.12); }

  @media (min-width: 768px) {
    padding: 2rem;
  }
}
```

### `:is()`, `:where()`, and `:has()`

```css
/* :is() shortens repeated selectors */
:is(h1, h2, h3):hover { color: royalblue; }

/* :where() is the same but with zero specificity, easy to override */
:where(ul, ol) { padding-left: 1.25rem; }

/* :has() is a "parent selector" */
.card:has(img) { padding: 0; }                    /* card that contains an image */
label:has(input:checked) { background: #dbeafe; } /* label whose checkbox is checked */
form:has(:invalid) button { opacity: 0.5; }
```

### aspect-ratio

```css
.video { aspect-ratio: 16 / 9; width: 100%; }
.square { aspect-ratio: 1; }
```

### Logical properties (work for any writing direction)

```css
.box {
  margin-inline: auto;        /* left and right */
  padding-block: 2rem;        /* top and bottom */
  border-inline-start: 4px solid royalblue;
}
```

### Scroll snap

```css
.carousel {
  display: flex;
  overflow-x: auto;
  scroll-snap-type: x mandatory;
  gap: 1rem;
}

.carousel > * {
  flex: 0 0 80%;
  scroll-snap-align: center;
}
```

### color-mix and relative colors

```css
.btn { background: color-mix(in srgb, royalblue, black 20%); }
```

### Cascade layers

Control which group of styles wins, regardless of specificity.

```css
@layer reset, base, components, utilities;

@layer base {
  body { font-family: system-ui; }
}

@layer components {
  .button { padding: 0.5rem 1rem; }
}

@layer utilities {
  .hidden { display: none; }       /* always beats components */
}
```

### Other handy properties

```css
.text { text-wrap: balance; }                 /* nicer heading line breaks */
.box { accent-color: royalblue; }             /* tint native checkboxes and radios */
.scroll { overscroll-behavior: contain; }
.sticky-note { inset: 0; }                    /* shorthand for top/right/bottom/left: 0 */
.icon { width: 1.5rem; height: 1.5rem; }
```

> Check browser support for newer features on [caniuse.com](https://caniuse.com/) before relying on them in production.

## Part 20: Accessibility

Good CSS makes pages usable for everyone.

| Practice | Why | Example |
| --- | --- | --- |
| Sufficient color contrast | Readable for low vision | 4.5:1 for body text |
| Never remove focus outlines without a replacement | Keyboard users need to see where they are | Use `:focus-visible` styling |
| Do not rely on color alone | Color-blind users | Add icons, text, or underlines to links and errors |
| Use `rem` for text | Respects user font settings | `font-size: 1rem` |
| Respect reduced motion | Prevents discomfort | `prefers-reduced-motion` query |
| Large click targets | Easier on touch screens | At least 44 by 44px |
| Do not hide content with `display: none` if screen readers need it | | Use `.sr-only` |
| Keep line length and spacing comfortable | Readability | `max-width: 65ch`, `line-height: 1.6` |

```css
/* Bad: removes the focus indicator */
button:focus { outline: none; }

/* Good: a clear, custom focus indicator */
button:focus-visible {
  outline: 3px solid #2563eb;
  outline-offset: 2px;
}

/* Links should be distinguishable without color alone */
a { text-decoration: underline; text-underline-offset: 0.2em; }
```

## Part 21: Organizing your CSS

### A simple reset

```css
*, *::before, *::after {
  box-sizing: border-box;
}

* { margin: 0; }

html { -webkit-text-size-adjust: 100%; }

body {
  line-height: 1.6;
  -webkit-font-smoothing: antialiased;
}

img, picture, video, canvas, svg {
  display: block;
  max-width: 100%;
}

input, button, textarea, select { font: inherit; }

p, h1, h2, h3, h4, h5, h6 { overflow-wrap: break-word; }
```

### Suggested file order

```css
/* 1. Variables */
:root { }

/* 2. Reset and base elements */
*, *::before, *::after { }
body { }
h1, h2, h3 { }
a { }

/* 3. Layout */
.container { }
.grid { }

/* 4. Components */
.navbar { }
.card { }
.button { }

/* 5. Utilities */
.sr-only { }
.text-center { }

/* 6. Responsive (or place media queries next to each component) */
```

### Folder structure for bigger projects

```
css/
├── base/
│   ├── reset.css
│   └── typography.css
├── layout/
│   └── grid.css
├── components/
│   ├── button.css
│   ├── card.css
│   └── navbar.css
├── utilities.css
└── main.css          /* @import the others */
```

### Naming with BEM (Block, Element, Modifier)

```css
.card { }                  /* block: standalone component */
.card__title { }           /* element: part of the block */
.card__image { }
.card--featured { }        /* modifier: variation */
```

```html
<article class="card card--featured">
  <img class="card__image" src="a.jpg" alt="" />
  <h3 class="card__title">Title</h3>
</article>
```

### Best practices

- Use classes, keep specificity low and flat.
- Use variables for colors, spacing, and radii.
- Style mobile first.
- Avoid `!important` and deep nesting.
- Name by purpose (`.alert`), not appearance (`.red-box`).
- Remove unused CSS.
- Keep one source of truth per design value.

## Part 22: Debugging CSS

### DevTools workflow

1. Right-click the element and choose **Inspect**.
2. In the **Styles** panel, see which rules apply. Struck-through rules were overridden.
3. Click values to edit them live. Toggle checkboxes to disable declarations.
4. Hover the element in the **Computed** tab to see the box model.
5. Use the **device toolbar** to test sizes.
6. Copy working changes back into your file.

### Quick debug tricks

```css
/* Show every element's boundaries */
* { outline: 1px solid red; }
```

### Checklist when "my CSS isn't working"

| Problem | Check |
| --- | --- |
| Nothing changes | Is the stylesheet linked? Right path? Hard refresh with `Ctrl+Shift+R` |
| Rule ignored | Typo in the property or value? Missing semicolon on the previous line? |
| Another rule wins | Check specificity and source order in DevTools |
| Class not applied | Selector `.card` needs `class="card"` (no dot in HTML) |
| `width` has no effect | Element may be `display: inline`. Use `block` or `inline-block` |
| `z-index` has no effect | Element needs a `position` other than `static` |
| `margin: auto` does not center | Needs a `width` and `display: block` |
| Items will not center | Is `display: flex` on the **parent**? |
| Page wide on mobile | Missing the viewport meta tag |
| Page scrolls sideways | Something is wider than the viewport. Use the red-outline trick |

## Part 23: Final project: a responsive landing page

Put everything together. Create two files.

`index.html`:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Brightly | Landing Page</title>
    <link rel="stylesheet" href="styles.css" />
  </head>
  <body>
    <header class="header">
      <div class="container header__inner">
        <a href="#" class="logo">Brightly</a>
        <nav class="nav" aria-label="Main">
          <a href="#features">Features</a>
          <a href="#pricing">Pricing</a>
          <a href="#contact" class="btn btn--small">Get started</a>
        </nav>
      </div>
    </header>

    <main>
      <section class="hero">
        <div class="container">
          <h1>Build beautiful websites <span class="accent">faster</span></h1>
          <p class="hero__text">
            Learn CSS step by step and ship pages that look great on every device.
          </p>
          <div class="hero__actions">
            <a href="#features" class="btn">Explore features</a>
            <a href="#pricing" class="btn btn--outline">See pricing</a>
          </div>
        </div>
      </section>

      <section id="features" class="section">
        <div class="container">
          <h2 class="section__title">Features</h2>
          <div class="cards">
            <article class="card">
              <h3>Responsive</h3>
              <p>Layouts that adapt from phones to large desktops automatically.</p>
            </article>
            <article class="card">
              <h3>Accessible</h3>
              <p>Readable colors, visible focus states, and respect for user settings.</p>
            </article>
            <article class="card">
              <h3>Fast</h3>
              <p>Lightweight CSS with no framework required and smooth animations.</p>
            </article>
          </div>
        </div>
      </section>

      <section id="pricing" class="section section--alt">
        <div class="container">
          <h2 class="section__title">Pricing</h2>
          <div class="cards">
            <article class="card">
              <h3>Free</h3>
              <p class="price">$0</p>
              <a href="#contact" class="btn btn--outline">Choose</a>
            </article>
            <article class="card card--featured">
              <h3>Pro</h3>
              <p class="price">$12</p>
              <a href="#contact" class="btn">Choose</a>
            </article>
            <article class="card">
              <h3>Team</h3>
              <p class="price">$29</p>
              <a href="#contact" class="btn btn--outline">Choose</a>
            </article>
          </div>
        </div>
      </section>

      <section id="contact" class="section">
        <div class="container">
          <h2 class="section__title">Contact</h2>
          <form class="form">
            <label for="email">Email</label>
            <input id="email" type="email" placeholder="you@example.com" required />
            <label for="msg">Message</label>
            <textarea id="msg" rows="4"></textarea>
            <button type="submit" class="btn">Send</button>
          </form>
        </div>
      </section>
    </main>

    <footer class="footer">
      <div class="container">
        <p>&copy; 2026 Brightly. All rights reserved.</p>
      </div>
    </footer>
  </body>
</html>
```

`styles.css`:

```css
/* ========== 1. Variables ========== */
:root {
  --primary: #2563eb;
  --primary-dark: #1d4ed8;
  --text: #1f2937;
  --muted: #6b7280;
  --bg: #ffffff;
  --bg-alt: #f3f4f6;
  --card: #ffffff;
  --border: #e5e7eb;
  --radius: 12px;
  --shadow: 0 4px 16px rgb(0 0 0 / 0.08);
}

@media (prefers-color-scheme: dark) {
  :root {
    --text: #f1f5f9;
    --muted: #94a3b8;
    --bg: #0f172a;
    --bg-alt: #111c33;
    --card: #1e293b;
    --border: #334155;
    --shadow: 0 4px 16px rgb(0 0 0 / 0.4);
  }
}

/* ========== 2. Reset and base ========== */
*, *::before, *::after { box-sizing: border-box; }
* { margin: 0; }
html { scroll-behavior: smooth; }

body {
  font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
  line-height: 1.6;
  color: var(--text);
  background: var(--bg);
}

img { max-width: 100%; display: block; }
input, button, textarea { font: inherit; }
a { color: inherit; }

h1, h2, h3 { line-height: 1.2; text-wrap: balance; }

/* ========== 3. Layout ========== */
.container {
  width: min(100% - 2rem, 70rem);
  margin-inline: auto;
}

.section { padding-block: clamp(3rem, 8vw, 6rem); }
.section--alt { background: var(--bg-alt); }
.section__title {
  font-size: clamp(1.75rem, 4vw, 2.5rem);
  margin-bottom: 2rem;
  text-align: center;
}

/* ========== 4. Components ========== */

/* Header and nav */
.header {
  position: sticky;
  top: 0;
  z-index: 100;
  background: color-mix(in srgb, var(--bg) 85%, transparent);
  backdrop-filter: blur(8px);
  border-bottom: 1px solid var(--border);
}

.header__inner {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-block: 1rem;
}

.logo { font-weight: 800; font-size: 1.25rem; text-decoration: none; }

.nav { display: flex; align-items: center; gap: 1.25rem; }
.nav a { text-decoration: none; }
.nav a:not(.btn):hover { color: var(--primary); }

/* Buttons */
.btn {
  display: inline-block;
  padding: 0.7rem 1.4rem;
  font-weight: 600;
  text-decoration: none;
  color: white;
  background: var(--primary);
  border: 2px solid var(--primary);
  border-radius: 999px;
  cursor: pointer;
  transition: background-color 0.2s, transform 0.15s;
}
.btn:hover { background: var(--primary-dark); border-color: var(--primary-dark); transform: translateY(-2px); }
.btn:focus-visible { outline: 3px solid #93c5fd; outline-offset: 2px; }

.btn--outline { background: transparent; color: var(--primary); }
.btn--outline:hover { color: white; }

.btn--small { padding: 0.45rem 1rem; font-size: 0.9rem; }

/* Hero */
.hero {
  padding-block: clamp(4rem, 12vw, 9rem);
  text-align: center;
  background: linear-gradient(135deg, rgb(37 99 235 / 0.12), rgb(168 85 247 / 0.12));
}

.hero h1 { font-size: clamp(2.25rem, 6vw, 4rem); }
.accent { color: var(--primary); }
.hero__text {
  max-width: 40rem;
  margin: 1.25rem auto 2rem;
  color: var(--muted);
  font-size: 1.125rem;
}
.hero__actions { display: flex; justify-content: center; flex-wrap: wrap; gap: 1rem; }

/* Cards */
.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(16rem, 1fr));
  gap: 1.5rem;
}

.card {
  padding: 1.75rem;
  background: var(--card);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  box-shadow: var(--shadow);
  transition: transform 0.2s, box-shadow 0.2s;
}
.card:hover { transform: translateY(-4px); }
.card h3 { margin-bottom: 0.5rem; }
.card p { color: var(--muted); }

.card--featured { border-color: var(--primary); outline: 2px solid var(--primary); }

.price { font-size: 2.5rem; font-weight: 800; color: var(--text) !important; margin-bottom: 1rem; }

/* Form */
.form {
  display: grid;
  gap: 0.75rem;
  max-width: 30rem;
  margin-inline: auto;
}
.form label { font-weight: 600; }
.form input, .form textarea {
  padding: 0.7rem 0.9rem;
  color: var(--text);
  background: var(--card);
  border: 1px solid var(--border);
  border-radius: 8px;
}
.form input:focus-visible, .form textarea:focus-visible {
  outline: none;
  border-color: var(--primary);
  box-shadow: 0 0 0 3px rgb(37 99 235 / 0.3);
}

/* Footer */
.footer {
  padding-block: 2rem;
  text-align: center;
  color: var(--muted);
  border-top: 1px solid var(--border);
}

/* ========== 5. Responsive ========== */
@media (max-width: 40rem) {
  .nav a:not(.btn) { display: none; }   /* simple mobile nav */
}

/* ========== 6. Accessibility ========== */
@media (prefers-reduced-motion: reduce) {
  html { scroll-behavior: auto; }
  *, *::before, *::after { transition: none !important; animation: none !important; }
}
```

Open `index.html` with Live Server. Resize the window, switch your operating system to dark mode, and tab through the links to see the focus styles.

**Skills this project used:** variables, reset, box model, typography, Flexbox navbar, Grid cards with `auto-fit`, pseudo-classes, transitions, responsive units with `clamp()`, dark mode, and accessibility.

## Part 24: Cheat sheet

### Most-used properties

| Goal | CSS |
| --- | --- |
| Text color | `color: #333;` |
| Background | `background: #f4f4f4;` |
| Font | `font: 400 1rem/1.6 system-ui, sans-serif;` |
| Center text | `text-align: center;` |
| Center a block | `margin-inline: auto; max-width: 60rem;` |
| Center with Flexbox | `display: flex; justify-content: center; align-items: center;` |
| Space between children | `display: flex; gap: 1rem;` |
| Equal columns | `display: grid; grid-template-columns: repeat(3, 1fr);` |
| Responsive columns | `grid-template-columns: repeat(auto-fit, minmax(15rem, 1fr));` |
| Rounded corners | `border-radius: 8px;` |
| Circle | `border-radius: 50%;` |
| Shadow | `box-shadow: 0 4px 12px rgb(0 0 0 / 0.15);` |
| Hide | `display: none;` |
| Smooth hover | `transition: background-color 0.2s;` |
| Stick to top | `position: sticky; top: 0;` |
| Full-height section | `min-height: 100dvh;` |
| Image fills box | `width: 100%; height: 100%; object-fit: cover;` |
| Truncate text | `white-space: nowrap; overflow: hidden; text-overflow: ellipsis;` |
| Fluid font | `font-size: clamp(1rem, 2vw + 0.5rem, 2rem);` |

### Selector quick reference

| Selector | Matches |
| --- | --- |
| `p` | All paragraphs |
| `.card` | Elements with class `card` |
| `#hero` | Element with id `hero` |
| `div p` | Paragraphs anywhere inside a div |
| `div > p` | Paragraphs that are direct children of a div |
| `h2 + p` | Paragraph right after an h2 |
| `a:hover` | Link under the mouse |
| `li:nth-child(2n)` | Every even list item |
| `input[type="text"]` | Text inputs |
| `p::first-letter` | First letter of a paragraph |
| `.card:has(img)` | Cards containing an image |

## Part 25: Common mistakes

| Mistake | Fix |
| --- | --- |
| Forgetting `box-sizing: border-box` | Add the universal reset at the top |
| Using `px` for everything | Use `rem` for text and spacing, `%`, `fr`, `clamp()` for layout |
| Overusing `!important` | Lower selector specificity, reorder rules |
| Styling with IDs | Use classes |
| Fixed `width` and `height` everywhere | Use `max-width`, `min-height`, and let content flow |
| Removing focus outlines | Replace with a visible `:focus-visible` style |
| Using `transition: all` | Name the specific properties |
| Many nested selectors | Keep selectors short and flat |
| Setting `height: 100vh` on mobile | Use `min-height: 100dvh` |
| Forgetting the viewport meta tag | Add it to every page |
| Using `margin` for spacing in flex or grid | Use `gap` |
| Copy-pasting colors everywhere | Use CSS variables |
| Designing desktop first | Start mobile, add `min-width` queries |

## Part 26: Practice exercises

Do these in order. Each one uses skills from earlier parts.

1. **Business card.** Make a 350px wide card with a name, title, and email. Add padding, a border, rounded corners, and a shadow. *(Parts 7, 9)*
2. **Style a blog post.** Set typography for headings, paragraphs, links, and a blockquote with a left border. Limit line length to 65ch. *(Parts 6, 8)*
3. **Center a login box** both horizontally and vertically using Flexbox. *(Part 12)*
4. **Navigation bar.** Logo on the left, links on the right, hover underline animation. *(Parts 12, 15, 17)*
5. **Product grid.** 8 product cards in a responsive Grid using `auto-fit` and `minmax`. Add a hover lift effect. *(Parts 13, 15)*
6. **Holy grail layout.** Header, sidebar, main, aside, and footer using `grid-template-areas`, stacking on mobile. *(Parts 13, 14)*
7. **Pricing table** with a highlighted featured plan. *(Parts 9, 13)*
8. **Contact form** with focus, invalid, and disabled states. *(Part 18)*
9. **Dark mode** for any earlier project using CSS variables and `prefers-color-scheme`. *(Part 16)*
10. **Loading spinner and a fade-in animation** for cards, with a reduced-motion fallback. *(Part 15)*
11. **Rebuild a website you like** (a simple section of it) from a screenshot. *(everything)*
12. **Challenge:** build a full portfolio site with a hero, projects grid, about section, and contact form, fully responsive and accessible.

## Part 27: Resources

| Resource | Use |
| --- | --- |
| [MDN Web Docs: CSS](https://developer.mozilla.org/en-US/docs/Web/CSS) | The best reference and tutorials |
| [web.dev Learn CSS](https://web.dev/learn/css) | Free structured course |
| [CSS-Tricks Flexbox guide](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) | Visual Flexbox reference |
| [CSS-Tricks Grid guide](https://css-tricks.com/snippets/css/complete-guide-grid/) | Visual Grid reference |
| [Flexbox Froggy](https://flexboxfroggy.com/) | Game to learn Flexbox |
| [Grid Garden](https://cssgridgarden.com/) | Game to learn Grid |
| [CSS Diner](https://flukeout.github.io/) | Game to learn selectors |
| [Can I use](https://caniuse.com/) | Browser support tables |
| [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/) | Check color accessibility |
| [Coolors](https://coolors.co/) | Color palette generator |
| [Google Fonts](https://fonts.google.com/) | Free fonts |

### Next steps

1. Learn **JavaScript** to make your pages interactive.
2. Learn **Tailwind CSS** (see `README-tailwind.md`) for faster styling with utility classes.
3. Learn a component framework such as **React**.
4. Build real projects and put them on GitHub.

## License

MIT