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
erste. Sprachkürzel: zwei Buchstaben (`de`, `en`, `fr`) oder mit Land (`pt-br`).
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

### Einstellungen

```json
{ "key": "token", "label": "API-Schlüssel", "type": "password", "default": "" }
```

Typen: `text`, `password`, `number`, `checkbox`. Die Werte bekommt ein normales Plugin
in `td.settings`, ein erweitertes in der `start`-Nachricht.

## Das Objekt `td` (normale Plugins)

| Aufruf | Bedeutung |
|---|---|
| `td.action(id, (params, info) => …)` | Aktion ausführen; Rückgabe = Meldung, `throw` = Fehler |
| `td.every(ms, () => …)` | Zeitgeber, mindestens 1000 ms |
| `td.fire(trigger, daten)` | eigenen Auslöser melden |
| `td.http(anfrage)` | Internet: `{ method, url, headers, body, json }` → `{ status, ok, body, json() }` |
| `td.values.get(name)` / `td.values.set(name, wert)` | Werte (Berechtigung `values`) |
| `td.notify(titel, text)` | Benachrichtigung (Berechtigung `notify`) |
| `td.log(…)` / `td.warn(…)` / `console.log(…)` | Protokoll |
| `td.settings` | Einstellungen des Nutzers |
| `td.plugin` | `{ id, name, version }` |

## Nachrichten (erweiterte Plugins)

Siehe [[Erweiterte Plugins]].
