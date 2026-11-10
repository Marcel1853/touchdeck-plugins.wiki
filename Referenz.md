# Referenz

## plugin.json

| Feld | Pflicht | Bedeutung |
|---|---|---|
| `id` | ja | 1–32 Zeichen: Kleinbuchstaben, Ziffern, Bindestrich; eindeutig |
| `name` | ja | Anzeigename (bis 60 Zeichen) |
| `version` | | z. B. `1.2.0` |
| `author` | | Name des Entwicklers |
| `description` | | Kurzbeschreibung (bis 400 Zeichen) |
| `license` | | Lizenz, z. B. `MIT` oder `Alle Rechte vorbehalten` – siehe [[Richtlinien]] |
| `main` | | Skript eines normalen Plugins, Standard `plugin.js` (im Hauptordner) |
| `native.command` | | Startbefehl eines [[erweiterten Plugins|Erweiterte Plugins]] als Liste, z. B. `["python3", "plugin.py"]` |
| `permissions.http` | | erlaubte Adressen (nur normale Plugins): `"api.example.com"`, `"*.example.org"`, `"lan"` |
| `permissions.values` | | `true`: Werte lesen und setzen (nur normale Plugins) |
| `permissions.notify` | | `true`: Benachrichtigungen (nur normale Plugins) |
| `permissions.events` | | `true`: mit `td.on` auf TouchDeck-Ereignisse reagieren (nur normale Plugins) |
| `permissions.deck` | | `true`: Bedienfeld steuern – Seiten zeigen, Aussehen von Buttons ändern, Timer (nur normale Plugins) |
| `permissions.status` | | `true`: verbundene Geräte und Zustand von OBS, Twitch, Discord lesen (nur normale Plugins) |
| `lives` | | eigene Live-Anzeigen `[{ "id", "label" }]` – im Editor unter „Plugin › Bezeichnung“ |
| `looks` | | Designs für Buttons und Regler (siehe [[Icon-Pakete]]) |
| `iconPacks` | | Icon-Pakete, die beim Installieren importiert werden: `.tdicons`-Dateien im Plugin-Ordner oder Links zu einer solchen Datei auf `https://github.com/…` (siehe [[Icon-Pakete]]) |
| `platforms` | | Betriebssysteme, auf denen das Plugin läuft: `["linux"]`, `["windows"]` oder beides; fehlt es, gilt: überall. Sonst zeigt der Marktplatz „nur Linux“, und TouchDeck startet es nicht |
| `mods` | | Mods für Spiele, die das Plugin mitbringt; TouchDeck legt sie mit einem Klick in den Mod-Ordner des Spiels (nur erweiterte Plugins, siehe [[Erweiterte Plugins]]) |
| `settings` | | Einstellungen des Plugins (siehe unten) |
| `actions` | | Aktionen (bis 50) |
| `triggers` | | Auslöser (bis 50) |

### Übersetzungen

Jeder Text (`name`, `description`, `label`, `placeholder`, Beschriftungen von
Auswahlwerten) darf statt eines Texts eine Übersetzung sein:

```json
"label": { "en": "Turn on", "de": "Einschalten" }
```

TouchDeck zeigt die eingestellte Sprache; fehlt sie, Englisch, sonst Deutsch, sonst die
erste. Sprachkürzel: zwei Buchstaben (`de`, `en`, `fr`) oder mit Land (`pt-br`, auch
`pt-BR`). TouchDeck selbst gibt es auf `de`, `en`, `es`, `fr`, `pl`, `pt-br`, `ru` und `zh-cn`.
Die Beschreibung im Marktplatz kommt aus `README.<sprache>.md` (z. B. `README.pt-BR.md`),
sonst aus `README.md` – die sollte daher auf Englisch sein.
Kennungen (`id`, `key`) bleiben immer gleich – nur die Anzeige wird übersetzt.

### Aktionen und Auslöser

```json
{ "id": "senden", "label": "Nachricht senden", "icon": "📨", "fields": [ … ] }
```

| Feld | Bedeutung |
|---|---|
| `id` | 1–24 Zeichen: Buchstaben, Ziffern, `_`, `-` |
| `label` | Name im Editor |
| `icon` | ein Emoji |
| `fields` | Eingabefelder (bis 20) |
| `returns` | nur Aktionen: welche Daten die Aktion zurückgibt (siehe unten) |

### Feldtypen

| `type` | Eingabe | Zusätzliche Angaben |
|---|---|---|
| `text` | einzeilig | `placeholder`, `default` |
| `textarea` | mehrzeilig | `placeholder` |
| `number` | Zahl | `min`, `max`, `default` |
| `checkbox` | an/aus | `default` |
| `select` | Auswahl | `options: [{ "value": "a", "label": "A" }]`, `default` |
| `color` | Farbe | |
| `dynamic` | Auswahl aus TouchDeck | `source` (siehe unten), `allowNew: true` für eigene Eingaben |

Felder lassen sich abhängig machen: `"showIf": { "modus": ["a", "b"] }` zeigt das Feld
nur, wenn das Feld `modus` den Wert `a` oder `b` hat.

