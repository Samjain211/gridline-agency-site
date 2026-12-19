# Gridline Creative website

Responsive static site for Gridline Creative, a Bangladesh-based advertising agency. Plain HTML, CSS and JavaScript, no build step.

Live site: https://gridline-creative.pages.dev/ (Cloudflare Pages, deploys from `main`)
Mirror: https://samjain211.github.io/gridline-agency-site/ (GitHub Pages, deploys from `main`)

## Structure

- `index.html` — the running site. Fully self-contained: inline CSS/JS, portfolio data in the `projects` array in-script.
- `portfolio.html` — retired old version; now redirects to `/#work`. `styles.css` and `script.js` are kept for history only and are not loaded by the running site.
- `assets/portfolio/graphic/` — portfolio images; `assets/portfolio/video/` — MP4 clips with `-poster.svg` posters.
- `404.html`, `robots.txt`, `sitemap.xml` — standard site files.

## Publishing updates

Work on a branch, check the Cloudflare Pages preview deployment, then merge to `main` to publish. Never edit `main` directly for unreviewed changes.

## Pending setup

- Custom domain: once purchased, attach it in Cloudflare Pages and replace `gridline-creative.pages.dev` in `index.html` (canonical/OG), `robots.txt`, `sitemap.xml` and `portfolio.html`.
- Contact form backend: the form currently opens the visitor's email app (mailto). To enable direct sending, create a free Formspree/Web3Forms/Tally form and paste its endpoint into `FORM_ENDPOINT` in `index.html`.

## Contact

Email: samjain3824@gmail.com
WhatsApp: +8801875403984
Facebook: https://www.facebook.com/gridlinebd
Behance (Sam Jain): https://www.behance.net/sompod21

The transparent, high-resolution logo is `gridline-mark.png`; the original supplied image is retained as `gridline-mark.jpg`.
