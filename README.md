# Vibe Wire website

The public site for Vibe Wire, a free Windows media app. The gallery shows Stable 1.7.0. Downloads open the latest published Stable release for Digital Limitations.

- `index.html` covers the app, screenshots, editions, download instructions, privacy, and support.
- `styles.css` provides the responsive layout, keyboard focus indicators, and reduced-motion styling.
- `assets/1.7.0/` contains real screenshots from the released application and installer.
- `ASSETS.md` describes the website artwork and screenshot provenance.
- `.nojekyll` serves the site directly through GitHub Pages.

The site uses static HTML and CSS with system fonts. Ko-fi is a regular link. Downloads are hosted by the public Stable GitHub repository.

## Preview locally

Run the following from this folder, then open `http://127.0.0.1:8000/`.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

## Update the site

Publish only approved Stable features and version links. Capture replacement screenshots from the corresponding release in a clean demo profile and review image metadata before publication. Publish only public-facing files and links.

Public contact [vibewire.dev@gmail.com](mailto:vibewire.dev@gmail.com).
