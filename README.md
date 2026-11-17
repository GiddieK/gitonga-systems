# Gitonga Systems — Website

The marketing site for Gitonga Systems. Plain HTML + CSS, no build step, so it is easy to edit and fast to host.

## Structure
```
index.html      the page content
css/style.css   all styles (design tokens are at the top, under :root)
assets/         images
```

## Preview locally
Just open `index.html` in a browser. Or run a tiny local server so paths behave exactly like production:
- Node:   `npx serve`
- Python: `python -m http.server 8000`  → visit http://localhost:8000

## Where to edit
- **Text and sections** → `index.html`
- **Colours, fonts, spacing, layout** → `css/style.css` (change the tokens under `:root` first)
- **Images** → `assets/`

## Git workflow
```bash
git checkout -b feature/my-change    # work on a branch
# ...make edits...
git add -A
git commit -m "Describe the change"
git checkout main
git merge feature/my-change          # fold it back in
```

## Deploy to Cloudflare Pages
1. Create a GitHub repo and push:
   ```bash
   git remote add origin https://github.com/GiddieK/gitonga-systems.git
   git push -u origin main
   ```
2. Cloudflare dashboard → **Workers & Pages → Create → Pages → Connect to Git** → pick the repo.
3. Build settings: **Framework preset = None**, **Build command = (blank)**, **Output directory = `/`**.
4. Deploy. Then add the custom domain **gitongasystems.co.ke** under the project's *Custom domains*.

After that, every `git push` to `main` redeploys the site automatically.
