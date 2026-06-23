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
└── assets/favicon.svg   # logo / favicon
```

## Features

- Responsive layout (desktop, tablet, mobile) with a slide-down mobile menu.
- Sticky header with hover/tap dropdown navigation.
- Animated stat counters and scroll-reveal sections.
- Reusable component styles: cards, product cards, split sections, CTA bands,
  team/testimonial cards, contact form.
- No external image dependencies — visuals use CSS gradients + inline SVG, so
  the site loads fast and has nothing to license or download.
- Only external resource is Google Fonts (Inter + Poppins).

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
- **Phone number & email:** placeholder phone `+91 00000 00000` and
  `info@arnacrops.com` appear in every footer and on the contact page — update
  them with real details.
- **Images:** to use real photography, replace the `.split-media` / `.product-top`
  gradient blocks with `<img>` tags.

## Notes

This site recreates the structure and content of a previously third-party-built
site in-house to reduce ongoing costs. All copy reflects ARNA Crops' products
(Win EA Crop, Dairy Pluss, Human Healthcare). Financial figures on the investor
page are illustrative projections and should be reviewed before publishing.
