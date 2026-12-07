# Foodie — Food Delivery Website

**Theme:** Food Delivery App (HTML5 + CSS3 capstone, no JavaScript)

![Desktop screenshot](screenshot-desktop.png)

<img src="screenshot-mobile.png" alt="Mobile screenshot" width="260">

## Description
Foodie is a fully responsive, static food-delivery landing page. Visitors can browse categories, filter featured dishes, explore restaurants, see offers, read reviews, read FAQs and send a message.

## Sections implemented
- **Header / Nav:** logo, brand name, internal links, "Skip to main content" link, Log in / Sign up, CSS-only hamburger menu on mobile (`aria-label` on the toggle)
- **Hero banner:** headline, tagline, CTA buttons, floating info cards, fade-up and float keyframe animations
- **Search form:** delivery location (required) and category select
- **Browse by category:** six category cards (CSS Grid)
- **Featured dishes:** category filter tabs (CSS-only radio tabs) + menu cards with price and "Add" button
- **Featured restaurants:** four `<article>` cards with image, rating, cuisine, delivery time
- **Promo offers:** gradient banner + three offer cards
- **Customer reviews:** three testimonial cards
- **FAQ accordion** (`<details>`) and an **`<aside>`** app promotion
- **Contact form:** name, email, topic, message, checkbox — all with `<label>`, `required` and placeholders
- **Footer:** link columns, contact details, SVG social icons, copyright

## Breakpoints & layout techniques
| Range | Layout |
|---|---|
| ≥ 1440px (large desktop) | Wider container, slightly larger root font |
| ≥ 1024px (desktop) | 6-col categories, 4-col restaurants, 3-col menu |
| ≤ 1023px | 2-col menu, stacked FAQ/app |
| ≤ 900px | 3-col categories, 2-col restaurants |
| ≤ 768px (tablet) | Single-column hero/forms, header stacks, hamburger menu |
| ≤ 560px (mobile) | Single-column grids, full-width buttons |
| ≤ 380px (small phones) | Smaller root font, stacked buttons |

- **Flexbox:** header, nav, buttons, cards, footer, alignment
- **CSS Grid:** category, menu, restaurant, offer and review grids; hero; forms
- **CSS variables** in `:root` for colours, fonts, spacing, shadows, gradient
- **Relative units** (`rem`, `%`, `vw` via `clamp`) with a root font-size

## Accessibility & performance
- Semantic HTML: `header`, `nav`, `main`, `section`, `article`, `aside`, `footer`
- Meaningful `alt` text on every content image; decorative images use `alt=""`
- Every form field has a linked `<label>`; visible focus outlines; `prefers-reduced-motion` respected
- Colour contrast checked for text and buttons
- All images are lightweight local SVGs in `images/` (lazy-loaded) — no external image dependencies

## Project structure
```
index.html
style.css
images/        (SVG illustrations, logo, avatars)
screenshot-desktop.png
screenshot-mobile.png
README.md
```

## How to run
1. Download or clone the repository.
2. Double-click `index.html`, or open the folder in VS Code and use **Live Server**.
3. (Internet is only needed for the Google Font "Poppins"; a fallback font is used offline.)

**GitHub Pages (optional):** `https://YOUR-USERNAME.github.io/web-development-capstone-project/`
