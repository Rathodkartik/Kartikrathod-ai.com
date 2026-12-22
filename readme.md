# Kartik AI Suite — Launch Guide

## 1. Host Free in 2 Minutes
- **Netlify Drop (easiest):** Go to https://app.netlify.com/drop and drag this entire folder onto the page. You get a live `https://...netlify.app` link instantly.
- **GitHub Pages:** Upload these files to a public GitHub repo → **Settings → Pages** → Deploy from `main` branch.
- **Vercel / Firebase Hosting:** Deploy the folder as a static site.

## 2. Update Your Domain
Replace `https://your-domain.com/` in `robots.txt` and `sitemap.xml` with your real live URL.

## 3. Submit to Google Search
1. Go to **Google Search Console** (https://search.google.com/search-console).
2. Add your live website URL and verify ownership.
3. Open **Sitemaps**, submit `sitemap.xml`, and click **Request Indexing** on your homepage.

## Security Tip
Do **not** hardcode a private Gemini API key inside `index.html` when publishing publicly. Leave the key empty so visitors can use the built-in multi-tool AI or enter their own key locally, or route requests through a small backend/serverless function.
