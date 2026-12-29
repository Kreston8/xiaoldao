# 小灵岛 website

Static HTML for **https://xiaoldao.kreston8.xyz/** — the project page linked from
[kreston8.xyz](https://kreston8.xyz).

## Files

```text
docs/
  index.html          English page
  zh/index.html       Chinese page
  CNAME               custom domain written by GitHub Pages
  assets/
    site.css          one stylesheet for both pages
    icon.svg          launcher icon, same geometry as the app's ic_launcher_foreground.xml
    og.jpg            social preview (1200 x 630)
    shot-island.jpg / shot-cards.jpg / shot-permissions.jpg   the three screenshots on the page
    card-*.jpg                                                top strip of each light card shot, used by the Cards grid
    shot-message/alarm/call/todo.jpg                          remaining light card shots (READMEs and the hero)
```

There is no build step and no dependency: `docs/` is uploaded to GitHub Pages as-is by
`.github/workflows/pages.yml` on every push that touches `docs/**`.

Everything is relative (`assets/site.css`, `../assets/icon.svg`), so the same files also work
at `https://kreston8.github.io/xiaoldao/` before the custom domain resolves.

## Custom domain

One DNS record in Cloudflare for `kreston8.xyz`:

| Type | Name | Target | Proxy |
|---|---|---|---|
| `CNAME` | `xiaoldao` | `kreston8.github.io` | **DNS only** |

Why DNS only: GitHub Pages terminates TLS for the custom domain itself. A proxied (orange cloud)
record hides the GitHub Pages host and the certificate cannot be issued until the proxy is off.

After the record exists:

1. Repository → Settings → Pages → **Source: GitHub Actions**.
2. The workflow deploys and Pages verifies the domain.
3. Settings → Pages → **Enforce HTTPS** turns on once the certificate is ready (usually minutes).

No extra cost: the subdomain is inside the domain you already own, DNS is part of Cloudflare's
free tier, and GitHub Pages is free for a public repository.

## Editing

- Text: edit the two `index.html` files. Both pages carry the same sections in the same order.
- Look: edit `assets/site.css`; the dark page palette still follows the app's own theme.
- Screenshots: the page shows the light-launcher shots. `assets/shot-*.jpg` are the full 786×1704
  captures (the Screens figures and the hero phone); `assets/card-*.jpg` are 786×300 crops of the
  matching shot for the Cards grid. Replace files, keep the names — no HTML edit needed.
- Social image: replace `assets/og.jpg` (1200 x 630).

## If you later prefer /xiaoldao/ on the main site

Subdomain and subpath cost the same and look alike; the difference is who deploys. To move to
`kreston8.xyz/xiaoldao/` the main site has to serve these files under that path, which means the
`my-blog` deploy has to copy `docs/` into its `dist/xiaoldao/` before `wrangler deploy`.
Nothing in this folder would need to change except the `canonical` / `og:url` links.
