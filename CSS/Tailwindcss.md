# Tailwind CSS: Complete Step-by-Step Guide for Beginners

Learn Tailwind CSS from zero to building responsive, dark-mode-ready interfaces. Every step has an explanation, a code example, and a challenge.

> **This guide targets Tailwind CSS v4**, the current major version. Section 24 lists differences from v3 in case your project uses it. If you are new to CSS itself, read `README-css.md` first. Tailwind is much easier once you know what the underlying CSS does.

## How to use this guide

1. Follow the parts in order, especially setup (Part 3).
2. Type the examples yourself and change values to see what happens.
3. Keep the [Tailwind docs](https://tailwindcss.com/docs) open. Search any class there.
4. Install the IntelliSense extension (Part 3) so your editor autocompletes class names.

## Table of contents

1. [What is Tailwind CSS?](#part-1-what-is-tailwind-css)
2. [Prerequisites](#part-2-prerequisites)
3. [Installation](#part-3-installation)
4. [Your first Tailwind page](#part-4-your-first-tailwind-page)
5. [Core concepts](#part-5-core-concepts)
6. [Spacing and sizing](#part-6-spacing-and-sizing)
7. [Typography](#part-7-typography)
8. [Colors and opacity](#part-8-colors-and-opacity)
9. [Backgrounds, borders, shadows, and rings](#part-9-backgrounds-borders-shadows-and-rings)
10. [Layout: display, position, overflow](#part-10-layout-display-position-overflow)
11. [Flexbox](#part-11-flexbox)
12. [Grid](#part-12-grid)
13. [Responsive design](#part-13-responsive-design)
14. [States and variants](#part-14-states-and-variants)
15. [Dark mode](#part-15-dark-mode)
16. [Transitions, transforms, and animations](#part-16-transitions-transforms-and-animations)
17. [Arbitrary values, negatives, and important](#part-17-arbitrary-values-negatives-and-important)
18. [Customizing Tailwind](#part-18-customizing-tailwind)
19. [Reusing styles](#part-19-reusing-styles)
20. [Component examples](#part-20-component-examples)
21. [Final project: landing page](#part-21-final-project-landing-page)
22. [Tailwind with React and Expo](#part-22-tailwind-with-react-and-expo)
23. [How Tailwind works and performance](#part-23-how-tailwind-works-and-performance)
24. [Version 3 versus version 4](#part-24-version-3-versus-version-4)
25. [CSS to Tailwind cheat sheet](#part-25-css-to-tailwind-cheat-sheet)
26. [Best practices and common mistakes](#part-26-best-practices-and-common-mistakes)
27. [Troubleshooting](#part-27-troubleshooting)
28. [Practice exercises](#part-28-practice-exercises)
29. [Resources](#part-29-resources)

## Part 1: What is Tailwind CSS?

**Tailwind CSS** is a **utility-first** CSS framework. Instead of writing CSS in a separate file, you style elements by combining small, single-purpose classes directly in your HTML.

### Same button, two approaches

**Traditional CSS**

```html
<button class="btn">Save</button>
```

```css
.btn {
  padding: 0.5rem 1rem;
  background-color: #2563eb;
  color: white;
  font-weight: 600;
  border-radius: 0.5rem;
}
.btn:hover {
  background-color: #1d4ed8;
}
```

**Tailwind CSS**

```html
<button class="rounded-lg bg-blue-600 px-4 py-2 font-semibold text-white hover:bg-blue-700">
  Save
</button>
```

### Why people use it

| Benefit | Explanation |
| --- | --- |
| Fast to build | No switching between HTML and CSS files, no inventing class names |
| Consistent design | Spacing, colors, and sizes come from a fixed scale |
| Small final CSS | Only the classes you actually use are generated |
| Responsive and states built in | `md:`, `hover:`, `dark:` prefixes |
| Safe to change | Editing one element never accidentally breaks another |
| Great with components | Works naturally with React, Vue, and similar tools |

### Honest trade-offs

| Downside | How to cope |
| --- | --- |
| Long class lists | Extract components (Part 19), use editor tools, sort classes with Prettier |
| Learning the class names | Use IntelliSense and the docs search, the names become familiar within days |
| Looks messy at first | Most people stop minding after a week |
| Need CSS knowledge | Tailwind classes map directly to CSS properties, so learn CSS basics too |

### Tailwind vs Bootstrap

| | Tailwind | Bootstrap |
| --- | --- | --- |
| Approach | Low-level utilities, you design | Pre-built components, you customize |
| Look | Unique, no default "Tailwind look" | Recognizable default look |
| Flexibility | Very high | Medium |
| Speed to a working prototype | Fast once learned | Very fast with defaults |

## Part 2: Prerequisites

You should know:

- Basic **HTML** (tags, attributes, classes)
- Basic **CSS** concepts: box model, flexbox, grid, media queries (see `README-css.md`)
- How to use a terminal and install **Node.js** (LTS)

Check Node:

```bash
node -v
npm -v
```

## Part 3: Installation

Pick the setup that matches how you work.

### Option A: Try it instantly with the Play CDN (no install)

Best for learning and quick experiments. **Do not use it in production.**

Create `index.html`:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Tailwind Play</title>
    <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
  </head>
  <body>
    <h1 class="text-3xl font-bold text-blue-600 underline">Hello Tailwind!</h1>
  </body>
</html>
```

Open it in the browser. Done.

### Option B: Vite + React (recommended for real projects)

```bash
npm create vite@latest my-app -- --template react-ts
cd my-app
npm install
npm install tailwindcss @tailwindcss/vite
```

Add the plugin to `vite.config.ts`:

```ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import tailwindcss from '@tailwindcss/vite';

export default defineConfig({
  plugins: [react(), tailwindcss()],
});
```

Replace everything in `src/index.css` with:

```css
@import "tailwindcss";
```

Make sure `src/main.tsx` imports it:

```tsx
import './index.css';
```

Run:

```bash
npm run dev
```

### Option C: Vite without React (plain HTML, CSS, JS)

```bash
npm create vite@latest my-site -- --template vanilla
cd my-site
npm install
npm install tailwindcss @tailwindcss/vite
```

Create `vite.config.js`:

```js
import { defineConfig } from 'vite';
import tailwindcss from '@tailwindcss/vite';

export default defineConfig({
  plugins: [tailwindcss()],
});
```

Put `@import "tailwindcss";` at the top of your CSS file, import it from `main.js`, then use classes in `index.html`.

### Option D: Tailwind CLI (no bundler)

```bash
mkdir my-site && cd my-site
npm init -y
npm install tailwindcss @tailwindcss/cli
```

Create `src/input.css`:

```css
@import "tailwindcss";
```

Build and watch:

```bash
npx @tailwindcss/cli -i ./src/input.css -o ./dist/output.css --watch
```

Link the output in your HTML:

```html
<link href="./dist/output.css" rel="stylesheet" />
```

### Option E: Other frameworks

Tailwind has official guides for Next.js, Nuxt, SvelteKit, Laravel, Angular, Astro, and more. A PostCSS plugin (`@tailwindcss/postcss`) is available for setups that use PostCSS. See [tailwindcss.com/docs/installation](https://tailwindcss.com/docs/installation).

### Editor setup (strongly recommended)

| Tool | Purpose |
| --- | --- |
| **Tailwind CSS IntelliSense** (VS Code extension) | Autocomplete, hover previews of the CSS behind each class, linting |
| **Prettier + `prettier-plugin-tailwindcss`** | Automatically sorts classes in a consistent order |

```bash
npm install --save-dev prettier prettier-plugin-tailwindcss
```

`.prettierrc`:

```json
{
  "plugins": ["prettier-plugin-tailwindcss"]
}
```

## Part 4: Your first Tailwind page

Replace your page content with this card:

```html
<div class="flex min-h-screen items-center justify-center bg-slate-100">
  <div class="max-w-sm rounded-2xl bg-white p-6 shadow-lg">
    <h2 class="text-2xl font-bold text-slate-900">Hello, Tailwind</h2>
    <p class="mt-2 text-slate-600">
      This card is styled entirely with utility classes. No CSS file needed.
    </p>
    <button class="mt-4 rounded-lg bg-blue-600 px-4 py-2 font-semibold text-white hover:bg-blue-700">
      Get started
    </button>
  </div>
</div>
```

### Read it class by class

| Class | CSS it generates | Meaning |
| --- | --- | --- |
| `flex` | `display: flex` | Flex container |
| `min-h-screen` | `min-height: 100vh` | At least full screen height |
| `items-center` | `align-items: center` | Center vertically |
| `justify-center` | `justify-content: center` | Center horizontally |
| `bg-slate-100` | `background-color: (light gray)` | Background color |
| `max-w-sm` | `max-width: 24rem` | Limit the width |
| `rounded-2xl` | `border-radius: 1rem` | Rounded corners |
| `p-6` | `padding: 1.5rem` | Padding on all sides |
| `shadow-lg` | `box-shadow: (large)` | Drop shadow |
| `text-2xl` | `font-size: 1.5rem` + line height | Text size |
| `font-bold` | `font-weight: 700` | Bold |
| `mt-2` | `margin-top: 0.5rem` | Top margin |
| `hover:bg-blue-700` | `:hover { background... }` | Color on hover |

**Try it:** change `bg-blue-600` to `bg-emerald-600`, `rounded-2xl` to `rounded-none`, and `max-w-sm` to `max-w-md`.

## Part 5: Core concepts

### 1. Utility classes: one class, one job

Each class does one small thing. You combine them to build a design.

```html
<p class="text-lg font-semibold text-gray-800">...</p>
```

### 2. Consistent scale

Values come from a design scale, not random numbers. This keeps your UI consistent.

### 3. Class naming pattern

```
{variant}:{utility}-{value}
```

Examples:

| Class | Variant | Utility | Value |
| --- | --- | --- | --- |
| `bg-blue-600` | none | `bg` | `blue-600` |
| `hover:bg-blue-700` | `hover` | `bg` | `blue-700` |
| `md:text-xl` | `md` (screen 768px+) | `text` | `xl` |
| `dark:bg-slate-900` | `dark` | `bg` | `slate-900` |
| `md:hover:bg-red-500` | `md` and `hover` | `bg` | `red-500` |

### 4. Mobile-first

Unprefixed classes apply to **all** screen sizes. Prefixes like `md:` apply from that size **upward**.

```html
<!-- text-sm on phones, text-lg from 768px up -->
<p class="text-sm md:text-lg">Responsive text</p>
```

### 5. Variants (states)

Add a prefix to apply a class only in a certain condition: `hover:`, `focus:`, `disabled:`, `dark:`, `md:`, `first:`, `group-hover:`, and many more (Part 14).

## Part 6: Spacing and sizing

### The spacing scale

Tailwind's spacing unit is **0.25rem** (4px at the default font size). The number is a multiplier.

| Class number | Value | Pixels |
| --- | --- | --- |
| `0` | 0 | 0 |
| `0.5` | 0.125rem | 2px |
| `1` | 0.25rem | 4px |
| `2` | 0.5rem | 8px |
| `3` | 0.75rem | 12px |
| `4` | 1rem | 16px |
| `6` | 1.5rem | 24px |
| `8` | 2rem | 32px |
| `12` | 3rem | 48px |
| `16` | 4rem | 64px |
| `24` | 6rem | 96px |
| `px` | 1px | 1px |

Quick math: **number times 4 = pixels**.

### Padding and margin

| Prefix | Meaning | CSS |
| --- | --- | --- |
| `p-4` | all sides | `padding: 1rem` |
| `px-4` | left and right | `padding-inline` |
| `py-2` | top and bottom | `padding-block` |
| `pt-4` `pr-4` `pb-4` `pl-4` | one side | |
| `m-4` | margin all sides | |
| `mx-auto` | center horizontally | `margin-inline: auto` |
| `mt-8` `mb-2` | one side | |
| `-mt-2` | **negative** margin | |

```html
<div class="p-6">Padding 24px all around</div>
<div class="px-4 py-2">16px sides, 8px top and bottom</div>
<div class="mx-auto max-w-md">Centered, max 28rem wide</div>
```

### Gap and space between

```html
<!-- Preferred in flex and grid -->
<div class="flex gap-4">
  <div>A</div><div>B</div>
</div>

<!-- Space between children (works without flex or grid) -->
<div class="space-y-4">
  <p>One</p><p>Two</p><p>Three</p>
</div>
```

`gap-x-4` and `gap-y-2` set columns and rows separately.

### Width and height

| Class | Meaning |
| --- | --- |
| `w-64` | width 16rem |
| `w-full` | 100% |
| `w-1/2` | 50% |
| `w-screen` | 100vw |
| `w-fit` | fit content |
| `w-auto` | auto |
| `h-48` | height 12rem |
| `h-screen` | 100vh |
| `h-dvh` | 100dvh |
| `min-h-screen` | min-height 100vh |
| `max-w-md` | max-width 28rem |
| `size-10` | width **and** height 2.5rem |

Common `max-w-*` sizes:

| Class | Width |
| --- | --- |
| `max-w-xs` | 20rem |
| `max-w-sm` | 24rem |
| `max-w-md` | 28rem |
| `max-w-lg` | 32rem |
| `max-w-xl` | 36rem |
| `max-w-2xl` | 42rem |
| `max-w-4xl` | 56rem |
| `max-w-6xl` | 72rem |
| `max-w-7xl` | 80rem |
| `max-w-prose` | about 65 characters, ideal for reading |

```html
<img class="size-16 rounded-full object-cover" src="avatar.jpg" alt="Avatar" />
<div class="mx-auto w-full max-w-6xl px-4">Page container</div>
```

## Part 7: Typography

### Font size

| Class | Size | Pixels |
| --- | --- | --- |
| `text-xs` | 0.75rem | 12 |
| `text-sm` | 0.875rem | 14 |
| `text-base` | 1rem | 16 |
| `text-lg` | 1.125rem | 18 |
| `text-xl` | 1.25rem | 20 |
| `text-2xl` | 1.5rem | 24 |
| `text-3xl` | 1.875rem | 30 |
| `text-4xl` | 2.25rem | 36 |
| `text-5xl` | 3rem | 48 |
| `text-6xl` | 3.75rem | 60 |
| `text-7xl` to `text-9xl` | larger | |

Each size includes a matching line height. Override it with a slash: `text-lg/8` or use `leading-*`.

### Weight, style, and decoration

| Goal | Classes |
| --- | --- |
| Weight | `font-thin` `font-light` `font-normal` `font-medium` `font-semibold` `font-bold` `font-extrabold` `font-black` |
| Italic | `italic`, `not-italic` |
| Underline | `underline`, `no-underline`, `line-through`, `underline-offset-4`, `decoration-blue-500` |
| Case | `uppercase`, `lowercase`, `capitalize` |
| Alignment | `text-left` `text-center` `text-right` `text-justify` |
| Letter spacing | `tracking-tight` `tracking-normal` `tracking-wide` `tracking-widest` |
| Line height | `leading-none` `leading-tight` `leading-snug` `leading-normal` `leading-relaxed` `leading-loose` |

### Font family

`font-sans`, `font-serif`, `font-mono` are built in. Add custom fonts in Part 18.

### Text overflow and wrapping

```html
<p class="truncate">A very long single-line title that gets cut off with an ellipsis…</p>
<p class="line-clamp-3">Long paragraph limited to three lines…</p>
<h1 class="text-balance">A heading that wraps nicely</h1>
<p class="break-words">Long unbroken text wraps to fit</p>
```

### Lists and text color

```html
<ul class="list-disc space-y-1 pl-6 text-slate-700">
  <li>First</li>
  <li>Second</li>
</ul>
```

### Example: a blog header

```html
<header class="mx-auto max-w-2xl px-4 py-12 text-center">
  <p class="text-sm font-semibold tracking-widest text-blue-600 uppercase">Tutorial</p>
  <h1 class="mt-2 text-4xl font-bold tracking-tight text-slate-900 text-balance sm:text-5xl">
    Getting started with Tailwind CSS
  </h1>
  <p class="mt-4 text-lg leading-relaxed text-slate-600">
    Learn utility-first styling step by step and build faster than ever.
  </p>
</header>
```

## Part 8: Colors and opacity

### The color palette

Tailwind includes a large palette. Each color has shades from `50` (lightest) to `950` (darkest).

Color names: `slate`, `gray`, `zinc`, `neutral`, `stone`, `red`, `orange`, `amber`, `yellow`, `lime`, `green`, `emerald`, `teal`, `cyan`, `sky`, `blue`, `indigo`, `violet`, `purple`, `fuchsia`, `pink`, `rose`.

Shades: `50 100 200 300 400 500 600 700 800 900 950`

### Where to apply colors

| Prefix | Property |
| --- | --- |
| `text-` | text color |
| `bg-` | background |
| `border-` | border |
| `ring-` | ring (focus outline) |
| `outline-` | outline |
| `shadow-` | shadow color |
| `fill-` / `stroke-` | SVG |
| `accent-` | checkbox and radio color |
| `from-` `via-` `to-` | gradient stops |
| `divide-` | divider lines between children |
| `placeholder-` | placeholder text (`placeholder:text-gray-400`) |

```html
<p class="text-slate-700">Body text</p>
<div class="border border-blue-200 bg-blue-50 text-blue-900">Info box</div>
<button class="bg-emerald-600 text-white">Success</button>
<span class="text-white">White</span>
<span class="text-black">Black</span>
<span class="text-transparent">Transparent</span>
<span class="text-current">Current color</span>
```

### Opacity with a slash

```html
<div class="bg-black/50">50% black background</div>
<div class="bg-blue-600/20 text-blue-700">Soft blue badge</div>
<div class="border-white/10">Faint border</div>
<img class="opacity-75" src="..." />
```

### Choosing shades (a reliable pattern)

| Use | Typical shades |
| --- | --- |
| Page background | `50` to `100` |
| Card background | `white` |
| Border | `200` |
| Muted text | `500` to `600` |
| Body text | `700` to `900` |
| Primary button | `600`, hover `700` |
| Soft badge | background `100`, text `700` |

## Part 9: Backgrounds, borders, shadows, and rings

### Backgrounds

```html
<div class="bg-white">Solid</div>
<div class="bg-[url('/hero.jpg')] bg-cover bg-center">Image</div>
```

| Class | Meaning |
| --- | --- |
| `bg-cover` / `bg-contain` | Image sizing |
| `bg-center` / `bg-top` | Image position |
| `bg-no-repeat` | No tiling |
| `bg-fixed` | Parallax-style fixed |

### Gradients

```html
<div class="bg-linear-to-r from-indigo-500 to-purple-600 p-8 text-white">
  Left to right gradient
</div>

<div class="bg-linear-to-br from-pink-500 via-red-500 to-yellow-500 p-8">
  Three-color diagonal
</div>

<div class="bg-radial from-white to-slate-300 p-8">Radial</div>
```

Direction suffixes: `to-t`, `to-tr`, `to-r`, `to-br`, `to-b`, `to-bl`, `to-l`, `to-tl`.

> In Tailwind v3 the class is `bg-gradient-to-r`. In v4 use `bg-linear-to-r`.

### Borders

```html
<div class="border">1px border (default color)</div>
<div class="border-2 border-blue-500">2px blue</div>
<div class="border-t-4 border-red-500">Top border only</div>
<div class="border border-dashed border-slate-400">Dashed</div>
<ul class="divide-y divide-slate-200">
  <li class="py-2">One</li>
  <li class="py-2">Two</li>
</ul>
```

### Rounded corners

| Class | Radius |
| --- | --- |
| `rounded-xs` | 0.125rem |
| `rounded-sm` | 0.25rem |
| `rounded-md` | 0.375rem |
| `rounded-lg` | 0.5rem |
| `rounded-xl` | 0.75rem |
| `rounded-2xl` | 1rem |
| `rounded-3xl` | 1.5rem |
| `rounded-full` | circle or pill |
| `rounded-none` | square |

Single corners: `rounded-t-lg`, `rounded-b-lg`, `rounded-tl-xl`, and so on.

### Shadows

| Class | Strength |
| --- | --- |
| `shadow-xs` | very subtle |
| `shadow-sm` | small |
| `shadow-md` | medium |
| `shadow-lg` | large |
| `shadow-xl` | extra large |
| `shadow-2xl` | huge |
| `shadow-none` | remove |

```html
<div class="rounded-xl bg-white p-6 shadow-md hover:shadow-xl">Card</div>
<div class="shadow-lg shadow-blue-500/30">Colored shadow</div>
```

### Rings and outlines (focus styles)

```html
<input class="rounded-md border border-slate-300 px-3 py-2 focus:border-blue-500 focus:ring-4 focus:ring-blue-500/30 focus:outline-none" />

<div class="rounded-xl ring-1 ring-slate-900/10">Subtle outline ring</div>
<button class="focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-blue-600">Accessible focus</button>
```

### Blur and backdrop

```html
<div class="blur-sm">Blurred</div>
<div class="bg-white/30 backdrop-blur-md">Glass effect</div>
<img class="grayscale hover:grayscale-0" src="..." />
```

## Part 10: Layout: display, position, overflow

### Display

| Class | CSS |
| --- | --- |
| `block` | `display: block` |
| `inline` | `display: inline` |
| `inline-block` | `display: inline-block` |
| `flex` | `display: flex` |
| `inline-flex` | `display: inline-flex` |
| `grid` | `display: grid` |
| `hidden` | `display: none` |
| `invisible` | `visibility: hidden` |
| `sr-only` | Hidden visually, available to screen readers |

```html
<p class="hidden md:block">Visible only from 768px up</p>
<p class="block md:hidden">Visible only on small screens</p>
```

### The container class

```html
<div class="container mx-auto px-4">
  Max width matches the current breakpoint
</div>
```

Many developers prefer `mx-auto max-w-6xl px-4` for a fixed maximum.

### Position

```html
<div class="relative">
  <span class="absolute top-2 right-2 rounded bg-red-600 px-2 py-1 text-xs text-white">New</span>
  <img src="product.jpg" alt="Product" />
</div>

<header class="sticky top-0 z-50 bg-white/80 backdrop-blur">Sticky header</header>
<button class="fixed right-6 bottom-6 rounded-full bg-blue-600 p-4 text-white">Chat</button>
```

| Class | Meaning |
| --- | --- |
| `static` `relative` `absolute` `fixed` `sticky` | `position` values |
| `inset-0` | top, right, bottom, left all 0 |
| `top-0` `right-4` `bottom-0` `left-1/2` | offsets |
| `z-10` `z-20` `z-50` | stacking order |

Center an absolute element:

```html
<div class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2">Centered</div>
```

Full cover overlay:

```html
<div class="relative">
  <img src="hero.jpg" class="h-64 w-full object-cover" alt="" />
  <div class="absolute inset-0 bg-black/40"></div>
</div>
```

### Overflow and images

```html
<div class="overflow-hidden rounded-xl">Clips children to the rounded shape</div>
<div class="h-40 overflow-y-auto">Scrolls vertically</div>
<img class="h-48 w-full object-cover" src="..." alt="" />
<div class="aspect-video">16 by 9 box</div>
<div class="aspect-square">Square box</div>
```

## Part 11: Flexbox

### Step 1: Make a flex container

```html
<div class="flex">
  <div>1</div>
  <div>2</div>
  <div>3</div>
</div>
```

### Step 2: Container utilities

| Goal | Classes |
| --- | --- |
| Direction | `flex-row` (default), `flex-col`, `flex-row-reverse`, `flex-col-reverse` |
| Main-axis alignment | `justify-start` `justify-center` `justify-end` `justify-between` `justify-around` `justify-evenly` |
| Cross-axis alignment | `items-start` `items-center` `items-end` `items-stretch` `items-baseline` |
| Wrapping | `flex-wrap`, `flex-nowrap` |
| Spacing | `gap-4`, `gap-x-6`, `gap-y-2` |

### Step 3: Item utilities

| Class | Meaning |
| --- | --- |
| `flex-1` | Grow and shrink to share space equally |
| `flex-none` | Do not grow or shrink |
| `grow` | `flex-grow: 1` |
| `shrink-0` | Do not shrink |
| `basis-1/3` | Start at one third |
| `self-end` | Align this item to the end |
| `order-first` / `order-last` | Reorder |

### Example 1: center anything

```html
<div class="flex min-h-screen items-center justify-center">
  <p>Perfectly centered</p>
</div>
```

### Example 2: navbar

```html
<header class="flex items-center justify-between bg-slate-900 px-6 py-4 text-white">
  <a href="#" class="text-xl font-bold">Brand</a>
  <nav class="flex gap-6 text-sm">
    <a href="#" class="hover:text-blue-400">Home</a>
    <a href="#" class="hover:text-blue-400">Shop</a>
    <a href="#" class="hover:text-blue-400">Contact</a>
  </nav>
</header>
```

### Example 3: media object (avatar + text)

```html
<div class="flex items-center gap-4">
  <img class="size-12 rounded-full" src="avatar.jpg" alt="" />
  <div>
    <p class="font-semibold">Ana Cruz</p>
    <p class="text-sm text-slate-500">Product Designer</p>
  </div>
</div>
```

### Example 4: sticky footer layout

```html
<body class="flex min-h-screen flex-col">
  <header>...</header>
  <main class="flex-1">Grows to fill the space</main>
  <footer>Stays at the bottom</footer>
</body>
```

### Example 5: card with button pinned to the bottom

```html
<div class="flex h-full flex-col rounded-xl border p-6">
  <h3 class="font-semibold">Plan</h3>
  <p class="mt-2 text-slate-600">Description text of different lengths.</p>
  <button class="mt-auto rounded-lg bg-blue-600 px-4 py-2 text-white">Choose</button>
</div>
```

## Part 12: Grid

### Basic columns

```html
<div class="grid grid-cols-3 gap-4">
  <div class="rounded bg-blue-100 p-4">1</div>
  <div class="rounded bg-blue-100 p-4">2</div>
  <div class="rounded bg-blue-100 p-4">3</div>
  <div class="rounded bg-blue-100 p-4">4</div>
  <div class="rounded bg-blue-100 p-4">5</div>
  <div class="rounded bg-blue-100 p-4">6</div>
</div>
```

### Grid utilities

| Goal | Classes |
| --- | --- |
| Columns | `grid-cols-1` to `grid-cols-12`, `grid-cols-none` |
| Rows | `grid-rows-3` |
| Gap | `gap-4`, `gap-x-8`, `gap-y-2` |
| Span columns | `col-span-2`, `col-span-full` |
| Span rows | `row-span-2` |
| Start and end | `col-start-2`, `col-end-4` |
| Alignment | `place-items-center`, `justify-items-center`, `items-center` |
| Auto sizing | `auto-rows-fr`, `grid-flow-row` |

### Responsive grid

```html
<div class="grid grid-cols-1 gap-6 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4">
  <!-- cards -->
</div>
```

One column on phones, two from 640px, three from 1024px, four from 1280px.

### Auto-fit grid with an arbitrary value

```html
<div class="grid grid-cols-[repeat(auto-fit,minmax(16rem,1fr))] gap-6">
  <!-- columns adjust automatically, no breakpoints needed -->
</div>
```

### Spanning

```html
<div class="grid grid-cols-4 gap-4">
  <div class="col-span-4 rounded bg-slate-200 p-4">Header (full width)</div>
  <div class="col-span-1 rounded bg-slate-200 p-4">Sidebar</div>
  <div class="col-span-3 rounded bg-slate-200 p-4">Content</div>
</div>
```

### Dashboard layout example

```html
<div class="grid min-h-screen grid-cols-1 md:grid-cols-[16rem_1fr]">
  <aside class="bg-slate-900 p-6 text-white">Sidebar</aside>
  <main class="bg-slate-50 p-6">
    <div class="grid gap-4 sm:grid-cols-2 xl:grid-cols-4">
      <div class="rounded-xl bg-white p-4 shadow-sm">Revenue</div>
      <div class="rounded-xl bg-white p-4 shadow-sm">Orders</div>
      <div class="rounded-xl bg-white p-4 shadow-sm">Customers</div>
      <div class="rounded-xl bg-white p-4 shadow-sm">Returns</div>
    </div>
  </main>
</div>
```

### Flex or grid?

| Use flex | Use grid |
| --- | --- |
| One row or one column | Rows and columns together |
| Navbars, button groups, centering | Galleries, dashboards, page layouts |

## Part 13: Responsive design

### Breakpoints

Tailwind is **mobile-first**. A prefix means "this size **and up**".

| Prefix | Minimum width | CSS |
| --- | --- | --- |
| (none) | 0 | all sizes |
| `sm:` | 40rem (640px) | `@media (width >= 40rem)` |
| `md:` | 48rem (768px) | |
| `lg:` | 64rem (1024px) | |
| `xl:` | 80rem (1280px) | |
| `2xl:` | 96rem (1536px) | |

### How to think about it

1. Style for **mobile** with no prefix.
2. Add `sm:`, `md:`, `lg:` classes to change things at larger sizes.
3. Do **not** use `sm:` to mean "small screens". It means "small and larger".

```html
<!-- Stacked on mobile, side by side from md up -->
<div class="flex flex-col gap-4 md:flex-row">
  <div class="md:w-1/3">Sidebar</div>
  <div class="md:w-2/3">Content</div>
</div>

<!-- Text grows with the screen -->
<h1 class="text-3xl font-bold sm:text-4xl lg:text-6xl">Responsive heading</h1>

<!-- Padding grows with the screen -->
<section class="px-4 py-10 md:px-8 md:py-16 lg:px-16">...</section>
```

### Show and hide by screen size

```html
<nav class="hidden md:flex gap-6">Desktop menu</nav>
<button class="md:hidden">Mobile menu button</button>
```

### Max-width variants (only below a size)

```html
<div class="max-md:hidden">Hidden below 768px</div>
<div class="sm:max-lg:text-red-500">Only between 640px and 1024px</div>
```

### Responsive navbar example

```html
<header class="border-b bg-white">
  <div class="mx-auto flex max-w-6xl items-center justify-between px-4 py-4">
    <a href="#" class="text-xl font-bold">Brand</a>

    <nav class="hidden items-center gap-8 text-sm font-medium md:flex">
      <a href="#" class="hover:text-blue-600">Home</a>
      <a href="#" class="hover:text-blue-600">Features</a>
      <a href="#" class="hover:text-blue-600">Pricing</a>
      <a href="#" class="rounded-full bg-blue-600 px-4 py-2 text-white hover:bg-blue-700">Sign up</a>
    </nav>

    <button class="md:hidden" aria-label="Open menu">
      <svg class="size-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
        <path d="M4 6h16M4 12h16M4 18h16" />
      </svg>
    </button>
  </div>
</header>
```

### Container queries (component-level responsiveness)

```html
<div class="@container">
  <div class="flex flex-col gap-4 @md:flex-row">
    <img class="@md:w-48" src="..." alt="" />
    <p>Layout reacts to the container width, not the screen.</p>
  </div>
</div>
```

## Part 14: States and variants

Prefix any utility to apply it only in a certain state.

### Interaction states

| Variant | When |
| --- | --- |
| `hover:` | Mouse over |
| `focus:` | Element focused |
| `focus-visible:` | Focused via keyboard |
| `focus-within:` | A child is focused |
| `active:` | Being pressed |
| `disabled:` | Disabled form control |
| `checked:` | Checked checkbox or radio |
| `required:` `invalid:` `valid:` | Form validity |
| `placeholder:` | Placeholder text |
| `visited:` | Visited link |

### Position-based variants

| Variant | Matches |
| --- | --- |
| `first:` `last:` | First and last child |
| `odd:` `even:` | Zebra rows |
| `only:` | Only child |
| `empty:` | No content |

### Child and pseudo-element variants

| Variant | Use |
| --- | --- |
| `before:` `after:` | Pseudo-elements (also add `content-['']` in v3, automatic in v4) |
| `file:` | File input button |
| `selection:` | Selected text |
| `marker:` | List bullets |
| `*:` | Style all direct children |

### Preference and media variants

| Variant | When |
| --- | --- |
| `dark:` | Dark mode |
| `motion-reduce:` / `motion-safe:` | Reduced motion preferences |
| `print:` | Printing |
| `portrait:` / `landscape:` | Orientation |
| `contrast-more:` | High contrast preference |

### Examples

```html
<!-- Button with many states -->
<button
  class="rounded-lg bg-blue-600 px-4 py-2 font-semibold text-white
         transition hover:bg-blue-700
         focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-blue-600
         active:scale-95
         disabled:cursor-not-allowed disabled:opacity-50"
>
  Save
</button>

<!-- Zebra table rows -->
<tr class="odd:bg-white even:bg-slate-50">...</tr>

<!-- No border on the last item -->
<li class="border-b last:border-b-0">...</li>

<!-- Style all children -->
<div class="*:rounded *:bg-slate-100 *:p-2 flex gap-2">
  <span>A</span><span>B</span>
</div>

<!-- Stack variants -->
<a class="text-slate-600 md:hover:text-blue-600 dark:text-slate-300">Link</a>
```

### group: style a child when the parent is hovered

```html
<a href="#" class="group block rounded-xl border p-6 hover:border-blue-500">
  <h3 class="font-semibold group-hover:text-blue-600">Card title</h3>
  <p class="text-slate-500">Hovering the card changes the title color.</p>
  <span class="inline-block transition group-hover:translate-x-1">→</span>
</a>
```

### peer: style an element based on a sibling's state

```html
<label class="block">
  <input
    type="email"
    placeholder="you@example.com"
    class="peer w-full rounded-md border border-slate-300 px-3 py-2
           invalid:border-red-500 focus:outline-none"
  />
  <p class="invisible mt-1 text-sm text-red-600 peer-invalid:visible">
    Please enter a valid email.
  </p>
</label>
```

The `peer` element must come **before** the element that reacts to it.

### aria and data attribute variants

```html
<button aria-expanded="true" class="aria-expanded:bg-blue-100">Menu</button>
<div data-state="open" class="data-[state=open]:block hidden">Panel</div>
```

### Form control tip

```html
<input type="checkbox" class="size-5 accent-blue-600" />
<input type="file" class="file:mr-4 file:rounded-full file:border-0 file:bg-blue-50 file:px-4 file:py-2 file:text-blue-700 hover:file:bg-blue-100" />
```

## Part 15: Dark mode

### Default: follows the operating system

The `dark:` variant uses the user's system setting automatically.

```html
<div class="bg-white text-slate-900 dark:bg-slate-900 dark:text-white">
  <h1 class="text-2xl font-bold">Hello</h1>
  <p class="text-slate-600 dark:text-slate-400">Adapts to dark mode.</p>
  <button class="rounded-lg bg-blue-600 px-4 py-2 text-white dark:bg-blue-500">Action</button>
</div>
```

Test by switching your OS or browser to dark mode (in Chrome DevTools: Rendering panel, "Emulate CSS prefers-color-scheme").

### Manual toggle with a class

Tell Tailwind to use a `.dark` class instead of the system setting. In your CSS (Tailwind v4):

```css
@import "tailwindcss";

@custom-variant dark (&:where(.dark, .dark *));
```

Toggle the class on `<html>`:

```html
<button id="toggle" class="rounded-lg border px-3 py-1 dark:border-slate-600 dark:text-white">
  Toggle theme
</button>

<script>
  const root = document.documentElement;

  // Apply the saved or system preference on load
  const saved = localStorage.getItem('theme');
  const prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches;
  if (saved === 'dark' || (!saved && prefersDark)) root.classList.add('dark');

  document.getElementById('toggle').addEventListener('click', () => {
    root.classList.toggle('dark');
    localStorage.setItem('theme', root.classList.contains('dark') ? 'dark' : 'light');
  });
</script>
```

### Dark mode design tips

| Tip | Example |
| --- | --- |
| Do not use pure black | `dark:bg-slate-900` instead of `dark:bg-black` |
| Soften pure white text | `dark:text-slate-100` |
| Lower saturation of bright colors | `dark:bg-blue-500` and keep contrast high |
| Replace shadows with borders | `dark:border dark:border-slate-700 dark:shadow-none` |
| Check contrast again | Dark themes can fail contrast too |

## Part 16: Transitions, transforms, and animations

### Transitions

```html
<button class="rounded-lg bg-blue-600 px-4 py-2 text-white transition duration-200 ease-out hover:bg-blue-700">
  Smooth
</button>
```

| Goal | Classes |
| --- | --- |
| Which properties | `transition` (common ones), `transition-colors`, `transition-opacity`, `transition-transform`, `transition-all`, `transition-none` |
| Duration | `duration-75` `duration-150` `duration-200` `duration-300` `duration-500` `duration-700` |
| Easing | `ease-linear` `ease-in` `ease-out` `ease-in-out` |
| Delay | `delay-100` `delay-300` |

### Transforms

| Goal | Classes |
| --- | --- |
| Scale | `scale-95` `scale-100` `scale-110`, `scale-x-50` |
| Rotate | `rotate-45` `-rotate-12` `rotate-180` |
| Translate | `translate-x-2` `-translate-y-1` `translate-y-1/2` |
| Skew | `skew-x-6` |
| Origin | `origin-center` `origin-top-left` |

```html
<!-- Lift on hover -->
<div class="rounded-xl bg-white p-6 shadow transition duration-300 hover:-translate-y-1 hover:shadow-xl">
  Hover me
</div>

<!-- Icon rotates when the group is hovered -->
<button class="group flex items-center gap-2">
  Menu
  <svg class="size-4 transition group-hover:rotate-180" viewBox="0 0 20 20" fill="currentColor">
    <path d="M5 8l5 5 5-5H5z" />
  </svg>
</button>
```

### Built-in animations

| Class | Effect | Use for |
| --- | --- | --- |
| `animate-spin` | Continuous rotation | Loading spinners |
| `animate-ping` | Expanding pulse | Notification dots |
| `animate-pulse` | Fading in and out | Skeleton loaders |
| `animate-bounce` | Bouncing | Scroll hints |

```html
<!-- Spinner -->
<div class="size-8 animate-spin rounded-full border-4 border-slate-200 border-t-blue-600"></div>

<!-- Skeleton loader -->
<div class="animate-pulse space-y-3">
  <div class="h-4 w-3/4 rounded bg-slate-200"></div>
  <div class="h-4 w-1/2 rounded bg-slate-200"></div>
  <div class="h-32 rounded bg-slate-200"></div>
</div>

<!-- Notification ping -->
<span class="relative flex size-3">
  <span class="absolute inline-flex size-full animate-ping rounded-full bg-red-400 opacity-75"></span>
  <span class="relative inline-flex size-3 rounded-full bg-red-500"></span>
</span>
```

### Respect reduced motion

```html
<div class="motion-safe:animate-bounce motion-reduce:animate-none">...</div>
```

### Custom animation (v4)

Define keyframes in your CSS with `@theme`, then use `animate-wiggle`:

```css
@import "tailwindcss";

@theme {
  --animate-wiggle: wiggle 0.6s ease-in-out infinite;

  @keyframes wiggle {
    0%, 100% { transform: rotate(-4deg); }
    50% { transform: rotate(4deg); }
  }
}
```

```html
<button class="animate-wiggle">Wiggle</button>
```

## Part 17: Arbitrary values, negatives, and important

### Arbitrary values: any value in square brackets

When the scale does not have what you need:

```html
<div class="w-[320px] h-[18.5rem] mt-[13px]">Exact sizes</div>
<div class="bg-[#1da1f2] text-[#fff]">Exact colors</div>
<div class="grid grid-cols-[200px_1fr_100px]">Custom grid</div>
<div class="top-[calc(100%-2rem)]">Math works</div>
<div class="bg-[url('/img/hero.png')]">Background image</div>
<p class="text-[clamp(1.5rem,4vw,3rem)]">Fluid text</p>
<div class="[mask-type:luminance]">Any CSS property</div>
```

Use underscores for spaces inside the brackets.

### CSS variables as values (v4 syntax)

```html
<div class="bg-(--brand) text-(--brand-contrast)">Uses CSS variables</div>
```

In v3 the same thing is `bg-[var(--brand)]`.

### Arbitrary variants

```html
<div class="[&>p]:text-slate-600">Style direct paragraph children</div>
<div class="[@media(min-width:900px)]:flex">Custom media query</div>
```

### Negative values

Prefix with a dash:

```html
<div class="-mt-4">Pulled up 1rem</div>
<div class="-translate-x-1/2">Shifted left half its width</div>
<div class="-rotate-6">Rotated counterclockwise</div>
```

### Important modifier

Add `!` at the **end** of the class (v4) to force it:

```html
<p class="text-red-500!">Always red, overrides other rules</p>
```

In v3 the `!` goes at the start: `!text-red-500`. Use sparingly.

## Part 18: Customizing Tailwind

In v4, customization lives in your **CSS file**, not a JavaScript config.

### Add theme values with `@theme`

```css
@import "tailwindcss";

@theme {
  /* Colors: creates bg-brand-500, text-brand-500, border-brand-500, etc. */
  --color-brand-50: #eff6ff;
  --color-brand-500: #3b82f6;
  --color-brand-600: #2563eb;
  --color-brand-700: #1d4ed8;

  /* Fonts: creates font-display, font-body */
  --font-display: "Poppins", sans-serif;
  --font-body: "Inter", sans-serif;

  /* Breakpoints: creates the 3xl: prefix */
  --breakpoint-3xl: 120rem;

  /* Spacing, radius, shadows */
  --radius-card: 1.25rem;
  --shadow-soft: 0 8px 30px rgb(0 0 0 / 0.08);
}
```

Use them:

```html
<h1 class="font-display text-brand-600 3xl:text-7xl">Branded</h1>
<div class="rounded-card shadow-soft bg-brand-50 p-6">Custom card</div>
```

Naming rule: the variable **namespace** decides the class family.

| Variable pattern | Creates |
| --- | --- |
| `--color-*` | `bg-*`, `text-*`, `border-*`, `ring-*`, `fill-*` |
| `--font-*` | `font-*` families |
| `--text-*` | `text-*` sizes |
| `--spacing` | The base spacing unit |
| `--breakpoint-*` | Responsive prefixes |
| `--radius-*` | `rounded-*` |
| `--shadow-*` | `shadow-*` |
| `--animate-*` | `animate-*` |
| `--ease-*` | `ease-*` |

### Replace the entire default palette

```css
@theme {
  --color-*: initial;     /* removes all default colors */
  --color-white: #fff;
  --color-black: #000;
  --color-primary: #2563eb;
  --color-surface: #f8fafc;
}
```

### Load a custom font

```html
<!-- in <head> -->
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet" />
```

```css
@theme {
  --font-sans: "Inter", ui-sans-serif, system-ui, sans-serif;
}
```

Now `font-sans` (and the page default) uses Inter.

### Theme tokens that follow dark mode

```css
:root {
  --surface: #ffffff;
  --on-surface: #0f172a;
}

.dark {
  --surface: #0f172a;
  --on-surface: #f1f5f9;
}

@theme inline {
  --color-surface: var(--surface);
  --color-on-surface: var(--on-surface);
}
```

```html
<div class="bg-surface text-on-surface">Switches automatically with the .dark class</div>
```

### Custom base styles

```css
@layer base {
  html { scroll-behavior: smooth; }
  body { @apply bg-slate-50 text-slate-900 antialiased; }
  h1 { @apply text-4xl font-bold tracking-tight; }
  a { @apply text-blue-600 hover:underline; }
}
```

### Custom component classes

```css
@layer components {
  .btn {
    @apply inline-flex items-center justify-center rounded-lg px-4 py-2 font-semibold transition;
  }
  .btn-primary {
    @apply bg-blue-600 text-white hover:bg-blue-700;
  }
  .card {
    @apply rounded-2xl bg-white p-6 shadow-md ring-1 ring-slate-900/5;
  }
}
```

### Custom utilities

```css
@utility tab-4 {
  tab-size: 4;
}

@utility scrollbar-hidden {
  scrollbar-width: none;
  &::-webkit-scrollbar { display: none; }
}
```

Use them like any other class, including with variants: `md:scrollbar-hidden`.

### Custom variants

```css
@custom-variant theme-midnight (&:where([data-theme=midnight] *));
```

```html
<div class="theme-midnight:bg-indigo-950">...</div>
```

### Official plugins

```bash
npm install @tailwindcss/typography @tailwindcss/forms
```

```css
@import "tailwindcss";
@plugin "@tailwindcss/typography";
@plugin "@tailwindcss/forms";
```

| Plugin | What it gives you |
| --- | --- |
| `@tailwindcss/typography` | `prose` classes that style Markdown and CMS HTML beautifully |
| `@tailwindcss/forms` | Sensible default styling for form inputs |

```html
<article class="prose prose-slate lg:prose-lg dark:prose-invert">
  <h1>Rendered Markdown</h1>
  <p>Headings, lists, and code blocks look good with no extra classes.</p>
</article>
```

## Part 19: Reusing styles

Long class lists are the most common complaint. These are the solutions, **in order of preference**.

### 1. Extract a component (best)

If you repeat the same markup, make a component. This is the Tailwind way.

**React**

```tsx
type ButtonProps = {
  children: React.ReactNode;
  variant?: 'primary' | 'secondary' | 'danger';
  onClick?: () => void;
};

const styles = {
  primary: 'bg-blue-600 text-white hover:bg-blue-700',
  secondary: 'bg-slate-100 text-slate-900 hover:bg-slate-200',
  danger: 'bg-red-600 text-white hover:bg-red-700',
};

export function Button({ children, variant = 'primary', onClick }: ButtonProps) {
  return (
    <button
      onClick={onClick}
      className={`inline-flex items-center justify-center rounded-lg px-4 py-2 font-semibold transition disabled:opacity-50 ${styles[variant]}`}
    >
      {children}
    </button>
  );
}
```

```tsx
<Button>Save</Button>
<Button variant="danger">Delete</Button>
```

### 2. Use `clsx` and `tailwind-merge` for conditional and overridable classes

```bash
npm install clsx tailwind-merge
```

`src/lib/cn.ts`:

```ts
import { clsx, type ClassValue } from 'clsx';
import { twMerge } from 'tailwind-merge';

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}
```

```tsx
import { cn } from '@/lib/cn';

export function Badge({ active, className, children }: {
  active?: boolean;
  className?: string;
  children: React.ReactNode;
}) {
  return (
    <span
      className={cn(
        'rounded-full px-3 py-1 text-xs font-medium',
        active ? 'bg-green-100 text-green-700' : 'bg-slate-100 text-slate-600',
        className, // callers can override, twMerge resolves conflicts
      )}
    >
      {children}
    </span>
  );
}
```

`twMerge` solves conflicts: `cn('px-4', 'px-8')` gives `px-8`.

### 3. Use `@apply` in your CSS (sparingly)

Fine for base styles, third-party markup you cannot edit, and tiny shared patterns (Part 18). Overusing it recreates the problems of traditional CSS.

### 4. Multi-cursor editing and loops

For plain HTML, use multi-cursor editing, template partials, or loops in your templating language.

### Never build class names dynamically

```tsx
// Bad: Tailwind cannot see "bg-red-500" or "bg-green-500" in the source
<div className={`bg-${color}-500`} />

// Good: complete class names exist in the code
const colors = { red: 'bg-red-500', green: 'bg-green-500' };
<div className={colors[color]} />
```

Tailwind finds classes by scanning your files for **complete strings**, so partial names never get generated.

## Part 20: Component examples

Copy, paste, and modify these. Each one is built only from what you learned above.

### Buttons

```html
<div class="flex flex-wrap items-center gap-3">
  <button class="rounded-lg bg-blue-600 px-4 py-2 text-sm font-semibold text-white shadow-sm transition hover:bg-blue-700 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-blue-600">
    Primary
  </button>

  <button class="rounded-lg border border-slate-300 bg-white px-4 py-2 text-sm font-semibold text-slate-700 transition hover:bg-slate-50">
    Secondary
  </button>

  <button class="rounded-lg px-4 py-2 text-sm font-semibold text-blue-600 transition hover:bg-blue-50">
    Ghost
  </button>

  <button class="rounded-lg bg-red-600 px-4 py-2 text-sm font-semibold text-white transition hover:bg-red-700">
    Danger
  </button>

  <button class="rounded-full bg-slate-900 px-6 py-2 text-sm font-semibold text-white transition hover:bg-slate-700">
    Pill
  </button>

  <button disabled class="cursor-not-allowed rounded-lg bg-blue-600 px-4 py-2 text-sm font-semibold text-white opacity-50">
    Disabled
  </button>

  <button class="inline-flex items-center gap-2 rounded-lg bg-blue-600 px-4 py-2 text-sm font-semibold text-white">
    <span class="size-4 animate-spin rounded-full border-2 border-white/40 border-t-white"></span>
    Loading
  </button>
</div>
```

### Card

```html
<article class="max-w-sm overflow-hidden rounded-2xl bg-white shadow-lg ring-1 ring-slate-900/5 transition hover:-translate-y-1 hover:shadow-xl dark:bg-slate-800 dark:ring-white/10">
  <img class="h-48 w-full object-cover" src="https://picsum.photos/600/400" alt="" />
  <div class="p-6">
    <span class="rounded-full bg-blue-100 px-3 py-1 text-xs font-semibold text-blue-700">Design</span>
    <h3 class="mt-3 text-xl font-bold text-slate-900 dark:text-white">Card title goes here</h3>
    <p class="mt-2 line-clamp-3 text-slate-600 dark:text-slate-300">
      A short description of the content. Long text is clamped to three lines so cards stay the same height.
    </p>
    <div class="mt-4 flex items-center gap-3">
      <img class="size-9 rounded-full" src="https://i.pravatar.cc/80" alt="" />
      <div class="text-sm">
        <p class="font-semibold text-slate-900 dark:text-white">Ana Cruz</p>
        <p class="text-slate-500">Mar 3, 2026</p>
      </div>
    </div>
  </div>
</article>
```

### Form

```html
<form class="mx-auto max-w-md space-y-5 rounded-2xl bg-white p-8 shadow-lg">
  <h2 class="text-2xl font-bold text-slate-900">Sign in</h2>

  <div>
    <label for="email" class="block text-sm font-medium text-slate-700">Email</label>
    <input
      id="email"
      type="email"
      placeholder="you@example.com"
      class="mt-1 block w-full rounded-lg border border-slate-300 px-3 py-2 text-slate-900 placeholder:text-slate-400
             focus:border-blue-500 focus:ring-4 focus:ring-blue-500/20 focus:outline-none"
    />
  </div>

  <div>
    <label for="password" class="block text-sm font-medium text-slate-700">Password</label>
    <input
      id="password"
      type="password"
      class="mt-1 block w-full rounded-lg border border-slate-300 px-3 py-2
             focus:border-blue-500 focus:ring-4 focus:ring-blue-500/20 focus:outline-none"
    />
  </div>

  <label class="flex items-center gap-2 text-sm text-slate-600">
    <input type="checkbox" class="size-4 rounded accent-blue-600" />
    Remember me
  </label>

  <button class="w-full rounded-lg bg-blue-600 py-2.5 font-semibold text-white transition hover:bg-blue-700">
    Sign in
  </button>

  <p class="text-center text-sm text-slate-500">
    No account? <a href="#" class="font-medium text-blue-600 hover:underline">Create one</a>
  </p>
</form>
```

### Alerts

```html
<div class="space-y-3">
  <div class="flex gap-3 rounded-lg border border-green-200 bg-green-50 p-4 text-green-800">
    <span class="font-bold">Success.</span> Your changes were saved.
  </div>
  <div class="flex gap-3 rounded-lg border border-red-200 bg-red-50 p-4 text-red-800">
    <span class="font-bold">Error.</span> Something went wrong.
  </div>
  <div class="flex gap-3 rounded-lg border border-amber-200 bg-amber-50 p-4 text-amber-800">
    <span class="font-bold">Warning.</span> Your trial ends soon.
  </div>
  <div class="flex gap-3 rounded-lg border border-blue-200 bg-blue-50 p-4 text-blue-800">
    <span class="font-bold">Info.</span> A new version is available.
  </div>
</div>
```

### Badges and avatars

```html
<span class="inline-flex items-center rounded-full bg-green-100 px-2.5 py-0.5 text-xs font-medium text-green-800">Active</span>
<span class="inline-flex items-center rounded-full bg-slate-100 px-2.5 py-0.5 text-xs font-medium text-slate-700">Draft</span>

<!-- Avatar stack -->
<div class="flex -space-x-3">
  <img class="size-10 rounded-full ring-2 ring-white" src="https://i.pravatar.cc/80?img=1" alt="" />
  <img class="size-10 rounded-full ring-2 ring-white" src="https://i.pravatar.cc/80?img=2" alt="" />
  <img class="size-10 rounded-full ring-2 ring-white" src="https://i.pravatar.cc/80?img=3" alt="" />
  <span class="grid size-10 place-items-center rounded-full bg-slate-200 text-xs font-semibold ring-2 ring-white">+5</span>
</div>
```

### Pricing cards

```html
<div class="mx-auto grid max-w-5xl gap-6 px-4 md:grid-cols-3">
  <div class="flex flex-col rounded-2xl border border-slate-200 bg-white p-8">
    <h3 class="text-lg font-semibold">Free</h3>
    <p class="mt-4 text-4xl font-extrabold">$0<span class="text-base font-normal text-slate-500">/mo</span></p>
    <ul class="mt-6 space-y-3 text-sm text-slate-600">
      <li>1 project</li>
      <li>Community support</li>
    </ul>
    <a href="#" class="mt-8 rounded-lg border border-slate-300 py-2 text-center font-semibold hover:bg-slate-50">Start free</a>
  </div>

  <div class="flex flex-col rounded-2xl bg-blue-600 p-8 text-white shadow-xl md:-translate-y-4">
    <h3 class="text-lg font-semibold">Pro</h3>
    <p class="mt-4 text-4xl font-extrabold">$12<span class="text-base font-normal text-blue-200">/mo</span></p>
    <ul class="mt-6 space-y-3 text-sm text-blue-100">
      <li>Unlimited projects</li>
      <li>Priority support</li>
    </ul>
    <a href="#" class="mt-auto rounded-lg bg-white py-2 text-center font-semibold text-blue-700 hover:bg-blue-50">Get Pro</a>
  </div>

  <div class="flex flex-col rounded-2xl border border-slate-200 bg-white p-8">
    <h3 class="text-lg font-semibold">Team</h3>
    <p class="mt-4 text-4xl font-extrabold">$29<span class="text-base font-normal text-slate-500">/mo</span></p>
    <ul class="mt-6 space-y-3 text-sm text-slate-600">
      <li>Everything in Pro</li>
      <li>Team management</li>
    </ul>
    <a href="#" class="mt-8 rounded-lg border border-slate-300 py-2 text-center font-semibold hover:bg-slate-50">Contact sales</a>
  </div>
</div>
```

### Modal (markup and styling)

```html
<div class="fixed inset-0 z-50 flex items-center justify-center bg-black/50 p-4">
  <div role="dialog" aria-modal="true" aria-labelledby="modal-title"
       class="w-full max-w-md rounded-2xl bg-white p-6 shadow-2xl">
    <h2 id="modal-title" class="text-xl font-bold">Delete project?</h2>
    <p class="mt-2 text-slate-600">This action cannot be undone.</p>
    <div class="mt-6 flex justify-end gap-3">
      <button class="rounded-lg px-4 py-2 font-medium text-slate-700 hover:bg-slate-100">Cancel</button>
      <button class="rounded-lg bg-red-600 px-4 py-2 font-medium text-white hover:bg-red-700">Delete</button>
    </div>
  </div>
</div>
```

Open and close it with JavaScript or React state by toggling the `hidden` class or conditionally rendering it.

### Table

```html
<div class="overflow-x-auto rounded-xl border border-slate-200">
  <table class="min-w-full divide-y divide-slate-200 text-left text-sm">
    <thead class="bg-slate-50 text-xs font-semibold tracking-wide text-slate-500 uppercase">
      <tr>
        <th class="px-4 py-3">Name</th>
        <th class="px-4 py-3">Status</th>
        <th class="px-4 py-3 text-right">Amount</th>
      </tr>
    </thead>
    <tbody class="divide-y divide-slate-100 bg-white">
      <tr class="hover:bg-slate-50">
        <td class="px-4 py-3 font-medium">Order #1001</td>
        <td class="px-4 py-3"><span class="rounded-full bg-green-100 px-2 py-0.5 text-xs text-green-700">Paid</span></td>
        <td class="px-4 py-3 text-right">$120.00</td>
      </tr>
      <tr class="hover:bg-slate-50">
        <td class="px-4 py-3 font-medium">Order #1002</td>
        <td class="px-4 py-3"><span class="rounded-full bg-amber-100 px-2 py-0.5 text-xs text-amber-700">Pending</span></td>
        <td class="px-4 py-3 text-right">$54.50</td>
      </tr>
    </tbody>
  </table>
</div>
```

### Product card (e-commerce)

```html
<div class="group overflow-hidden rounded-xl border border-slate-200 bg-white">
  <div class="relative aspect-square overflow-hidden bg-slate-100">
    <img class="size-full object-cover transition duration-300 group-hover:scale-105" src="https://picsum.photos/400" alt="" />
    <span class="absolute top-3 left-3 rounded-full bg-red-600 px-2 py-0.5 text-xs font-semibold text-white">-20%</span>
  </div>
  <div class="p-4">
    <h3 class="truncate font-semibold text-slate-900">Wireless Mouse</h3>
    <div class="mt-1 flex items-baseline gap-2">
      <span class="text-lg font-bold text-slate-900">$19.99</span>
      <span class="text-sm text-slate-400 line-through">$24.99</span>
    </div>
    <button class="mt-4 w-full rounded-lg bg-slate-900 py-2 text-sm font-semibold text-white transition hover:bg-blue-600 active:scale-95">
      Add to cart
    </button>
  </div>
</div>
```

## Part 21: Final project: landing page

Create `index.html` and open it in your browser. It uses the Play CDN so there is nothing to install. For a real project, use the Vite setup from Part 3 instead.

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Brightly | Landing Page</title>
    <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
    <style type="text/tailwindcss">
      @custom-variant dark (&:where(.dark, .dark *));
      @theme {
        --color-brand-500: #3b82f6;
        --color-brand-600: #2563eb;
        --color-brand-700: #1d4ed8;
      }
    </style>
  </head>

  <body class="bg-white text-slate-900 antialiased dark:bg-slate-950 dark:text-slate-100">
    <!-- Header -->
    <header class="sticky top-0 z-50 border-b border-slate-200 bg-white/80 backdrop-blur dark:border-slate-800 dark:bg-slate-950/80">
      <div class="mx-auto flex max-w-6xl items-center justify-between px-4 py-4">
        <a href="#" class="text-xl font-extrabold">Bright<span class="text-brand-600">ly</span></a>

        <nav class="hidden items-center gap-8 text-sm font-medium md:flex">
          <a href="#features" class="hover:text-brand-600">Features</a>
          <a href="#pricing" class="hover:text-brand-600">Pricing</a>
          <a href="#contact" class="hover:text-brand-600">Contact</a>
        </nav>

        <div class="flex items-center gap-3">
          <button id="theme" class="rounded-lg border border-slate-300 px-3 py-1.5 text-sm dark:border-slate-700">
            Theme
          </button>
          <a href="#contact" class="rounded-full bg-brand-600 px-4 py-2 text-sm font-semibold text-white transition hover:bg-brand-700">
            Get started
          </a>
        </div>
      </div>
    </header>

    <main>
      <!-- Hero -->
      <section class="bg-linear-to-br from-blue-50 via-white to-purple-50 py-20 sm:py-28 dark:from-slate-900 dark:via-slate-950 dark:to-slate-900">
        <div class="mx-auto max-w-3xl px-4 text-center">
          <h1 class="text-4xl font-extrabold tracking-tight text-balance sm:text-6xl">
            Build beautiful websites <span class="text-brand-600">faster</span>
          </h1>
          <p class="mx-auto mt-6 max-w-xl text-lg text-slate-600 dark:text-slate-400">
            Learn Tailwind CSS and ship pages that look great on every device and in every theme.
          </p>
          <div class="mt-8 flex flex-col items-center justify-center gap-3 sm:flex-row">
            <a href="#features" class="w-full rounded-full bg-brand-600 px-6 py-3 font-semibold text-white shadow-lg shadow-blue-500/30 transition hover:-translate-y-0.5 hover:bg-brand-700 sm:w-auto">
              Explore features
            </a>
            <a href="#pricing" class="w-full rounded-full border border-slate-300 px-6 py-3 font-semibold transition hover:bg-slate-100 sm:w-auto dark:border-slate-700 dark:hover:bg-slate-800">
              See pricing
            </a>
          </div>
        </div>
      </section>

      <!-- Features -->
      <section id="features" class="mx-auto max-w-6xl px-4 py-20">
        <h2 class="text-center text-3xl font-bold sm:text-4xl">Features</h2>
        <div class="mt-12 grid gap-6 sm:grid-cols-2 lg:grid-cols-3">
          <article class="rounded-2xl border border-slate-200 bg-white p-6 shadow-sm transition hover:-translate-y-1 hover:shadow-lg dark:border-slate-800 dark:bg-slate-900">
            <div class="grid size-12 place-items-center rounded-xl bg-blue-100 text-xl dark:bg-blue-500/20">📱</div>
            <h3 class="mt-4 text-lg font-semibold">Responsive</h3>
            <p class="mt-2 text-slate-600 dark:text-slate-400">Layouts that adapt from phones to large desktops using mobile-first breakpoints.</p>
          </article>

          <article class="rounded-2xl border border-slate-200 bg-white p-6 shadow-sm transition hover:-translate-y-1 hover:shadow-lg dark:border-slate-800 dark:bg-slate-900">
            <div class="grid size-12 place-items-center rounded-xl bg-purple-100 text-xl dark:bg-purple-500/20">🌙</div>
            <h3 class="mt-4 text-lg font-semibold">Dark mode</h3>
            <p class="mt-2 text-slate-600 dark:text-slate-400">One <code class="rounded bg-slate-100 px-1 text-sm dark:bg-slate-800">dark:</code> prefix themes any element.</p>
          </article>

          <article class="rounded-2xl border border-slate-200 bg-white p-6 shadow-sm transition hover:-translate-y-1 hover:shadow-lg dark:border-slate-800 dark:bg-slate-900">
            <div class="grid size-12 place-items-center rounded-xl bg-green-100 text-xl dark:bg-green-500/20">⚡</div>
            <h3 class="mt-4 text-lg font-semibold">Fast</h3>
            <p class="mt-2 text-slate-600 dark:text-slate-400">Only the classes you use are generated, keeping your CSS tiny.</p>
          </article>
        </div>
      </section>

      <!-- Pricing -->
      <section id="pricing" class="bg-slate-50 py-20 dark:bg-slate-900/50">
        <div class="mx-auto max-w-5xl px-4">
          <h2 class="text-center text-3xl font-bold sm:text-4xl">Pricing</h2>
          <div class="mt-12 grid gap-6 md:grid-cols-3">
            <div class="flex flex-col rounded-2xl border border-slate-200 bg-white p-8 dark:border-slate-800 dark:bg-slate-900">
              <h3 class="font-semibold">Free</h3>
              <p class="mt-4 text-4xl font-extrabold">$0</p>
              <a href="#contact" class="mt-8 rounded-lg border border-slate-300 py-2 text-center font-semibold hover:bg-slate-50 dark:border-slate-700 dark:hover:bg-slate-800">Choose</a>
            </div>
            <div class="flex flex-col rounded-2xl bg-brand-600 p-8 text-white shadow-xl md:-translate-y-4">
              <h3 class="font-semibold">Pro</h3>
              <p class="mt-4 text-4xl font-extrabold">$12</p>
              <a href="#contact" class="mt-8 rounded-lg bg-white py-2 text-center font-semibold text-brand-700 hover:bg-blue-50">Choose</a>
            </div>
            <div class="flex flex-col rounded-2xl border border-slate-200 bg-white p-8 dark:border-slate-800 dark:bg-slate-900">
              <h3 class="font-semibold">Team</h3>
              <p class="mt-4 text-4xl font-extrabold">$29</p>
              <a href="#contact" class="mt-8 rounded-lg border border-slate-300 py-2 text-center font-semibold hover:bg-slate-50 dark:border-slate-700 dark:hover:bg-slate-800">Choose</a>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="mx-auto max-w-xl px-4 py-20">
        <h2 class="text-center text-3xl font-bold sm:text-4xl">Contact</h2>
        <form class="mt-10 space-y-4">
          <div>
            <label for="email" class="block text-sm font-medium">Email</label>
            <input id="email" type="email" placeholder="you@example.com"
              class="mt-1 block w-full rounded-lg border border-slate-300 bg-white px-3 py-2 placeholder:text-slate-400
                     focus:border-brand-500 focus:ring-4 focus:ring-brand-500/20 focus:outline-none
                     dark:border-slate-700 dark:bg-slate-900" />
          </div>
          <div>
            <label for="msg" class="block text-sm font-medium">Message</label>
            <textarea id="msg" rows="4"
              class="mt-1 block w-full rounded-lg border border-slate-300 bg-white px-3 py-2
                     focus:border-brand-500 focus:ring-4 focus:ring-brand-500/20 focus:outline-none
                     dark:border-slate-700 dark:bg-slate-900"></textarea>
          </div>
          <button class="w-full rounded-lg bg-brand-600 py-2.5 font-semibold text-white transition hover:bg-brand-700 active:scale-[0.99]">
            Send message
          </button>
        </form>
      </section>
    </main>

    <!-- Footer -->
    <footer class="border-t border-slate-200 py-8 text-center text-sm text-slate-500 dark:border-slate-800">
      &copy; 2026 Brightly. All rights reserved.
    </footer>

    <script>
      const root = document.documentElement;
      const saved = localStorage.getItem('theme');
      const prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches;
      if (saved === 'dark' || (!saved && prefersDark)) root.classList.add('dark');

      document.getElementById('theme').addEventListener('click', () => {
        root.classList.toggle('dark');
        localStorage.setItem('theme', root.classList.contains('dark') ? 'dark' : 'light');
      });
    </script>
  </body>
</html>
```

**Skills this project used:** spacing and sizing, typography, colors with opacity, gradients, shadows and rings, flex and grid, responsive prefixes, hover and focus states, dark mode with a manual toggle, custom theme colors, and transitions.

## Part 22: Tailwind with React and Expo

### React (Vite)

Follow Option B in Part 3. Use `className` instead of `class`:

```tsx
export default function App() {
  return (
    <div className="flex min-h-screen items-center justify-center bg-slate-100">
      <h1 className="text-4xl font-bold text-blue-600">Hello React + Tailwind</h1>
    </div>
  );
}
```

Tips for React:

- Extract repeated markup into components (Part 19).
- Use `cn()` with `clsx` and `tailwind-merge` for conditional classes.
- Use full class names, never `bg-${color}-500`.
- Keep the Prettier Tailwind plugin on so classes stay sorted.

### Expo and React Native

Tailwind generates web CSS, and React Native does not use CSS. To use Tailwind-style class names in an Expo app, use **[NativeWind](https://www.nativewind.dev/)**, which compiles utility classes into React Native styles.

```tsx
import { View, Text } from 'react-native';

export default function Home() {
  return (
    <View className="flex-1 items-center justify-center bg-slate-100 p-6">
      <Text className="text-2xl font-bold text-blue-600">Hello NativeWind</Text>
    </View>
  );
}
```

Notes:

- Follow the NativeWind installation guide for your Expo version, because the setup (Babel, Metro, and CSS file) and the supported Tailwind version change between releases.
- Not every web utility exists on mobile. There is no CSS Grid, and some properties differ.
- If you do not use NativeWind, keep using `StyleSheet.create` for the Expo app, as in the Expo guides.

## Part 23: How Tailwind works and performance

1. Tailwind **scans your source files** (HTML, JSX, TSX, Vue, and so on) for strings that look like class names.
2. It **generates CSS only for the classes it finds**.
3. The result is a small CSS file, usually well under 20 KB compressed for a real project.

Consequences:

| Rule | Why |
| --- | --- |
| Write complete class names | `bg-red-500` is found, `bg-${c}-500` is not |
| Keep class names in files Tailwind scans | v4 scans your project automatically and respects `.gitignore` |
| Add extra sources when needed | `@source "../node_modules/some-ui-lib";` in your CSS |
| Safelist rarely-written classes | `@source inline("bg-red-500 bg-green-500");` |

Production build:

```bash
npm run build
```

Vite and the Tailwind CLI minify the CSS automatically for production. The CLI flag is `--minify`.

## Part 24: Version 3 versus version 4

Many tutorials and projects still use v3. Know the differences.

| Topic | v3 | v4 |
| --- | --- | --- |
| Setup | `tailwind.config.js` + `@tailwind base; @tailwind components; @tailwind utilities;` | `@import "tailwindcss";` in CSS |
| Config | JavaScript file | CSS with `@theme` |
| Vite | PostCSS plugin | `@tailwindcss/vite` plugin |
| Content paths | `content: [...]` required | Automatic detection |
| Gradient | `bg-gradient-to-r` | `bg-linear-to-r` |
| Shadow scale | `shadow-sm`, `shadow`, `shadow-md` | `shadow-xs`, `shadow-sm`, `shadow-md` (renamed down one step) |
| Rounded scale | `rounded-sm`, `rounded` | `rounded-xs`, `rounded-sm` |
| Blur scale | `blur-sm`, `blur` | `blur-xs`, `blur-sm` |
| Ring default | `ring` = 3px | `ring` = 1px, use `ring-3` for 3px |
| Outline remove | `outline-none` | `outline-hidden` |
| Opacity utilities | `bg-opacity-50` | `bg-black/50` |
| Flex shrink | `flex-shrink-0` | `shrink-0` |
| Important | `!text-red-500` | `text-red-500!` |
| CSS variable value | `bg-[--brand]` | `bg-(--brand)` |
| Dark mode class | `darkMode: 'class'` in config | `@custom-variant dark (...)` |
| Plugins | `plugins: [require(...)]` | `@plugin "..."` |
| Browser support | Older browsers | Modern browsers (Safari 16.4+, Chrome 111+, Firefox 128+) |

To upgrade an existing project, run the official tool:

```bash
npx @tailwindcss/upgrade
```

## Part 25: CSS to Tailwind cheat sheet

| CSS | Tailwind |
| --- | --- |
| `display: flex` | `flex` |
| `display: grid` | `grid` |
| `display: none` | `hidden` |
| `justify-content: center` | `justify-center` |
| `justify-content: space-between` | `justify-between` |
| `align-items: center` | `items-center` |
| `flex-direction: column` | `flex-col` |
| `flex-wrap: wrap` | `flex-wrap` |
| `flex: 1` | `flex-1` |
| `gap: 1rem` | `gap-4` |
| `grid-template-columns: repeat(3, 1fr)` | `grid-cols-3` |
| `padding: 1rem` | `p-4` |
| `padding: 0.5rem 1rem` | `py-2 px-4` |
| `margin: 0 auto` | `mx-auto` |
| `margin-top: 2rem` | `mt-8` |
| `width: 100%` | `w-full` |
| `width: 50%` | `w-1/2` |
| `max-width: 28rem` | `max-w-md` |
| `height: 100vh` | `h-screen` |
| `min-height: 100vh` | `min-h-screen` |
| `font-size: 1.25rem` | `text-xl` |
| `font-weight: 700` | `font-bold` |
| `line-height: 1.5` | `leading-normal` |
| `text-align: center` | `text-center` |
| `text-transform: uppercase` | `uppercase` |
| `text-decoration: underline` | `underline` |
| `color: #2563eb` | `text-blue-600` |
| `background: #2563eb` | `bg-blue-600` |
| `background: rgb(0 0 0 / 0.5)` | `bg-black/50` |
| `border: 1px solid` | `border` |
| `border-radius: 0.5rem` | `rounded-lg` |
| `border-radius: 50%` | `rounded-full` |
| `box-shadow: (medium)` | `shadow-md` |
| `opacity: 0.5` | `opacity-50` |
| `position: relative` | `relative` |
| `position: absolute; inset: 0` | `absolute inset-0` |
| `position: sticky; top: 0` | `sticky top-0` |
| `z-index: 50` | `z-50` |
| `overflow: hidden` | `overflow-hidden` |
| `object-fit: cover` | `object-cover` |
| `aspect-ratio: 16 / 9` | `aspect-video` |
| `cursor: pointer` | `cursor-pointer` |
| `transition: all 0.2s` | `transition duration-200` |
| `transform: scale(1.1)` | `scale-110` |
| `transform: translateY(-4px)` | `-translate-y-1` |
| `white-space: nowrap` | `whitespace-nowrap` |
| `&:hover` | `hover:` prefix |
| `@media (min-width: 768px)` | `md:` prefix |
| `@media (prefers-color-scheme: dark)` | `dark:` prefix |

## Part 26: Best practices and common mistakes

### Best practices

| Practice | Why |
| --- | --- |
| Design **mobile first** | Base classes for phones, add `sm:` `md:` `lg:` |
| Prefer the built-in scale | Consistency, fewer one-off values |
| Extract components, not CSS | Keeps markup and styles together and reusable |
| Use `gap` instead of margins between siblings | Simpler, never collapses |
| Use semantic HTML | `<button>`, `<nav>`, `<main>`, not `<div>` for everything |
| Always style focus states | `focus-visible:` classes for keyboard users |
| Check dark mode and contrast | Test both themes |
| Keep Prettier's Tailwind plugin enabled | Classes stay in a predictable order |
| Define brand colors in `@theme` | One place to change the palette |
| Respect reduced motion | `motion-safe:` and `motion-reduce:` |

### Common mistakes

| Mistake | Fix |
| --- | --- |
| `class` instead of `className` in React | Use `className` |
| Building class names with string concatenation | Use complete class names or a lookup object |
| Using `sm:` to mean "mobile only" | Unprefixed is mobile, `sm:` is 640px and up |
| Forgetting `relative` on the parent of an `absolute` child | Add `relative` to the parent |
| `mx-auto` not centering | Needs a width such as `max-w-md` or `w-fit` |
| `peer` not working | `peer` element must come **before** the reacting sibling |
| `z-index` not working | The element needs a `position` (or be a flex or grid child) |
| Removing the outline without a replacement | Add `focus-visible:` ring or outline |
| Huge `@apply` files | Extract components instead |
| Fixed widths like `w-[500px]` everywhere | Use `max-w-*`, `w-full`, and responsive classes |
| Mixing `dark:` with only some elements | Theme backgrounds, text, borders, and shadows together |
| Following a v3 tutorial on a v4 project | Check Part 24 for renamed classes |

## Part 27: Troubleshooting

| Problem | Likely cause and fix |
| --- | --- |
| No styles at all | CSS file not imported, or missing `@import "tailwindcss";`. Check `main.tsx` imports `./index.css`, and the Vite plugin is added |
| Some classes work, some do not | Dynamic class name, typo, or the class belongs to another version (Part 24). Check the docs spelling |
| Changes not showing | Restart the dev server, hard refresh, confirm the file is saved |
| Class works in the browser DevTools but not in production | File is outside the scanned sources. Add `@source "path";` |
| `bg-gradient-to-r` does nothing | In v4 use `bg-linear-to-r` |
| `dark:` does not follow my toggle | You need the `@custom-variant dark (...)` line and a `.dark` class on `<html>` |
| Custom `@theme` color not available | Variable must start with `--color-`, and the build must restart |
| `@apply` fails on a custom class | In v4, use `@utility` for custom utilities and reference theme variables |
| Prettier does not sort classes | Install `prettier-plugin-tailwindcss` and list it in `.prettierrc` |
| IntelliSense not suggesting | Install the Tailwind CSS IntelliSense extension, restart VS Code, ensure your CSS imports Tailwind |
| `Cannot find module '@tailwindcss/vite'` | Run `npm install tailwindcss @tailwindcss/vite` |
| Layout breaks at one screen size | Inspect with DevTools, check conflicting breakpoint classes in order of size |
| Styles conflict with a component library | Use `tailwind-merge`, adjust CSS layer order, or scope Tailwind |

## Part 28: Practice exercises

Do these in order. Use the docs search whenever you need a class.

1. **Profile card.** Avatar, name, role, and a button, centered on the page, with a shadow and rounded corners.
2. **Button set.** Primary, secondary, ghost, danger, disabled, and loading buttons with hover, focus, and active states.
3. **Responsive navbar.** Logo, links, and a call-to-action button, with a hamburger button on mobile.
4. **Blog layout.** Article with a readable `max-w-prose` width, heading styles, and a sidebar that moves below the article on mobile.
5. **Product grid.** 8 product cards in a responsive grid (1, 2, 3, then 4 columns) with a hover zoom effect.
6. **Login and signup forms** with focus rings, validation styles using `invalid:` and `peer`, and a disabled submit button.
7. **Dashboard.** Sidebar plus a main area with stat cards, a table, and zebra rows.
8. **Pricing page** with a highlighted middle plan and a monthly/yearly label.
9. **Dark mode.** Add a working theme toggle to any project, with a saved preference.
10. **Custom theme.** Define your own brand colors and fonts with `@theme` and use them across a page.
11. **Reusable components.** Turn your buttons and cards into React components with variants using `cn()`.
12. **Clone challenge.** Recreate a section of a site you like (for example a landing page hero and features) from a screenshot.
13. **Capstone:** build a full portfolio site, fully responsive, accessible, with dark mode, deployed to Netlify or Vercel.

## Part 29: Resources

| Resource | Use |
| --- | --- |
| [Tailwind CSS docs](https://tailwindcss.com/docs) | The official reference. Use its search constantly |
| [Tailwind Play](https://play.tailwindcss.com/) | Online playground, no setup |
| [Tailwind UI](https://tailwindui.com/) | Official paid component library and design inspiration |
| [daisyUI](https://daisyui.com/) | Free component classes on top of Tailwind |
| [shadcn/ui](https://ui.shadcn.com/) | Copy-paste React components built with Tailwind |
| [Headless UI](https://headlessui.com/) | Accessible unstyled components (menus, dialogs) for Tailwind |
| [Heroicons](https://heroicons.com/) | Free SVG icons from the Tailwind team |
| [Tailwind Cheat Sheet](https://nerdcave.com/tailwind-cheat-sheet) | Quick class lookup |
| [Tailwind Labs on YouTube](https://www.youtube.com/@TailwindLabs) | Official video tutorials |
| [tailwind-merge](https://github.com/dcastil/tailwind-merge) | Resolve conflicting classes in components |

### Next steps

1. Rebuild your CSS practice projects with Tailwind to feel the difference.
2. Learn **React** component patterns, then build a component library with `cn()` and variants.
3. Explore **shadcn/ui** and **Headless UI** for accessible, ready-made building blocks.
4. For Expo and React Native, try **NativeWind**.
5. Deploy a real project and iterate on the design.

## License

MIT