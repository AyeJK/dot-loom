# Dot Loom

Make halftone dot art from noise fields, text, images and video. Pick a dot shape, a square or hex grid, a palette and a color mode, animate it, and export a PNG, an SVG or a video clip.

Everything is drawn with the plain Canvas 2D API, so it runs in any current browser without WebGL.

![Dot Loom with the Carnival scene](docs/screenshot.png)

![Press Proof: three ink screens printed over each other on paper](docs/proof.png)

![DOT LOOM set in dots on a hex grid](docs/text.png)

**[Open Dot Loom](https://dot-loom.vercel.app)**. No install, no account, nothing uploaded.

## Run your own

Dot Loom is one HTML file with no build step and no dependencies. Your images and videos never leave your browser. Pick one of these.

### 1. Deploy to Vercel

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2FAyeJK%2Fdot-loom&project-name=dot-loom&repository-name=dot-loom)

This copies the repo to your GitHub and deploys it as a static site. There is nothing to configure.

### 2. GitHub Pages

Fork this repo, then in your fork go to **Settings → Pages**, choose **Deploy from a branch**, and pick `main` and `/ (root)`. It will be at `https://<you>.github.io/dot-loom/`.

### 3. Open the file

Download [`index.html`](index.html) and open it in Chrome, Edge, Firefox or Safari. To serve it locally instead:

```sh
python -m http.server 8000
# then open http://localhost:8000
```

The fonts load from Google Fonts, so the first load needs a connection. Without them the text source falls back to system fonts.

## Using it

**Source.** Start from one of ten **Scenes**, each a noise field paired with a screen and palette, or pick a field directly: Fill, Even, Nebula, Skyline, Cloudbank, Rainfall, Drips, Bloom, Swell, Horizon, Static or Vortex. Detail scales the field and the seed rerolls it. Type **Text** (up to 60 characters, Enter for a new line) in a poster mono, condensed or display serif face, with softness to feather the edges into graded dots and texture to break up the fill. Or **Upload** an image or video. You can also drop a file on the canvas or paste an image.

**Screen.** Six dot shapes (circle, square, diamond, hexagon, ring, line), a square or hex grid, cell size, screen angle, smallest and largest dot, size jitter and random dropout.

**Tone.** Contrast, brightness, a cutoff below which cells stay empty, invert, a fade toward the bottom, top or edges, and optional ghost dots in the empty cells.

**Color.** Five modes:

| Mode | What it does |
|---|---|
| **Scatter** | Each dot picks a random palette color |
| **Patches** | Colors gather in drifting patches that mix at the borders |
| **Ramp** | Tone runs through the palette in order, first color in faint areas, last in dense ones |
| **Image** | Dots take the color of the upload beneath them |
| **Inks** | The first three colors print as separate screens at 15°, 75° and 0°, like process inks. Light backgrounds multiply, dark ones add light |

Ten built-in palettes. Edit any color, add up to eight, and set the background.

**Motion.** Flow speed moves the noise field over time. Color shimmer makes dots in Scatter and Patches change color now and then.

**Canvas.** Fill the stage, or fix the shape at 3:2, 16:9, 1:1, 4:5, 9:16 or the upload's own ratio. Exports use the same shape.

### Keyboard shortcuts

| | |
|---|---|
| **Space** | Pause or play |
| **R** | Reroll the seed |
| **S** | Save a PNG |
| **V** | Save an SVG |
| **O** | Open an image or video |
| **Ctrl/⌘ + V** | Paste an image |

Shortcuts are ignored while you're typing in a field.

### Export formats

| Format | What you get |
|---|---|
| **PNG** | The current frame at 1600, 3200 or 4800 px on the long edge |
| **SVG** | A 1600 px vector file with one path per color, ready for Illustrator, Figma or a plotter |
| **WebM / MP4** | A 3, 5 or 10 second recording of the canvas. WebM where the browser can record it, otherwise MP4 (Safari) |
| **Config JSON** | Every setting, to copy, share and paste back in later |

The dot layout scales with the canvas, so every export size matches the preview. Your settings are kept in your browser's local storage.

## How it works

- The source is a function that returns a brightness from 0 to 1 for any point: a noise field built from hashed value noise and fBm, text drawn into a hidden canvas and blurred for softness, or an image or video frame scaled into a small canvas.
- A grid of cells (square or hex, rotated by the screen angle) is laid over the canvas. Each cell reads the source at its center, applies tone and fade, and turns the result into a dot size between the smallest and largest dot.
- Dots are bucketed by color, and each color is filled as one `Path2D`. The SVG export writes those same buckets as one `<path>` per color.
- Inks mode runs the grid three times at different angles, one per channel, and composites them with multiply or screen.
- No build step, no frameworks, no analytics.

## License

[MIT](LICENSE)
