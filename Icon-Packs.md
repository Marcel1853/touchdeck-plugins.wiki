# Icon packs

Icon packs are your own image collections for buttons. Anyone can create and fill them in
TouchDeck under **Icon packs** and share them as a file (`.tdicons`). Plugins can bring packs
along.

## Structure

A `.tdicons` file is a ZIP with the images (PNG, JPG, GIF, WebP, SVG; up to 5 MB each, up to 3000
images) and a `pack.json`:

```json
{
  "format": 2,
  "name": "My pack",
  "author": "Your name",
  "link": "https://github.com/your-name/my-pack",
  "license": "CC-BY-4.0",
  "licenseText": "Full licence text …",
  "description": "What the images are for",
  "version": "1.0.0",
  "color": "#2b2f3a",
  "cover": "cover.png",
  "icons": {
    "mic-off.png": { "name": "Microphone off", "tags": ["mute", "stumm"] }
  },
  "looks": [ … ]
}
```

| Field | Meaning |
|---|---|
| `color` | matching button colour, offered when you pick an image |
| `cover` | cover image of the pack |
| `icons` | name and tags per image – the search in the editor finds them |
| `looks` | designs for buttons and sliders (see below) |

On import TouchDeck also recognises other common layouts (images in subfolders, without
`pack.json`).

## Designs (`looks`)

Designs apply colours, font, texture and slider shape with one click. They appear in the editor
under **Look › Designs** – from icon packs and from plugins (`looks` in `plugin.json`).

```json
"looks": [
  { "id": "neon", "name": { "en": "Neon", "de": "Neon" },
    "style": { "color": "#101820", "textColor": "#39ff14", "overlay": "glow", "bgImage": "neon.png" },
    "slider": { "shape": "mixer", "color": "#39ff14", "thickness": 8 } }
]
```

`style` may contain: `color`, `colorOn`, `textColor`, `bgOpacity`, `fontSize`, `fontFamily`,
`bold`, `italic`, `textOutline`, `titlePos`, `iconSize`, `iconFit`, `overlay`, `texFit`, `texVeil`,
`bgImage`, `icon`. Images are relative to the pack or plugin folder.

## Packs in plugins

A plugin can require packs: put `.tdicons` files into the plugin folder and list them in
`plugin.json`:

```json
"iconPacks": ["images/my-pack.tdicons"]
```

If the pack is missing when the plugin is installed, TouchDeck imports it automatically.
Instead of a file, an entry can be a link on `https://github.com/…`, e.g.
`"https://github.com/me/my-pack/releases/download/v1.0/my-pack.tdicons"`; TouchDeck downloads it once.
