# PSGC NetSuite Pre‑Sales Brief Builder (GitHub Pages)

This is a lightweight, **no-backend** tool to:
1) Capture prospect requirements,
2) Generate a reusable **ChatGPT prompt**,
3) Paste the returned HTML,
4) Produce a **shareable view link** that renders the brief.

## Files
- `index.html` — builder UI
- `viewer.html` — renders the shared brief from the URL hash payload

## How to use
1. Open `index.html` in a browser.
2. Fill in prospect info → **Generate Prompt** → copy to ChatGPT.
3. Paste ChatGPT’s HTML into **Prompt Results** → Render Preview.
4. Click **Create View Link** → copy/share.

## Deploy with GitHub Pages (recommended)
1. Create a repo (e.g., `psgc-briefs`).
2. Upload `index.html` and `viewer.html` to the repo root.
3. In GitHub: **Settings → Pages → Build and deployment**
   - Source: Deploy from a branch
   - Branch: `main` / root
4. Your site becomes: `https://<org>.github.io/<repo>/index.html`

## Important limitation
The view link stores HTML in the URL hash. Very large briefs may exceed URL limits in some browsers.
If that happens, use **Download HTML** and host the file (or commit it to the repo) instead.
