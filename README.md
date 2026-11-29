# Min Khant Naing — Portfolio

Static site: `index.html`, `style.css`, `script.js`, `assets/`. No build step.

## Add your photo
Save your photo as `assets/profile.jpg` (portrait, about 4:5, e.g. 800×1000). Until then a placeholder shows.

## Run locally
```bash
cd portfolio
python3 -m http.server 8000
```
Open http://localhost:8000

## Deploy
- **GitHub Pages:** push to a repo named `MinKhantNaing1999.github.io`, then Settings → Pages → deploy from `main` / root.
- **Netlify:** drag the folder onto app.netlify.com/drop.
- **Vercel:** `npx vercel` in the folder (framework: Other).
