# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a static personal website for Hugo Gabrielidis, built with plain HTML and CSS (no JavaScript, no build step). Hugo is an AI Scientist at cortAIx Labs, Thales (since September 2026) and completed his PhD in machine learning at CentraleSupélec / Université Paris-Saclay in February 2026.

## Architecture

**"Paper & Ink" layout:** every page shares the same top bar (name on the left; Thoughts · CV · Email on the right, hairline rule below) and a dark one-line footer. The home page and Thoughts list use a wide ~1040px container; individual articles use a ~700px reading column.

- `index.html` - Home page: hero (eyebrow with current role, large serif headline, lead, buttons, 4:5 portrait), then sections About (prose bio), Publications, Writing and Elsewhere, each laid out as a heading column beside content
- `articles.html` - "Thoughts" index listing the articles
- `articles/*.html` - Individual articles (paths to shared assets use `../`)
- `css/style.css` - All styling; theme colours and fonts are CSS custom properties in `:root`
- `images/` - Profile photo and other images
- `mystuff/` - Source materials (Resume.pdf, linked as the CV)

The header and footer markup is duplicated in every HTML file; keep them in sync when changing them.

## Development Commands

**Local Development:**
```bash
# Serve the website locally
python -m http.server 8000
# or
npx serve .
```

**Testing:**
- Open `index.html` directly in browser for quick testing
- Use browser developer tools for responsive design testing
- Check narrow widths (below 600px) in the browser's device toolbar

## Key Implementation Details

**Design:**
- Warm paper background (#f6f2ea), dark ink text, Newsreader serif for headings and article text, Inter for UI and body text (loaded from Google Fonts with system fallbacks)
- Single deep green accent (#2f4a3a); thin hairline rules instead of cards or shadows
- Breakpoints at 760px (home sections stack) and 600px (hero stacks, photo above text); the nav is three links that wrap, so no mobile menu is needed

**Personal Content:**
- Personal information comes from Resume.pdf and the user's own updates
- Publication and project links point to the real papers and GitHub repositories

## Hosting Considerations

This is a static site suitable for:
- GitHub Pages
- Netlify
- Vercel
- Any static hosting service

The site requires no build process or server-side functionality.