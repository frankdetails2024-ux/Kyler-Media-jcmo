# Front Line Media

Website for Front Line Media, car and truck videography.

It is a plain static site with no build step:

- `index.html`: the whole site (home, gallery, pricing slider, Q&A)
- `video/`: videos and pictures on the home page
- `gal/`: videos and pictures in the gallery
- `_headers`: caching rules for Cloudflare Pages

## Preview

Run `python3 -m http.server` in this folder and open http://localhost:8000.

## Cloudflare Pages

Connect this repository with no build command and `/` as the output directory.
Each file must stay under 25 MB.
