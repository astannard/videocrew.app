# VideoCrew.app

Static website for [videocrew.app](https://videocrew.app): the landing page that sends people to Google Play and the App Store for VideoCrew.

No build step. Serve the folder as-is (GitHub Pages, Netlify, Cloudflare Pages or any static host). `CNAME` sets the custom domain for GitHub Pages.

## Before launch

- Set the store links in the `STORE` constant at the bottom of `index.html`. `PLAY` holds a placeholder app id. Leave `IOS` empty until the iPhone version ships; filling it turns the "coming soon" badges into live App Store buttons.
- Confirm the contact address (`hello@videocrew.app`).
- Review `privacy.html` (draft). Google Play needs a privacy policy URL.

## Files

- `index.html`: the landing page
- `privacy.html`: privacy policy (draft)
- `img/`: app and watch screenshots
- `favicon.svg`, `robots.txt`, `sitemap.xml`, `CNAME`
