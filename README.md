# Montu Chavda — Portfolio

Personal portfolio for **Montu Chavda**, AI Consultant & Business Automation specialist —
helping businesses identify workflow problems and build practical solutions using AI,
automation, APIs, data pipelines, and custom software systems.

**Live site:** _add your Netlify URL here after deploy_

## Tech

A single, self-contained static page — no build step, no dependencies.

- `index.html` — markup, styles (inline `<style>`), and the mobile-nav script (inline `<script>`)
- `assets/og-cover.png` — social share (Open Graph) preview image
- `netlify.toml` — static hosting config (publish root, security headers)

## Run locally

Just open `index.html` in a browser, or serve the folder:

```bash
# any static server works, e.g.
python -m http.server 8080
# then open http://localhost:8080
```

## Deploy (Netlify)

1. Push this repo to GitHub.
2. In Netlify: **Add new site → Import an existing project → GitHub → this repo**.
3. Build settings:
   - **Build command:** _(leave empty)_
   - **Publish directory:** `.`
4. Deploy. Netlify serves `index.html` from the root.

After Netlify assigns a URL, update the `og:url` / `og:image` / canonical domain in
`index.html` (currently a placeholder) so link previews resolve correctly.

## Sections

Approach · Projects (Quotation Studio 3D, 3D NestView, MyNest Design Studio) ·
Capabilities · About · Contact.

## Contact

- Email: montuchavda456@gmail.com
- Phone / WhatsApp: +91 9313658109
- LinkedIn: https://www.linkedin.com/in/montu-chavda-3a2688254/

© 2026 Montu Chavda
