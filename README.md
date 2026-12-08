# Alma Design Floral: website proposal (private preview)

Static site, no build step. `index.html` contains every page, image and script.

Deploy on Vercel:
- CLI: `npx vercel deploy --prod` from this folder (Framework preset: Other, no build command).
- Or push this folder to a GitHub repo and import it at vercel.com/new.

Kept out of search engines (`noindex` header, `robots.txt`). For a private link, turn on
Vercel Deployment Protection (Project Settings > Deployment Protection).
