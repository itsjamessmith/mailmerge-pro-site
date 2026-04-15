# MailMerge-Pro Marketing Website

Marketing website for the **MailMerge-Pro** Outlook add-in — a free, open-source, enterprise-grade mail merge solution for Microsoft 365.

🌐 **Live site:** [https://itsjamessmith.github.io/mailmerge-pro-site/](https://itsjamessmith.github.io/mailmerge-pro-site/)

## Tech Stack

- Pure HTML5, CSS3, JavaScript — no frameworks
- Mobile responsive
- Fast loading (<2s)
- Hosted on GitHub Pages

## Structure

```
├── index.html      — Main marketing page (single-page with anchor sections)
├── privacy.html    — Privacy Policy
├── terms.html      — Terms of Use
├── support.html    — Support & Help
├── style.css       — All styles
├── script.js       — Smooth scroll, FAQ accordion, scroll animations
├── assets/
│   ├── favicon.svg — SVG favicon
│   └── og-image.html — OG image specification
└── README.md       — This file
```

## Local Development

Simply open `index.html` in a browser, or use any static file server:

```bash
# Python
python -m http.server 8000

# Node.js
npx serve .
```

## Deployment

This site is deployed via GitHub Pages from the `main` branch root (`/`).

Any push to `main` will automatically redeploy.

## License

MIT — Free and open source.
