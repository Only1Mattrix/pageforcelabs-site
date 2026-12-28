# pageforcelabs.com

The PageForce Labs marketing site: plain HTML and CSS, no build step.

## Files
- `index.html` - the whole site (one page)
- `styles.css` - styles, using the PageForce brand colors and fonts
- `404.html` - shown for missing pages
- `_headers` - security and caching headers for Cloudflare Pages
- `assets/` - fonts (SIL OFL, see `assets/fonts/OFL-LICENSES.txt`), logos and images

## Preview locally
    py -m http.server 8000
then open http://localhost:8000

## Deploy
Cloudflare Pages, connected to this GitHub repo. Framework preset: **None**,
build command: *(empty)*, output directory: `/`. Every `git push` publishes.
