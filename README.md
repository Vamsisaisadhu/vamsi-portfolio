# Sadhu Lakshmi Vamsi Sai — Portfolio

A standalone static portfolio website. No build step, no dependencies — just HTML/CSS/JS in `index.html`.

## Files

```
index.html                                      The whole site (inline CSS + JS)
assets/vamsi.jpg                                Profile photo
assets/Sadhu_Lakshmi_Vamsi_Sai_Resume.pdf       Resume (download button)
README.md                                       This file
```

## Run locally

Open `index.html` in a browser, or serve it:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy: GitHub + Vercel (recommended)

1. Create a new repository on GitHub, e.g. `vamsi-portfolio` (public).
2. Upload these files to the repo root — either drag-and-drop in GitHub's web UI
   ("Add file → Upload files"), or from a terminal:

   ```bash
   git init
   git add .
   git commit -m "Portfolio site"
   git branch -M main
   git remote add origin https://github.com/<your-username>/vamsi-portfolio.git
   git push -u origin main
   ```

3. Go to [vercel.com](https://vercel.com) and sign in with GitHub.
4. Click **Add New → Project**, import the `vamsi-portfolio` repo.
5. Framework Preset: **Other**. Leave Build Command and Output Directory empty
   (it's a static site). Click **Deploy**.
6. Vercel gives you a live URL like `https://vamsi-portfolio.vercel.app`.
   Every future `git push` redeploys automatically.

Optional: in Vercel → Project → Settings → Domains, add a custom domain.

## Alternative: GitHub Pages

Repo → Settings → Pages → Source: `main` branch, `/ (root)` → Save.
Your site appears at `https://<your-username>.github.io/vamsi-portfolio/`.

## Notes

- **Contact form:** there is no backend, so the form opens the visitor's email
  app (`mailto:`) pre-filled to vamsisaisadhu@gmail.com. To receive form
  submissions directly later, connect a free form service (e.g. Formspree)
  and point the form's `action` at it.
- **Updating content:** edit `index.html` directly — all text, colours
  (`--cyan` in the `:root` CSS variables) and sections live in that one file.
- Replace `assets/vamsi.jpg` or the resume PDF (same filenames) to update them.
