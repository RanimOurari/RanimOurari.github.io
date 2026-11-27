# Ranim Ourari — Portfolio

A single-page, terminal-themed portfolio. Plain HTML/CSS/JS — no build step, no framework, no trackers, no external assets besides the Google Fonts stylesheet.

## Run locally

Just open `index.html` in a browser, or serve it so relative paths behave exactly like they will in production:

```powershell
# from this folder
python -m http.server 8000
# then visit http://localhost:8000
```

## Deploy with GitHub Pages (GitHub Student Developer Pack)

1. Create a new GitHub repository (e.g. `portfolio` or `<username>.github.io` for a root domain).
2. Push this folder's contents to it:
   ```powershell
   git init
   git add .
   git commit -m "Initial portfolio"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo>.git
   git push -u origin main
   ```
3. In the repo on GitHub: **Settings → Pages → Source → Deploy from a branch**, branch `main`, folder `/ (root)`.
4. Your site will be live at `https://<your-username>.github.io/<repo>/` (or `https://<your-username>.github.io/` if the repo is named `<username>.github.io`).
5. Optional: with the Student Pack you get a free custom domain via Namecheap (`.me` domain) — once registered, add a `CNAME` file in this folder containing just the domain, and set up the DNS records GitHub Pages documents.

## Updating content

All content lives directly in `index.html`, grouped by section (`#about`, `#experience`, `#projects`, `#skills`, `#education`, `#contact`). Colors, spacing and the terminal-window component are in `css/style.css` under the `:root` and `:root[data-theme="light"]` token blocks. Interactivity (theme toggle, mobile nav, scroll reveal, the typed-role effect) is in `js/main.js`.

## Notes on what was deliberately left out

- No phone number or salary expectation on the page — contact is via email, LinkedIn, and GitHub only, to avoid scraping/spam exposure on a public page.
- No CV/PDF download — the PDF resume in the source material had slightly stale wording (availability date, language levels) compared to the latest profile data, so the page is the single source of truth instead of distributing a second, divergent document.
