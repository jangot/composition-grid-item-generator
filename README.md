# LED Wall Generator

A single-file browser tool for visualizing LED wall compositions as a PNG image.

## Usage

Open `index.html` in a browser — no build step or server required.

1. Set the canvas size (default 1920×1080).
2. Add one or more blocks, each representing an LED wall section. Configure:
   - **Width / Height** — dimensions in pixels
   - **X / Y** — position on the canvas
   - **Label** — display name
   - **Color** — base checkerboard color
3. Click **Generate** to render the composition.
4. Click **Download PNG** to save the image.

## Block rendering

Each block is drawn with:
- A checkerboard pattern based on 72×142 px cabinet cells
- Diagonal lines and a center crosshair for alignment reference
- Labels showing position, dimensions, and cabinet count

## Cell size

Cabinet cell dimensions are hardcoded:

```
CELL_WIDTH  = 72 px
CELL_HEIGHT = 142 px
```
