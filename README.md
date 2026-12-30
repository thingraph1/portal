# thingraph.site

The Thingraph company website: what we build (apps, the x-viewer SDK, open-source projects) and how to reach us.

Plain HTML and CSS, no build step, no JavaScript, no third-party requests (no Google Fonts, analytics or CDNs),
so it passes a strict Content Security Policy and needs no cookie banner.

```
index.html            English home page (default)
zh/index.html         Chinese home page
404.html
assets/css/site.css   all styles; colors are CSS variables at the top
assets/img/           screenshots (WebP), logo mark, wordmark sprite, social image (og.jpg), WeChat QR code
_headers              security and cache headers for Cloudflare Pages (GitHub Pages ignores it)
CNAME                 custom domain for GitHub Pages
```

## Preview

```sh
python3 -m http.server 8000     # then open http://localhost:8000
```

## Editing

- Both pages have the same structure. When you change one, change the other.
- The numbers in the hero (installs, stars, downloads) are written by hand; the comment above them says where
  they come from. Update them every few months.
- Screenshots are rendered from the public sample files in
  [dwg-viewer-example](https://github.com/thingraph1/dwg-viewer-example) and the BIM Viewer demo. Keep images under
  ~150 KB (WebP, 1200–1600 px wide).
- No inline `style="..."` attributes or inline scripts: the Content Security Policy in `_headers` blocks them.

## Deploy

**GitHub Pages** (current): Settings → Pages → Source: *Deploy from a branch*, `main`, folder `/ (root)`.
The custom domain comes from `CNAME`.

**Cloudflare Pages** (planned, see the domain plan): create a Pages project connected to this repository with no
build command and output directory `/`. `_headers` then applies the security and cache headers.
