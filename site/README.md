# Hivepod Digital Solutions website

Static company site for https://hivepoddigitalsolutions.tech. Plain HTML, CSS and one tiny script. No build step, no framework, no server, no tracking.

## Run locally

```
npx serve site -l 5173
```

Open http://localhost:5173.

## Build

There is nothing to build. Deploy the `site/` folder as is.

## Deploy

Any static host works (Cloudflare Pages, Netlify, Vercel, GitHub Pages). Set the publish directory to `site`, with no build command.

- Netlify and Cloudflare Pages read `_headers` (HSTS, CSP, nosniff, referrer policy).
- Vercel reads `vercel.json` (same headers). Set the www to apex redirect in the Vercel dashboard, not in the file, or it loops with the dashboard setting.
- GitHub Pages cannot set headers. Put Cloudflare in front, or use another host.

## DNS

Records depend on the host. Typical values (confirm against your host's dashboard):

| Host | Type | Value |
|---|---|---|
| `@` (apex) | A or ALIAS/CNAME-flattening | the host's apex target (Vercel: `76.76.21.21`; Netlify: its load-balancer IP or ALIAS to your `*.netlify.app`; Cloudflare Pages: CNAME to `<project>.pages.dev`) |
| `www` | CNAME | the host's target (Vercel: `cname.vercel-dns.com`), redirected to the apex |

Do not touch the `glassbox`, `api.glassbox`, `log.glassbox` or `anchor.glassbox` records. Glassbox runs on its own server. This site only links to it and never embeds, proxies or redirects it.

## Placeholders still to fill

Each is marked in the page with a dashed outline.

- Hivepod logo and favicon (currently the word "Hivepod" with a blue square, and a matching favicon)
- og-image 1200x630 (`og-image.png` is a simple text card to replace)
- Company contact email (home page contact and footer area, privacy page)
- CAC registration number and type, registered address (footer)
- Bluvfi app description and 3-4 feature bullets from the Google Play listing
- Glassbox screenshot and Bluvfi app screenshots
- X/Twitter and LinkedIn URLs (also add to `sameAs` in the JSON-LD in `index.html`)
- Team members and advisors, with consent, or delete the Team list in the About section
- Founder photo (optional)
- Privacy notice: data retention period
- Official Google Play badge artwork (a text button is used until then)

## Design deviation

The brief gives `--blue` (#0A0AE8) for the focus ring. That is about 2:1 against the page background, below the 3:1 needed for UI parts, so the focus ring uses `--blue-light` (#8C8CFF). Buttons and the logo mark still use `--blue`.

## Not published

Per the brief: no traction numbers, no funding, investor, customer, award or win claims, no personal contact details, no IDs, keys or IPs.
