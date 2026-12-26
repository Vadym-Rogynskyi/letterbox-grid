# Letterbox Grid

Find as many words as you can in sixteen letters. Drag through neighbors, race the clock, then see everything you missed.

**Live site:** https://vadym-rogynskyi.github.io/letterbox-grid/

![Screenshot of Letterbox Grid](cover.jpg)

## What it does

- Every possible word found instantly for each grid
- Three-minute race, untimed and daily grids
- Rates you against the maximum score
- Shows the path of each missed word
- Works by dragging, tapping or typing

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
