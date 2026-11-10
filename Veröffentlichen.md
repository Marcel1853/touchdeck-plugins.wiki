# Veröffentlichen

TouchDeck installiert Plugins nur aus **öffentlichen GitHub-Repos**. So kann jeder den
Quelltext ansehen, bevor er ein Plugin installiert.

## 1. Repo anlegen

- Öffentliches Repo, z. B. `touchdeck-mein-plugin`.
- `plugin.json` und Code in den **Hauptordner** (nicht in einen Unterordner).
- Ein `README.md` mit Beschreibung, Bildschirmfoto und – bei erweiterten Plugins –
  den Voraussetzungen.
- Eine Lizenz (`LICENSE`-Datei und `license` in `plugin.json`), damit andere wissen,
  was sie mit dem Code dürfen – siehe [[Richtlinien]].

## 2. Release erstellen

Auf GitHub unter **Releases › Draft a new release** einen Tag wie `v1.0.0` anlegen.
TouchDeck installiert immer das neueste Release, ohne Release den Hauptzweig. Mit
Releases bekommen Nutzer nur fertige Stände, nicht jeden Zwischenstand.

Bei einem Update `version` in `plugin.json` erhöhen und ein neues Release anlegen.
Nutzer bekommen es über **Nach Update suchen**.

## 3. Ohne Marktplatz teilen

Jeder kann das Plugin sofort installieren, auch ohne Eintrag im Marktplatz:
**Plugins › Marktplatz** öffnen, oben `dein-name/touchdeck-mein-plugin` (oder den
GitHub-Link) eingeben und **Prüfen** klicken. TouchDeck weist dann darauf hin, dass das
Plugin nicht im Marktplatz steht und die Installation auf eigene Gefahr geschieht.

## 4. In den Marktplatz

Pull Request an
[Marcel1853/touchdeck-plugins](https://github.com/Marcel1853/touchdeck-plugins) mit
einem neuen Eintrag in `plugins.json`:

```json
{
  "repo": "dein-name/touchdeck-mein-plugin",
  "name": "Mein Plugin",
  "description": "Was es macht, in einem Satz",
  "author": "Dein Name",
  "license": "MIT"
}
```

Liegt dein Plugin in einem Unterordner eines Repos (mehrere Plugins in einem Repo), kommt
`"path": "ordner/des/plugins"` dazu. Läuft es nur auf manchen Systemen, kommt dieselbe
Liste `"platforms"` wie in deiner `plugin.json` dazu, z. B. `["linux"]`. In TouchDeck kannst du auch `besitzer/repo/ordner`
eingeben.

Deine `README.md` erscheint im Marktplatz als Beschreibung (Knopf „📖 Beschreibung“) –
schreib sie auf Englisch. Gibt es eine `README.<sprache>.md` für die Sprache des Nutzers (z. B.
`README.de.md`, `README.pt-BR.md`), zeigt TouchDeck stattdessen diese. Bilder mit relativem Pfad wie
`![Bildschirmfoto](bildschirmfoto.png)` werden aus deinem Repo geladen.

Bitte vorher die [[Richtlinien]] lesen.

## Was TouchDeck beim Installieren prüft

- Das Repo ist öffentlich.
- `plugin.json` ist gültig.
- Der Nutzer sieht Quelle, Version und Berechtigungen und bestätigt.
- Installiert wird genau der Stand, der geprüft wurde: Ändert sich zwischen Vorschau
  und Installation eine Datei, bricht TouchDeck ab.

## Updates

TouchDeck sucht eine Minute nach dem Start und danach alle sechs Stunden nach neuen Versionen von
Plugins, die über GitHub oder den Marktplatz installiert wurden. Für ein Update:

1. `version` in `plugin.json` hochzählen (z. B. `1.2.0` → `1.3.0`).
2. Hochladen bzw. einen neuen Release anlegen.

Nutzer sehen dann „Update auf 1.3.0“ und aktualisieren mit einem Klick; ihre Einstellungen bleiben.
Geänderte fertige Seiten (`.tdprofile`) werden auf Wunsch ersetzt. Mitgelieferte Icon-Pakete brauchen
eine höhere `version` in `pack.json`, damit sie mit aktualisiert werden. Mods für Spiele werden
über ihre Version verglichen (aus dem Dateinamen oder dem GitHub-Release); die Plugin-Karte bietet
dann „Mod aktualisieren“ an.
