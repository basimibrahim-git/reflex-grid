# Reflex Grid

Reaction game on a 4x4 grid: hit green tiles before they fade, never touch red. Single HTML file.

**Play:** https://basimibrahim-git.github.io/reflex-grid/

Plain HTML canvas and JavaScript in a single `index.html` file. No dependencies, no build step, no assets.

## How to play

- **Hit green tiles** before their timer bar runs out. Use the mouse, touch, or the keyboard block `1234 / QWER / ASDF / ZXCV`, which maps to the grid.
- **Never hit a red tile.** Red tiles fade by themselves.
- A missed green tile or a red hit costs a life. You have 3.
- Every 10 hits in a row raises the points per hit.
- Tiles appear faster and fade sooner as the score climbs.

The best score is saved in the browser's local storage. Sound starts after the first click or key press.

## Run locally

Download `index.html` and open it in any modern browser.

## License

[MIT](LICENSE)
