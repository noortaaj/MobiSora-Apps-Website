# MobiSora Apps website

Plain static site (HTML + CSS, no build step) for the MobiSora Apps developer account.

| Page | Path |
|---|---|
| Home (all apps) | `/` |
| WhatSaga Status Splitter landing page | `/apps/status-splitter/` |
| How-to guide (search traffic) | `/guides/split-long-video-for-status/` |
| Privacy policy (use this URL in Play Console) | `/apps/status-splitter/privacy/` |
| Terms of use | `/apps/status-splitter/terms/` |
| About & contact | `/about/` |

## Before going live
1. **Domain.** Every page uses `https://mobisora-apps.vercel.app` for canonical links, the sitemap and structured data. If you move to your own domain later, replace it everywhere:
   `grep -rl mobisora-apps.vercel.app . | xargs sed -i "s#mobisora-apps\.vercel\.app#YOURDOMAIN#g"`
2. **Contact email.** The site shows `support.mobisora@gmail.com` (privacy, terms, about pages and structured data).
3. **app-ads.txt.** AdMob wants `/app-ads.txt` on the developer website set in Play Console. Copy the line from AdMob › Apps › app-ads.txt into a file named `app-ads.txt` here.
4. **The app.** Point `PRIVACY_URL`, `TERMS_URL` and `SUPPORT_EMAIL` in `app/src/main/java/com/mobisora/statussplitter/core/util/Intents.kt` at this site.

## After going live
- Set the website in Play Console › Store settings (developer page) and in the app's store listing contact details.
- Add the site to Google Search Console, verify it, and submit `/sitemap.xml`.

## Adding another app
Copy `apps/status-splitter/` to `apps/<new-app>/`, change the text, images and the Play `id=`, add a card on the home page, and add the new URLs to `sitemap.xml`.

## Hosting
Works on any static host. `vercel.json` is included for Vercel (clean URLs, trailing slashes, asset caching). GitHub Pages, Netlify and Cloudflare Pages work too; they serve `404.html` automatically.
