# ARNA Crops — Website

A modern, fully responsive, multi-page marketing website for **ARNA Crops**, a
life-sciences company working across agriculture, livestock and human
healthcare. Built as a lightweight static site (HTML + CSS + vanilla JS) so it
can be hosted anywhere with zero build steps and minimal running cost.

## Pages

| File | Purpose |
|------|---------|
| `index.html` | Home — hero, stats, pillars, products, technology, CTA |
| `about.html` | About — story, strengths, mission/vision, leadership |
| `technology.html` | Technology — focus areas and proprietary tech |
| `agriculture.html` | Win EA Crop product page |
| `livestock.html` | Dairy Pluss product page |
| `human.html` | Human Healthcare product page |
| `investment.html` | Investor Relations |
| `contact.html` | Contact details + working (client-side) form + map |

## Structure

```
.
├── index.html, about.html, technology.html, …   # pages
├── css/style.css        # full design system (one stylesheet)
├── js/main.js           # nav, scroll reveal, counters, contact form
├── assets/favicon.svg   # logo / favicon
└── assets/images/       # category photographs (hero, products, lab, etc.)
```

## Features

- Responsive layout (desktop, tablet, mobile) with a slide-down mobile menu.
- Sticky header with hover/tap dropdown navigation.
- Animated stat counters and scroll-reveal sections.
- Reusable component styles: cards, product cards, split sections, CTA bands,
  team/testimonial cards, contact form.
- Category photography for every page (fields, crops, dairy, lab, healthcare,
  finance), stored locally in `assets/images/` so the site is fully
  self-contained with no third-party image hotlinks to break.
- Photos sit under a green gradient overlay that keeps all text/icons legible.
- Only external runtime resource is Google Fonts (Inter + Poppins).

## Running locally

It's a static site — just open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8080
# then visit http://localhost:8080
```

## Customising

- **Colours / fonts / spacing:** edit the CSS variables in the `:root` block at
  the top of `css/style.css`.
- **Contact form:** `js/main.js` currently validates and shows a success message
  client-side only. To actually deliver messages, point the form at a backend or
  a service such as Formspree / Web3Forms (set the form `action` and `method`).
- **Phone numbers & email:** the India office (`+91 98599 41941`), Australia
  office (`+61 405 441 476`) and `sales@arnacropscience.com` appear in every
  footer and on the contact page — edit there if any of these change.
- **Images:** photographs live in `assets/images/` and are applied as CSS
  backgrounds. Swap any file (keep the same filename) to change that visual, or
  edit the `.media-*` / `.hero-*` rules in `css/style.css`. Current photos are
  from Unsplash (free for commercial use, no attribution required); replace them
  with ARNA's own product/field photography when available.

## Notes

This site recreates the structure and content of a previously third-party-built
site in-house to reduce ongoing costs. All copy reflects ARNA Crops' products
(Win EA Crop, Dairy Pluss, Human Healthcare). Financial figures on the investor
page are illustrative projections and should be reviewed before publishing.
