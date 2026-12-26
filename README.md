# wagenbuch-site

The public page for Wagenbuch at **wagenbuch.com**. Plain static HTML, no build step.

- `wagenbuch.com`: this site, the product page
- `wagenbuch.app`: the app itself (separate private repo)
- `hunacenterprises.com`: the company, Hunac Enterprises LLC

Everything in `public/` is published. Hosted on Cloudflare Workers static assets (free plan),
set up in `wrangler.jsonc`.

## Publishing

First published 2026-12-26 by direct upload. A push to `main` does not publish until the repo is
connected in Cloudflare: Workers & Pages > wagenbuch-site > Settings > Builds > Connect.

## Changing a video

Each video in `public/index.html` is a link with its YouTube ID in the address and in `data-video`.
Change both. The pictures are `public/img/video-*.webp`.

## Local preview

    python3 -m http.server 8092 --directory public
