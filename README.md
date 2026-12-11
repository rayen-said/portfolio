# Mohamed Rayen Said - Living Portfolio

A multi-page, spatial portfolio for Mohamed Rayen Said: Business Computing student at ISIMM Monastir, co-founder of AMR Solutions, fullstack and AI systems builder, and IEEE IAS-PES leader.

The site uses a 3D architectural portfolio tree as its main navigation and moves through five themed experiences.

## Pages

| Page | Theme | Content |
| --- | --- | --- |
| `index.html` | Obsidian | Introduction, holographic profile card, living portfolio tree, and contact popover |
| `tech.html` | GitHub Dark | Projects, software, AI systems, and technical tools |
| `ieee.html` | IEEE Navy and Gold | Volunteering, leadership, chapters, and IEEE involvement |
| `achievements.html` | Alabaster and Gold | Academic and competitive milestones |
| `personal.html` | Rosso Corsa and Carbon | Formula 1, football, art, and music interests |

## Features

- Pure HTML and CSS with no JavaScript
- Responsive 3D portfolio tree with four navigation nodes
- Scroll-driven hero animation and a CSS 3D holographic profile card
- Native HTML popovers and disclosure elements
- Cross-document page transitions through CSS View Transitions
- Per-page visual themes, floating SVG artwork, and reduced-motion support
- Semantic HTML, keyboard focus states, and descriptive image text

## Technology

- HTML5
- CSS3, including custom properties, `:has()`, `@property`, and `@view-transition`
- Inline SVG
- Google Fonts
- Static WebP/SVG assets

No package manager or build step is required.

## Run Locally

Serve the project with any static HTTP server. Using VS Code Live Server:

1. Open this folder in VS Code.
2. Start Live Server.
3. Open `http://127.0.0.1:5500/` or the address shown in the Live Server status bar.

Serving over HTTP is recommended because CSS View Transitions use same-origin navigation rules.

You can also use Python:

```powershell
python -m http.server 5500
```

Then visit `http://localhost:5500/`.

## Project Structure

```text
Projet_Web/
├── index.html
├── tech.html
├── ieee.html
├── achievements.html
├── personal.html
├── styles/
│   ├── shared.css
│   ├── landing.css
│   └── universes.css
└── assets/
    ├── *.webp
    ├── *.svg
    └── album covers/
```

## Before Publishing

Update the placeholder values in `index.html`, `tech.html`, and the Spotify docks:

- Replace `[REPLACE_WITH_YOUR_EMAIL]` with the real email address.
- Replace `[REPLACE_WITH_YOUR_LINKEDIN_URL]` with the real LinkedIn profile URL.
- Replace the placeholder repository links in `tech.html`.
- Replace `REPLACE_WITH_YOUR_SPOTIFY_PLAYLIST_EMBED_URL` with the embed URL for a Spotify playlist.

For public deployment, files intended only for planning or design reference - such as `context.md`, the specification markdown files, and `tree-reference.jpeg` - can be excluded from the production bundle.

## Deployment

The project can be published by any static host, including GitHub Pages, Netlify, Vercel, or Cloudflare Pages. Deploy the repository root and keep the relative paths between the HTML, `styles/`, and `assets/` folders unchanged.
