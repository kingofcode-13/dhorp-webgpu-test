# Dhorp WebGPU Test

A browser stress test that uses WebGPU and scores your CPU, memory, GPU and on-screen particle rendering out of 1000, then gives an overall average.

**Live page:** enable GitHub Pages for this repository (Settings → Pages → Deploy from a branch → `main` / root).

## What it tests

| Test | What it does | Time |
| --- | --- | --- |
| CPU | Heavy maths on every available thread (up to 32) using Web Workers | ~30 s |
| Memory copy | Copies large blocks of memory back and forth | ~4 s |
| GPU | Repeated shader work on WebGL, ramping up load | ~30 s |
| Particles | Draws more moving dots until the frame rate drops below 30 fps | varies |

Each test is saved as soon as it finishes, so results survive a reload if the page crashes later.

## How to run it

1. Plug in your device and close heavy apps.
2. Open the page and press **Start test**.
3. Keep the tab open and in front. Switching tabs stops the run.
4. Press **Stop** at any time; finished scores are kept.

## Important notes

- A computer under this load can get hot, loud and laggy. Stop if it becomes uncomfortable.
- Scores use Dhorp's own reference points, not an official standard. Compare results only between runs of this same tool.
- Browser, power mode, background processes and drivers all affect results.
- The page runs entirely in your browser. Nothing is uploaded and no data is collected.

## Development

It is a single `index.html` file with no build step or dependencies.

