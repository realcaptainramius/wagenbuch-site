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

## The iPhone pictures

`public/img/iphone-*.webp` are simulator screenshots (1206x2622, scaled to 720 wide; the frame is CSS). To retake them,
run `marketing/demo-stack.sh up` in the app repo, load `marketing/seed_filter.py`, and point the unmodified app at
`http://localhost:8095` under Advanced. Set the clock with `xcrun simctl status_bar booted override --time 9:41`.

## Local preview

    python3 -m http.server 8092 --directory public
