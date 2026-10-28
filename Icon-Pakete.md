# Icon-Pakete

Icon-Pakete sind eigene Bildersammlungen für Buttons. Jeder kann sie in TouchDeck unter
**Icon-Pakete** anlegen, füllen und als Datei (`.tdicons`) weitergeben. Plugins können Pakete
mitbringen.

## Aufbau

Eine `.tdicons`-Datei ist ein ZIP mit den Bildern (PNG, JPG, GIF, WebP, SVG; je bis 5 MB, bis
3000 Bilder) und einer `pack.json`:

```json
{
  "format": 2,
  "name": "Mein Paket",
  "author": "Dein Name",
  "link": "https://github.com/dein-name/mein-paket",
  "license": "CC-BY-4.0",
  "licenseText": "Volltext der Lizenz …",
  "description": "Wofür die Bilder gedacht sind",
  "version": "1.0.0",
  "color": "#2b2f3a",
  "cover": "titelbild.png",
  "icons": {
    "mikro-aus.png": { "name": "Mikrofon aus", "tags": ["stumm", "mute"] }
  },
  "looks": [ … ]
}
```

| Feld | Bedeutung |
|---|---|
| `color` | passende Button-Farbe, wird beim Auswählen eines Bilds angeboten |
| `cover` | Titelbild des Pakets |
| `icons` | Name und Schlagwörter je Bild – die Suche im Editor findet sie |
| `looks` | Designs für Buttons und Regler (siehe unten) |

Beim Import erkennt TouchDeck auch übliche andere Aufbauten (Bilder in Unterordnern, ohne
`pack.json`).

## Designs (`looks`)

Designs übernehmen mit einem Klick Farben, Schrift, Textur und Regler-Form. Sie stehen im Editor
unter **Aussehen › Designs** – aus Icon-Paketen und aus Plugins (`looks` in `plugin.json`).

```json
"looks": [
  { "id": "neon", "name": { "en": "Neon", "de": "Neon" },
    "style": { "color": "#101820", "textColor": "#39ff14", "overlay": "glow", "bgImage": "neon.png" },
    "slider": { "shape": "mixer", "color": "#39ff14", "thickness": 8 } }
]
```

`style` darf enthalten: `color`, `colorOn`, `textColor`, `bgOpacity`, `fontSize`, `fontFamily`,
`bold`, `italic`, `textOutline`, `titlePos`, `iconSize`, `iconFit`, `overlay`, `texFit`, `texVeil`,
`bgImage`, `icon`. Bilder sind relativ zum Paket bzw. Plugin-Ordner.

## Pakete in Plugins

Ein Plugin kann Pakete voraussetzen: `.tdicons`-Dateien in den Plugin-Ordner legen und in
`plugin.json` eintragen:

```json
"iconPacks": ["bilder/mein-paket.tdicons"]
```

Fehlt das Paket beim Installieren, importiert TouchDeck es automatisch.
Statt einer Datei darf ein Eintrag auch ein Link auf `https://github.com/…` sein, z. B.
`"https://github.com/ich/mein-paket/releases/download/v1.0/mein-paket.tdicons"`; TouchDeck lädt ihn einmal herunter.
