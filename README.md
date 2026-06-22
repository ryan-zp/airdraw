# airdraw

A frictionless trackpad writing & drawing app. **Just glide to write — no clicking.** It runs entirely in a single HTML file, in your browser, with no build step and no server.

> The whole point: a trackpad only senses touch + press, so "drawing without pressing" means the pen follows your cursor and you use light gestures to switch modes — keeping the dominant action (writing) effortless.

## Try it

- **Live:** enable GitHub Pages for this repo (Settings → Pages → deploy from `main`/root), then open the published URL.
- **Local:** download and open `index.html` in any modern browser. That's it.

## Gestures & controls

| Action | How |
| --- | --- |
| Draw | Just move the cursor (pen is down by default) |
| Toggle draw / pen-up | Tap a second finger (or click / two-finger tap) |
| Erase | Hold **Space** and move (band eraser, or whole-stroke with **Magic**) |
| Resize brush | Pinch, or **←** / **→** (also the size slider) |
| Pan / zoom | **H** for Pan mode — drag to move, pinch to zoom. Two-finger scroll pans anytime. **+ / −** zoom, **0** resets |
| Type / paste text | **Type** button, or **⌘V** to paste as handwriting. Double-tap text to edit |
| Editor | Type **and** draw on one surface (Type / Draw switch); **⌘Enter** = done |
| Undo / redo | **S** / **W** (also **↓** / **↑**, and ⌘Z / ⇧⌘Z) |
| New / Open / rename | Toolbar — every drawing auto-saves; **Open** shows a gallery |
| Export | **PNG** button |

## Features

- Pressure-free, glide-to-write drawing with smoothed strokes
- Band eraser + "magic" whole-object eraser
- Handwriting text (paste or type) with an inline multi-line editor that also draws
- Pan / zoom infinite-canvas
- Multiple drawings with thumbnails, auto-save, rename, and PNG export
- Light/handwritten aesthetic, keyboard shortcuts throughout

## Tech & privacy

Vanilla JavaScript + `<canvas>`. No dependencies or tracking. Your drawings are stored **locally in your browser** (`localStorage`) — they're private to that browser and never uploaded. Use **PNG** export for portable backups.

The handwriting font ([Caveat](https://fonts.google.com/specimen/Caveat)) loads from Google Fonts when online; offline it falls back to a system cursive.

## License

[MIT](LICENSE)
