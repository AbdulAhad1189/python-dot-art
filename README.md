# python-dot-art

Turn any photo into an animated dot-matrix video using Python and NumPy.
No machine learning involved, just math, a grid, and a few sine waves.

![demo](demo.gif)

## What it does

- Converts a photo into a grid of round, anti-aliased dots
- Dot size follows brightness, so lighter areas get bigger dots
- Animates the grass with a gentle sway
- Adds soft sun glow and light rays
- Exports a seamless looping MP4

## How it works

1. **Downsample** the image to a small grid (one cell per dot).
2. **Draw a dot per cell** using each pixel's distance from its cell center.
3. **Sway** the lower part of the image by shifting each dot's sampled column with sine waves.
4. **Brighten** with gamma correction and a brightness multiplier.
5. **Add sunlight** with an exponential falloff from the sun position, plus rays built from polar coordinates.
6. **Render** all frames and save them as a video.

The frequencies are whole numbers, so the last frame flows back into the first and the video loops without a jump.

## Run it

**In Google Colab (easiest)**
1. Open `dotscape.ipynb` in Colab.
2. Upload your image in the left sidebar and set the file name in the load cell.
3. Run all cells in order. The video appears below the last cell.

**Locally**
```bash
pip install -r requirements.txt
```
Then run the notebook in Jupyter, or copy the code into a script.

## Settings to play with

| Setting | What it changes |
|---|---|
| `COLS` | Dot count. Lower is chunkier, higher is finer. |
| `BRIGHTNESS`, `GAMMA` | Overall lightness of the image. |
| `GAP_GLOW` | How bright the space between dots is. |
| `SUN`, `SUN_GLOW`, `SUN_RAYS` | Position and strength of the sunlight. |
| `FRAMES`, `FPS` | Length and smoothness of the loop. |

## Built with

Python, NumPy, Pillow, imageio

## Credits

Photo: [name of photographer or source, link]

## License

MIT
