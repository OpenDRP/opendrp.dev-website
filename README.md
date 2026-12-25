# OpenDRP website

Static files for [opendrp.dev](https://opendrp.dev/). The site introduces the
platform, links to the demo and documents installation of
[OpenDRP 0.12.2](https://github.com/OpenDRP/opendrp/releases/tag/v0.12.2).

## Local preview

From the repository root, use Node.js and npm to rebuild the checked-in CSS.
Serve the root over HTTP so that absolute asset paths resolve correctly.

```sh
npm ci --no-audit --no-fund
npm run build:css
python -m http.server 8000 --bind 127.0.0.1
```

Open <http://127.0.0.1:8000/>. Check both pages on a phone and desktop,
including the font and license links. Keep the install tag, product links,
structured data and both preview URLs in sync. The social card is a
1200 × 630 PNG using Inter. Use a new filename when changing the card.

## Scope and feedback

The [platform licensing guide](https://github.com/OpenDRP/opendrp/blob/v0.12.2/LICENSING.md)
describes the product. It does not license this website as a whole.
See [website notices](notices.html) and [full license texts](assets/licenses/)
for the site's fonts, CSS and inline icons. Existing rights remain unchanged.

Report documentation or website issues in the
[main project](https://github.com/OpenDRP/opendrp/issues).
