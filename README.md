# Week 2 CSS Assignment — Personal Portfolio & Tech Blog

A responsive Personal Portfolio & Tech Blog built with pure **HTML5** and external **CSS3** (no frameworks or JavaScript).

## Project Structure

```text
week2-css-assignment/
├── index.html
├── style.css
└── README.md
```

## How to Run

1. Open `index.html` directly in any modern web browser, or use VS Code **Live Server**.
2. To deploy on GitHub Pages, push the `week2-css-assignment/` contents to a GitHub repository and enable **Settings → Pages → Deploy from branch (`main`)**.

## Assignment Task Checklist

- **Task 1: Introduction to CSS & Selectors**
  - External stylesheet linked in `index.html` (`<link rel="stylesheet" href="style.css" />`), zero inline styles or `<style>` tags.
  - `style.css` lines 1–137: `:root` CSS variables, universal selector (`*`), element selectors (`body`, `h1`, `h2`, `p`, `a`, `img`), class selectors (`.container`, `.section-title`, `.card`, `.btn`), and ID selectors (`#hero`, `#about`, `#skills`, `#projects`, `#gallery`, `#contact`).
- **Task 2: CSS Box Model & Styling**
  - `style.css` lines 224–278 (`#about` & `.about-box`): explicitly uses `width`, `max-width`, `min-height`, `margin`, `padding`, `border`, `border-radius`, and `box-shadow`.
- **Task 3: Flexbox Layout**
  - `style.css` lines 143–220 (`.navbar` & `#hero`): Flexbox navigation bar (`justify-content: space-between`, `align-items: center`, `gap`) and vertically/horizontally centered hero section.
  - `style.css` lines 284–312 (`.skills-row` & `.skill-card`): Flexbox row with `flex-direction`, `flex-wrap`, `justify-content`, `align-items`, `gap`, and `flex` item sizing.
- **Task 4: CSS Grid Layout**
  - `style.css` lines 318–390 (`.projects-grid` & `.gallery-grid`): CSS Grid with `grid-template-columns`, `grid-auto-rows`, `gap`, and `grid-column: span 2` on `.project-featured`.
- **Task 5: Responsive Design using Media Queries**
  - `style.css` lines 466–560: Desktop (`> 1024px` default), Tablet (`@media (max-width: 1024px)`), and Mobile (`@media (max-width: 600px)`) with zero horizontal overflow.
- **Task 6: Mini CSS Project Polish**
  - Semantic HTML5 (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`), subtle CSS hover transitions, `picsum.photos` images with `object-fit: cover`, Box Model-styled contact form, and responsive footer.
