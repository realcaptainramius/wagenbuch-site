# wagenbuch-site

The public page for Wagenbuch at **wagenbuch.com**. Plain static HTML, no build step.

- `wagenbuch.com`: this site, the product page
- `wagenbuch.app`: the app itself (separate private repo)
- `hunacenterprises.com`: the company, Hunac Enterprises LLC

Everything in `public/` is published. Hosted on Cloudflare Workers static assets (free plan),
set up in `wrangler.jsonc`.

## Publishing

Every push to `main` publishes to wagenbuch.com, through Cloudflare Workers Builds. No build command;
the deploy command is `npx wrangler deploy`.

## Changing a video

Each video in `public/index.html` is a link with its YouTube ID in the address and in `data-video`.
Change both. The pictures are `public/img/video-*.webp`.

## Local preview

    python3 -m http.server 8092 --directory public
