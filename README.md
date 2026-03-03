# Tony — Personal Landing Page

A clean, minimal personal landing page for Tony. Single self-contained HTML file with no external dependencies.

## Usage

Open `index.html` directly in any web browser — no server, no build step required.

```bash
# macOS
open index.html

# Linux
xdg-open index.html

# Or just double-click the file in your file manager
```

## Deploy

Drop `index.html` onto any static host:
- **GitHub Pages** — commit to `main`, enable Pages in repo settings
- **Netlify** — drag-and-drop the file into the Netlify dashboard
- **Vercel** — `vercel --prod` from the repo root

## Features

- Hero section with name + tagline
- Short bio/about section
- Social links (GitHub, Twitter/X) with hover animations
- Fade-in and scroll-reveal animations
- Mobile-responsive (works at 320px and up)
- Dark mode support via `prefers-color-scheme`
- Respects `prefers-reduced-motion`
- Zero external dependencies (pure HTML, CSS, vanilla JS)
