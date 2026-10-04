# Icon

<p>
  <img src="https://raw.githubusercontent.com/sournd/assets/main/marks/sournd-icon-full.svg" alt="full" width="160">&nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/sournd/assets/main/marks/sournd-icon-small.svg" alt="small" width="80">&nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/sournd/assets/main/marks/sournd-icon-tiny.svg" alt="tiny" width="40">
</p>

## What it is

A wall of blocks, showing a plugin being built. Most slots are empty and dashed, waiting to be
filled. Three are named blocks: **FUZZ**, **COMP** and **GATE**. One is a block of faders, one a
terminal prompt where you type what you want, and one a block of dials.

The tile is light petrol <img src="https://raw.githubusercontent.com/sournd/assets/main/docs/swatches/3A97A3.svg" width="14"> `#3A97A3`
and the bricks are paper <img src="https://raw.githubusercontent.com/sournd/assets/main/docs/swatches/F3F0EA.svg" width="14"> `#F3F0EA`.
The corner radius is 22.4% of the tile. **The icon is identical in light and dark mode.**

## The three cuts

The icon is drawn three times, each for a size range. Detail that would turn to noise at a small
size is redrawn, not just shrunk.

| Cut | | Use at | What it shows |
|---|---|---|---|
| **Full** | <img src="https://raw.githubusercontent.com/sournd/assets/main/marks/sournd-icon-full.svg" width="64"> | 48px and up | The whole wall, with FUZZ, COMP and GATE written out |
| **Small** | <img src="https://raw.githubusercontent.com/sournd/assets/main/marks/sournd-icon-small.svg" width="48"> | 20 to 32px | The words become symbols: a clipped wave for fuzz, a wave between dotted thresholds for comp, a wave stopped at a line for gate |
| **Tiny** | <img src="https://raw.githubusercontent.com/sournd/assets/main/marks/sournd-icon-tiny.svg" width="32"> | 16px | A prompt and a wave: type it, hear it |

Every package picks the right cut for you: ask for the icon at a pixel size and you get the cut
made for it (see [[Using the packages]]).

## Where it goes

| Place | File |
|---|---|
| Browser tab | `web/favicon.ico` (16, 32, 48) and `web/favicon.svg` |
| iPhone and iPad home screen | `web/apple-touch-icon.png` (180px) |
| Android and installed web apps | `web/icon-192.png`, `web/icon-512.png` |
| Apps, docks, store listings | `marks/png/sournd-icon-1024.png` and down |
| Avatars and profile pictures | `marks/png/sournd-icon-512.png` |
| Next to the wordmark | Any cut, in the lockup described on [[Wordmark]] |

## Do and don't

- Do use the cut made for the size. Don't scale the full cut down to 16px.
- Do keep the tile shape and colour. Don't put the bricks on another colour or drop the tile.
- Don't rearrange, add or remove blocks, and don't add text to the icon.
- Don't add shadows, gloss, outlines or a second border.

## Files

| File | |
|---|---|
| [`marks/sournd-icon-full.svg`](https://github.com/sournd/assets/blob/main/marks/sournd-icon-full.svg) | Full cut |
| [`marks/sournd-icon-small.svg`](https://github.com/sournd/assets/blob/main/marks/sournd-icon-small.svg) | Small cut |
| [`marks/sournd-icon-tiny.svg`](https://github.com/sournd/assets/blob/main/marks/sournd-icon-tiny.svg) | Tiny cut |
| [`marks/png/`](https://github.com/sournd/assets/tree/main/marks/png) | 16 to 1024px, each size using its cut |
| [`web/`](https://github.com/sournd/assets/tree/main/web) | Favicons and app icons |