Quellen für `dynamic`: `variables` (Werte), `flows` (Vorlagen), `buttons`,
`toggle-buttons`, `audio-sinks`, `audio-sources`, `windows`, `steam-games`,
`obs-scenes`, `obs-inputs`.

### Rückgabe als Daten

Eine Aktion kann statt einer Meldung **Daten** zurückgeben. TouchDeck baut daraus selbst eine
Anzeige; das Plugin braucht dafür keine eigene Oberfläche.

```json
{ "id": "status", "label": "Server-Status", "fields": [],
  "returns": [
    { "key": "players", "label": { "en": "Players", "de": "Spieler" }, "unit": "number" },
    { "key": "memory",  "label": "RAM", "unit": "mb" },
    { "key": "uptime",  "label": { "en": "Uptime", "de": "Laufzeit" }, "unit": "seconds" }
  ] }
```

Einheiten: `number`, `bytes`, `kb`, `mb`, `gb`, `seconds`, `ms`, `percent`, `text` –
TouchDeck macht daraus lesbare Werte (4210 MB → „4,1 GB“, 50432 s → „14 h“).

- **Anzeige:** Live-Anzeige „Plugin › Aktion (Ergebnis)“ an einem Button zeigt nach jedem
  Aufruf eine Liste aus Bezeichnung und Wert.
- **Weiterverwenden:** Folgende Aktionen in derselben Liste bekommen `{Ergebnis.players}`
  (englisch `{Result.players}`).

### Einstellungen

```json
{ "key": "token", "label": "API-Schlüssel", "type": "password", "default": "" }
```

Typen: `text`, `password`, `number`, `checkbox`. Die Werte bekommt ein normales Plugin
in `td.settings`, ein erweitertes in der `start`-Nachricht.

## Das Objekt `td` (normale Plugins)

| Aufruf | Bedeutung |
|---|---|
| `td.action(id, (params, info) => …)` | Aktion ausführen; Rückgabe = Meldung, ein **Objekt** = Daten (siehe oben), `throw` = Fehler |
| `td.every(ms, () => …)` | Zeitgeber, mindestens 1000 ms |
| `td.fire(trigger, daten)` | eigenen Auslöser melden |
| `td.http(anfrage)` | Internet: `{ method, url, headers, body, json }` → `{ status, ok, body, json() }` |
| `td.values.get(name)` / `td.values.set(name, wert)` | Werte (Berechtigung `values`) |
| `td.notify(titel, text)` | Benachrichtigung (Berechtigung `notify`) |
| `td.on(ereignis, (daten) => …)` | auf TouchDeck-Ereignisse reagieren, z. B. `page_view`, `app_focus`, `timer_done`, `value_change`; `'*'` = alle (Berechtigung `events`) |
| `td.live.set(id, wert)` | eigene Live-Anzeige aus `lives`: Text oder `{ text, value, number, on, series }` (siehe unten) |
| `td.deck.pages()` | Seiten mit Buttons `[{ id, name, buttons: [{ id, title }] }]` (Berechtigung `deck`) |
| `td.deck.showPage(seite)` | Seite (ID oder Name) auf allen Geräten zeigen (Berechtigung `deck`) |
| `td.deck.setLook(button, { title, color, textColor, icon })` / `td.deck.resetLook(button)` | Aussehen eines Buttons ändern bzw. zurücksetzen (Berechtigung `deck`) |
| `td.deck.timer(name, op, sekunden)` | Timer steuern: `start`, `stop`, `reset`, `toggle` (Berechtigung `deck`) |
| `td.saver.set({ title, text, items: [{ label, text }], color })` / `td.saver.clear()` | Karte auf dem Bildschirmschoner unter der Uhr (Berechtigung `deck`; erweiterte Plugins: `call` mit `saver.set` / `saver.clear`) |
| `td.status()` | `{ version, devices: [{ name, ip, page }], obs, twitch, discord }` (Berechtigung `status`) |
| `td.log(…)` / `td.warn(…)` / `console.log(…)` | Protokoll |
| `td.settings` | Einstellungen des Nutzers |
| `td.plugin` | `{ id, name, version }` |

### Live-Anzeigen mit Zahlen und Graphen

```js
td.live.set('strom', { text: '35,2 MW', number: 35.2 });           // echte Zahl für Graphen
td.live.set('strom', { text: '66 MW', number: 66,
                       series: { Dampf: 30.5, Solar: 12, Kern: 23.5 } }); // mehrere Reihen (gestapelt)
td.live.set('fortschritt', { text: '40 %', value: 40, on: true });  // Balken 0–100, Aussehen „an“
```

## Fertige Seiten

Liegen `.tdprofile`-Dateien im Plugin-Ordner (auch in Unterordnern, bis drei Ebenen tief;
ein Ordner `pages/` wird in der Anzeige weggelassen), zeigt TouchDeck sie beim Plugin und unter
**Seiten › Fertige Seiten**. Ein Klick importiert sie. Eine Seite exportiert man im Editor über
die Seitenliste › „⋯“ › Profil exportieren.

## Nachrichten (erweiterte Plugins)

Siehe [[Erweiterte Plugins]].
