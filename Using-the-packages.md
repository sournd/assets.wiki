# Using the packages

The kit installs as a package in every language we build with. Every package gives you the same
four things: the tokens, a path to any file, the wordmark for a theme, and the right icon cut for a
pixel size. Nothing is built on install: every file is ready in the repository.

## Install

| Where | Install | Read the tokens |
|---|---|---|
| Node, Vite, the browser | `npm install github:sournd/assets` | `import { tokens } from '@sournd/assets'` |
| PHP, Laravel | Composer `vcs` repository, `sournd/assets` | `Sournd\Assets\Assets::tokens()` |
| Python | `pip install git+ssh://git@github.com/sournd/assets.git` | `sournd_assets.tokens()` |
| Swift (iOS, macOS) | Swift Package Manager: `git@github.com:sournd/assets.git` | `SourndAssets.tokens` |
| Rust | `sournd-assets = { git = "ssh://git@github.com/sournd/assets.git" }` | `sournd_assets::TOKENS_JSON` |
| Figma, Tokens Studio | Import `tokens/dtcg/core`, `light` and `dark` | Variables, Light and Dark modes |

Every package has the same helpers: the tokens, a path to any file, the wordmark for a theme and the
right icon cut for a pixel size. Examples for each are at the end of this page.

## Tokens

| File | For |
|---|---|
| [`tokens/tokens.json`](https://github.com/sournd/assets/blob/main/tokens/tokens.json) | Every value above, with notes on use. The source for everything else. |
| [`tokens/tokens.css`](https://github.com/sournd/assets/blob/main/tokens/tokens.css) | CSS custom properties, `--sournd-*`, light, dark and system dark |
| [`tokens/dtcg/`](https://github.com/sournd/assets/blob/main/tokens/dtcg) | Design Tokens format: `core`, `light`, `dark` (Figma variables, Tokens Studio, Style Dictionary) |

## Examples

<details><summary><b>Node, Vite, the browser</b></summary>

```js
import { tokens, mark, icon, path } from '@sournd/assets';
import '@sournd/assets/fonts.css';
import '@sournd/assets/tokens.css';

tokens.colour.petrol.light;   // '#3A97A3'
mark('dark');                  // path to the dark wordmark
icon(32);                      // the small cut
```

```html
<button style="background: var(--sournd-btn-primary-rest); color: var(--sournd-btn-primary-text);
               border-radius: var(--sournd-radius-control); height: var(--sournd-height-primary);
               font: 500 15px var(--sournd-font-ui)">Browse the shop</button>
```
</details>

<details><summary><b>PHP, Laravel</b></summary>

```json
"repositories": [{ "type": "vcs", "url": "git@github.com:sournd/assets.git" }],
"require": { "sournd/assets": "dev-main" }
```

```php
use Sournd\Assets\Assets;

Assets::tokens()['colour']['petrol']['light'];  // '#3A97A3'
Assets::mark('dark');
Assets::icon(32);
Assets::path('web/favicon.ico');
```
</details>

<details><summary><b>Python</b></summary>

```python
import sournd_assets as brand

brand.tokens()["colour"]["petrol"]["light"]  # '#3A97A3'
brand.mark("dark")                           # pathlib.Path
brand.icon(32)
brand.path("web/favicon.ico")
```
</details>

<details><summary><b>Swift (iOS, macOS)</b></summary>

```swift
import SourndAssets

SourndAssets.registerFonts()           // once, at launch
SourndAssets.mark(.dark)               // URL of the dark wordmark
SourndAssets.icon(size: 32)            // the small cut
SourndAssets.tokens["colour"]          // decoded tokens.json
```
</details>

<details><summary><b>Rust</b></summary>

```rust
use sournd_assets::{icon_svg, wordmark_svg, Theme, TOKENS_JSON, FONT_INSTRUMENT_SANS};

let svg = wordmark_svg(Theme::Dark);   // embedded at compile time
let tiny = icon_svg(16);
```
</details>

<details><summary><b>Figma, Tokens Studio</b></summary>

Import `tokens/dtcg/core.tokens.json`, then `light.tokens.json` and `dark.tokens.json` as the
Light and Dark modes of one collection. Drag the SVGs from `marks/` in as vectors; they need no
fonts.
</details>

## Updating

The kit is versioned with the repository. Pull the latest `main` (or pin a commit) to pick up brand
changes; the tokens, marks and fonts change together.
