# Nehal Garg · Portfolio

A static, single-page portfolio site: plain HTML, CSS and JavaScript, with no build step.

## Structure

```
index.html   the whole site: markup, styles and scripts
resume.pdf   linked from the nav and footer
assets/      images and looping videos for case studies and galleries
```

## Run locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Sections

- **Hero**: intro, portrait and stats
- **Selected work**: ROMS and Ride Easy case studies (opened with `#roms` and `#ride-easy`)
- **More projects**: grid of cards that open a dialog with the full screens
- **Experience**: a timeline that fills as you scroll
- **Brand & social**: agency campaign galleries
- **Contact**

## Deploy

The folder can be served as-is from any static host, such as GitHub Pages, Netlify or Vercel.
