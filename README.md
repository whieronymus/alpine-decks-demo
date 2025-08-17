# Alpine Decks — GitHub Pages Demo

This is a **lightweight, multi‑page static site** for a deck‑building contractor demo.
It’s designed to host on **GitHub Pages (Project Page)** and stay separate from your `USERNAME.github.io` user site.

## What’s included
```
/ (repo root)
├── index.html        # Home (hero, services, gallery teaser)
├── services.html     # Compact services overview
├── gallery.html      # 6‑image gallery
├── contact.html      # Call / Text buttons (no backend)
├── styles.css        # Minimal CSS using Alpine color palette
├── .nojekyll         # Prevents Jekyll processing on Pages
└── images/
    ├── logo1.png          # Optimized 256px header logo
    ├── img01-...jpg ...         # Project photos (optimized)
    └── ...
```

**Phone/SMS in header:** `+1 (509) 701-9568` (click‑to‑call + prefilled SMS)

## Deploy (Project Page)
1. Create a new repo (e.g., `alpine-decks-demo`) — different from your `USERNAME.github.io`.
2. Upload all files at **repo root** (keep `/images/` folder intact).
3. In **Settings → Pages**, set **Source: `main` / root**.
4. Your site will publish at `https://USERNAME.github.io/REPO-NAME/`.

> All links are **relative**, so the site works under `/REPO-NAME/` without extra configuration.

## Customize
- Replace gallery images in `/images/` (keep filenames or update the `<img>` paths).
- Swap hero image by putting your preferred file first in `/images/` and updating the `index.html` hero `<img>` source.
- Colors are defined in `styles.css` under `:root` as `--red`, `--yellow`, `--teal`, `--wood`, `--bg`, etc.

## Optional upgrades (still static-friendly)
- **Contact form (Formspree)** — add a simple form to `contact.html`:
  ```html
  <form action="https://formspree.io/f/your-id" method="POST">
    <label>ZIP <input name="zip" required></label>
    <label>Phone <input name="phone" required></label>
    <button type="submit">Request Estimate</button>
  </form>
  ```
- **Scheduler (Calendly/Cal.com)** — embed their inline widget in `contact.html` inside a fixed‑height `<div>` to avoid layout shift.

## Troubleshooting
- **404s or broken links:** Ensure *Pages Source* is **main / root**; confirm files are at repo root.
- **CSS not loading:** Verify `styles.css` sits next to `index.html` (root) and your links are relative `./styles.css`.
- **Logo too large:** The included `images/logo1.png` is optimized to ~6 KB. Overwrite with another small PNG/WebP if needed.
- **Jekyll interference:** `.nojekyll` must be present at the repo root (content can be empty).

---

© Alpine Decks (Demo). For internal preview and client mockup use.
