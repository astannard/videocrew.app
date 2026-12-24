# VideoCrew.app

Static website for [videocrew.app](https://videocrew.app): the landing page that sends people to Google Play and the App Store for VideoCrew.

No build step. Serve the folder as-is (GitHub Pages, Netlify, Cloudflare Pages or any static host). `CNAME` sets the custom domain for GitHub Pages.

## Before launch

- On launch day, set `PLAY` in the `STORE` constant at the bottom of `index.html` (the address is in the comment above it). Until then the page says "coming soon". Do the same with `IOS` when the iPhone version ships.
- Confirm the contact address (`support@videocrew.app`).
- Review `privacy.html` (draft). Google Play needs a privacy policy URL.

## Files

- `index.html`: the landing page
- `privacy.html`: privacy policy (draft)
- `img/`: app and watch screenshots
- `favicon.svg`, `robots.txt`, `sitemap.xml`, `CNAME`
