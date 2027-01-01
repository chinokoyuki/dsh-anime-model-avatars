# Anime model avatars & thinking styles for DSH

[中文](README.md) | English

Character avatars for the DSH model picker, plus a per-provider replacement for the thinking indicator: when a model starts thinking, the official "Deep diving" row gets that series' icon, animation and wording. Nothing to configure after install, and it follows the light/dark theme.

![Avatars in the model picker](assets/screenshot-model-picker.png)

## What it does

- **Avatars**: one character avatar on every row of the model picker, and before the current model name under the composer. The height tracks the font size (about 1.65em) with a 4px gap to the name.
- **Thinking styles**: the official row shows a whale tail and "Deep diving" while a model works. The plugin swaps in a series-specific icon and animation, and its own wording, while keeping the elapsed clock and the text shimmer.
- **Light/dark**: colors resolve through CSS `color-scheme` and `light-dark()`, so both themes are covered without hardcoding.
- Client-only. No runtime dependencies, no changes to shipped DSH packages.

## Supported models

Matched by provider id or model id, case-insensitive.

| Model | Avatar | Thinking icon | Animation | Label | Colors |
| --- | --- | --- | --- | --- | --- |
| DeepSeek | <img src="assets/avatars/deepseek.png" width="30" alt="DeepSeek avatar"> | Official whale tail (kept as is) | Official | 深度求索中 (official) | Official blue |
| GLM | <img src="assets/avatars/glm.png" width="30" alt="GLM avatar"> | <img src="assets/icons/fox-tail.svg" width="22" alt="Fox tail"> | Tail sways around its base, ±15°, 2.4s round trip | 格物穷理中 | Pure white `#ffffff` in dark, pure black `#000000` in light |
| Kimi | <img src="assets/avatars/kimi.png" width="30" alt="Kimi avatar"> | <img src="assets/icons/moon.svg" width="22" alt="Moon"> + <img src="assets/icons/sparkle.svg" width="14" alt="Sparkle"> | Moon bobs and tilts slightly, sparkle twinkles | 析构万理中 | Moon-shadow gray `#a9b3bd` in dark, near black `#101317` in light |
| Qwen | <img src="assets/avatars/qwen.png" width="30" alt="Qwen avatar"> | <img src="assets/icons/folding-fan.svg" width="22" alt="Folding fan"> | Fan waves around its pivot, ±9°, 2.6s round trip | 博问通义中 | Light blue-violet `#a9a5ff` in dark, deep blue-violet `#4e49d6` in light |
| MiniMax | <img src="assets/avatars/minimax.png" width="30" alt="MiniMax avatar"> | <img src="assets/icons/camera.svg" width="22" alt="Camera"> | Camera breathes (1 → 1.06) and tilts -3° | 臻于至善中 | Light red-orange `#ff9b73` in dark, deep red-orange `#cf4a1d` in light |

DeepSeek only gets an avatar; its thinking row stays official. The whale tail and the blue already fit together, so there is nothing to improve there.

More providers will be added. Avatars and thinking styles are both table-driven, so a new series does not need a structural change.

A side-by-side sheet of the four thinking styles (Kimi, GLM, Qwen, MiniMax from top to bottom; dark on the left, light on the right) lives in [docs/thinking-preview.svg](docs/thinking-preview.svg).

## Install

Published on npm as [`dsh-anime-model-avatars`](https://www.npmjs.com/package/dsh-anime-model-avatars). In DSH, set the install target to `dsh-anime-model-avatars` (or pin `dsh-anime-model-avatars@1.0.0`), or search for the package name in the plugin market.

You can also install straight from GitHub. Set the install target to:

```
git+https://github.com/chinokoyuki/dsh-anime-model-avatars.git
```

To pin a revision, append `#` followed by its full commit SHA.

The repository has the `dsh-plugin` topic and can be found through GitHub search. Each plugin market has its own catalog and review process; the topic alone does not mean it has been listed. If it is not in your market yet, install directly with the Git URL above.

Refresh the page after installing or updating. Client-side hot reload does not always reach a page that is already open, so a refresh is the reliable path. The plugin then shows up under Settings → Plugins with its icon, title and description.

## Known limitations

- The `/model` slash-command popup renders its own list, outside the model-name slot, so avatars do not appear there.
- Thinking-label replacement currently recognizes only the Chinese UI text 深度求索中. English labels remain unchanged; avatar and icon styling does not depend on this text match.
- Thinking styles currently apply page-wide rather than per conversation, so different models in a multi-conversation page may affect one another. After switching models or disabling the plugin, an old label may remain until the host renders it again; refreshing the page restores it.
- The thinking style repaints the official running row: original icon hidden, own glyph drawn through a mask, wording replaced in place. A major DSH release could change that row's structure, in which case the selectors need a small update.
- Avatars and icons are inlined into `client.js`, about 85 KB, mostly five 64×64 avatars.
- Web GUI only; the terminal has none of this.

## Development

```
client.js                  Client logic: avatar table, thinking-style table, injected CSS
index.js                   Host half of the plugin, an empty apply
cordis.patch.yml           Loader patch that inserts one plugin row
locale/{zh,en}.json        Title and description shown in the plugin list
icon.png                   Plugin list artwork
docs/thinking-preview.svg  Side-by-side preview of the four thinking styles
assets/                    Avatars, icons and the screenshot used by the READMEs
```

Adding a model series touches three places:

1. One entry in `AVATARS`: `{ src: avatar data URI, provider: /…/i, model: /…/i }`.
2. One entry in `THINKING_STYLES`: an icon (`svgMask(...)` around a 16×16 stroked SVG), a label, `fallback` and `themed` palettes, and an animation name.
3. One branch in `thinkingStyleOf()` returning the new style name.

Run `node --check client.js` afterwards and restart the plugin. For avatars, trim the transparent border, pad to a square, downscale to 64×64 and inline it as a data URI.

The repository topics and `package.json` keywords include `dsh-plugin` for discovery. Bump `version` in `package.json` and create a new tag for each release; do not overwrite existing release tags.

## Artwork and license

The code is [MIT-licensed](LICENSE) and maintained by [chinokoyuki](https://github.com/chinokoyuki).

The model avatars and plugin icon were supplied by the maintainer and include non-commercial fan art and AI-generated images. These images, including their inlined copies in the client, are **not covered by the code's MIT license**. They are provided for non-commercial display and sharing, not for sale or commercial promotion. Character art visible in screenshots follows the same notice.

Rights to the characters, trademarks and original works remain with their respective owners. Fan art or AI generation does not establish commercial permission for the original works. This project is not affiliated with the model vendors. See [ASSETS.md](ASSETS.md) for the scope of this notice. For attribution additions or artwork concerns, please open an [issue](https://github.com/chinokoyuki/dsh-anime-model-avatars/issues).
