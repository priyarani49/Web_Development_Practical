# Simple Travel Information Webpage — Kyoto, Japan

An interactive, visually rich HTML5 travel guide for **Kyoto, Japan**, crafted with a warm Japanese editorial aesthetic, custom layered SVG illustrations, and smooth motion effects—all contained in a single lightweight HTML file.

## Project Structure

```text
travel-info-webpage/
├── index.html   # Complete HTML5 travel guide with embedded CSS, SVG artwork, and JavaScript
└── README.md    # Project documentation
```

## Core HTML5 Requirements Implemented

- **HTML5 Document Structure:** Uses `<!DOCTYPE html>`, `<html lang="en">`, `<head>`, `<meta>` tags, `<title>`, and `<body>`.
- **HTML Comment:** Documents the webpage's purpose at the top of the `<body>`.
- **Page Title & Headings:** Includes a descriptive `<title>` and structured heading hierarchy (`<h1>`, `<h2>`, `<h3>`, `<h4>`).
- **Descriptive Content:** Features two `<p>` paragraphs introducing Kyoto's imperial heritage, culture, and seasonal highlights.
- **Unordered List:** Displays the Top 3 recommended attractions using semantic `<ul>` and `<li>` elements.
- **Layout & Text Formatting Tags:** Incorporates line breaks (`<br>`), animated gold-accented horizontal rules (`<hr>`), and semantic formatting tags (`<strong>`, `<em>`, `<mark>`, `<small>`).

## Visual & Motion Features

- **13 Custom Layered SVG Illustrations:**
  - Full-width panoramic hero featuring Yasaka Pagoda, a vermilion *torii* gate, Kamo River, drifting clouds, gliding cranes, and swaying sakura branches.
  - Stacked *About Kyoto* postcards (Gion Hanamikoji Street & Uji Matcha).
  - Illustrated Top 3 landmark cards (Fushimi Inari Taisha, Arashiyama Bamboo Grove, and Kinkaku-ji).
  - 6-item **Postcards from Kyoto** gallery (Togetsukyo Bridge, Kiyomizu-dera Stage, Philosopher's Path, Matcha Tea Ceremony, Nishiki Market Lanterns, and Kamo River Stepping Stones).
  - 4 interactive seasonal artwork panels.
- **Live Seasonal Particle Canvas:** Interactive HTML5 `<canvas>` overlay that switches between **Spring Sakura**, **Summer Fireflies**, **Autumn Maples**, and **Winter Snow** when you click any season card.
- **Interactive UI & Motion:**
  - Smooth hero mouse parallax, scroll-reveal animations, and count-up quick facts.
  - 3D hover tilt cards and filterable postcard gallery (*All*, *Shrines & Temples*, *Nature*, *Culture & Food*).
  - Full-screen keyboard-accessible **Lightbox Slideshow** (`Esc`, `←`, `→`).
  - Interactive **Wishlist** hearts with sparkle bursts and `localStorage` persistence.
  - **Pause / Play Motion** toggle in the sticky navigation bar (plus `prefers-reduced-motion` support).

## How to Run

1. Download or clone the project folder containing `index.html`.
2. Double-click `index.html` or open it in any modern web browser (Chrome, Firefox, Safari, or Edge).
3. No build tools or external image assets are required.

## Author

- **Name:** Priya Rani
- **GitHub:** [https://github.com/priyarani49](https://github.com/priyarani49)