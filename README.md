# Bikash Kushwaha — Portfolio

**Live site → [bikash9cmd.github.io](https://bikash9cmd.github.io)**

Personal portfolio of Bikash Kushwaha, an AI engineer in Kathmandu, Nepal, who builds ML and LLM systems on AWS that are measured against baselines, guarded, and ready to roll back.

## What's on the site

| Section | Content |
|---|---|
| **Hero** | Positioning statement over animated Himalayan ridgelines drawn on `<canvas>` |
| **Selected work** | Case studies: *Bijuli* (Nepal grid demand forecasting), *Hawa* (Kathmandu air quality), *Barsha + Sodhnus* (monsoon rainfall data and RAG), *Gopya* (secure company RAG), *Surakshit* (earthquake check-in) and a privacy shield for banks |
| **Why work with me** | Working principles: measure against a baseline, design for the bad day, treat data like it belongs to someone |
| **The numbers** | Results stated as metrics, not adjectives |
| **Experience** | Roles across machine learning, AI training, data engineering and solutions architecture |
| **About & contact** | Background and how to get in touch |

Five of the six case studies link to their source repositories on [GitHub](https://github.com/bikash9cmd).

## Built with

- **One static `index.html`**: hand-written HTML, CSS and vanilla JavaScript. No framework and no build step.
- **[Lenis](https://github.com/darkroomengineering/lenis)** for smooth scrolling, plus scroll-driven reveal animations
- **Canvas-drawn ridgelines** and a subtle noise layer for the mountain theme
- **Responsive layout** with breakpoints for tablet and phone
- **SEO basics**: descriptive `<title>` and meta description
- **GitHub Pages** hosting (`.nojekyll` serves the files as-is)

## Run locally

```bash
git clone https://github.com/bikash9cmd/bikash9cmd.github.io.git
cd bikash9cmd.github.io
python3 -m http.server 8000     # then open http://localhost:8000
```

## Structure

```text
.
├── index.html       # The whole site: markup, styles and scripts
├── hero.jpg         # Hero background
├── about.jpg        # About-section portrait
├── kathmandu.jpg    # Section imagery
└── .nojekyll        # Serve files directly on GitHub Pages
```

## Deploy

Pushing to `main` publishes the site automatically through GitHub Pages.
