# Erweiterte Plugins

Erweiterte Plugins sind **eigene Programme** in einer beliebigen Sprache. TouchDeck
startet sie und tauscht Nachrichten mit ihnen aus. Sie laufen **nicht abgeschottet**
und können alles, was der Nutzer am PC kann.

> Nur nehmen, wenn ein [[normales Plugin|Normale Plugins]] nicht reicht – zum
> Beispiel für Dateien, andere Programme oder Hardware.

## Für Nutzer

- Erweiterte Plugins laufen nur im **erweiterten Modus** (Plugins › Erweitert). Zum
  Einschalten kommt eine Warnung, dann muss „AUF EIGENE GEFAHR“ eingetippt werden.
- Jedes erweiterte Plugin wird beim Installieren noch einmal bestätigt.
- Ist der Modus aus, sind sie gesperrt, und ihre Aktionen verschwinden aus dem Editor.

## plugin.json

Statt `main` gibt es einen Startbefehl:

```json
{
  "id": "mein-tool",
  "name": "Mein Tool",
  "version": "1.0.0",
  "native": { "command": ["python3", "plugin.py"] },
  "actions": [{ "id": "los", "label": "Los", "fields": [] }],
  "triggers": [{ "id": "fertig", "label": "Fertig" }],
  "settings": [{ "key": "ziel", "label": "Ziel", "type": "text" }]
}
```

- Der Befehl läuft **ohne Shell** im Plugin-Ordner.
- `./name` meint eine Datei im Plugin-Ordner (z. B. ein fertiges Programm);
  `python3`, `node` usw. werden im Suchpfad gesucht.
- Die Umgebungsvariable `TOUCHDECK_PLUGIN_DIR` enthält den Plugin-Ordner.
- Unter Windows heißt `python3` oft `python`; TouchDeck findet es in beiden Fällen.
- `"platforms": ["linux", "windows"]` sagt, auf welchen Systemen das Plugin läuft (fehlt
  es, gilt: überall). Braucht es Linux-Programme wie xclip oder `/proc`, schreib
  `["linux"]` – der Marktplatz zeigt unter Windows dann „nur Linux“.
- Unterordner und beliebige Dateien sind erlaubt (bis 80 MB), ausführbare Dateien
  behalten ihr Ausführrecht.

## Mods für Spiele

Ein erweitertes Plugin kann den Mod mitbringen, den sein Spiel braucht, und
TouchDeck legt ihn mit einem Klick in den Mod-Ordner des Spiels (Plugin-Karte › „🧩 Mod installieren“):

```json
"mods": [{
  "name": "TouchDeck Bridge",
  "file": "TouchDeckBridge_*.zip",
  "unpack": true,
  "keep": ["TouchDeckBridge/settings.json"],
  "conflicts": ["TouchDeckBridge-dev"],
  "targets": {
    "linux":   ["{steamGame:294100}/Mods"],
    "windows": ["{steamGame:294100}/Mods"],
    "proton":  ["{proton:1062090}/Documents/Timberborn/Mods"]
  },
  "page": "https://steamcommunity.com/sharedfiles/filedetails/?id=…",
  "hint": { "en": "Switch the mod on in the game.", "de": "Mod im Spiel einschalten." }
}]
```

| Feld | Bedeutung |
|---|---|
| `file` | Datei im Plugin. Ein `*` steht für die Version: TouchDeck nimmt die neueste passende Datei und liest die Version aus dem Namen – für ein Mod-Update reicht es, die ZIP zu tauschen. |
| `release` | Statt `file`: `{ "repo": "besitzer/repo", "asset": "Mod_*.zip" }` – TouchDeck nimmt die passende Datei aus dem **neuesten GitHub-Release** des Repos; die Version kommt aus dem `*` oder dem Release-Tag. Die regelmäßige Update-Suche schaut nach neuen Releases, die Karte bietet dann „Mod aktualisieren“ an. |
| `url` | Statt `file`: fester Download-Link auf `https://github.com/…`. Dann `version` angeben. |
| `sha256` | Optionale Prüfsumme; passt sie nicht, installiert TouchDeck nicht. |
| `unpack` | `true`: ZIP in den Ordner entpacken (RimWorld, Timberborn). Sonst wird die Datei so kopiert (Factorio), ältere Dateien nach demselben Muster werden entfernt. |
| `keep` | Dateien, die der Mod selbst schreibt (Einstellungen); bleiben beim Aktualisieren erhalten. |
| `conflicts` | Andere Fassungen, die TouchDeck nicht anfassen darf (z. B. ein Entwicklungsordner). Liegt eine davon im Ordner, zeigt TouchDeck sie an und installiert nicht. |
| `targets` | Mod-Ordner je System. `proton` = Windows-Spiel unter Linux. Platzhalter: `{home}`, `{appdata}`, `{localappdata}`, `{documents}`, `{steamGame:APPID}` (Spielordner in einer beliebigen Steam-Bibliothek), `{proton:APPID}` (Benutzerordner im Proton-Prefix). Ordner, die es auf dem PC nicht gibt, fallen weg. |
| `workshop` | `{ "steamApp": "294100", "item": "3012345678" }` – der Mod liegt im Steam Workshop. Die Karte zeigt „Im Steam Workshop abonnieren“ (öffnet Steam); Steam lädt und aktualisiert ihn. Ist er schon abonniert, erkennt TouchDeck das und bietet keine zweite Kopie an. Geht auch allein, ohne `targets`. |
| `factorioPortal` | Name des Mods im Factorio-Mod-Portal. TouchDeck zeigt die neueste Version und meldet Updates. Herunterladen braucht Factorio-Benutzername und Token des Nutzers (Einstellungen › Factorio-Mod-Portal, freiwillig); ohne verlinkt die Karte aufs Portal und sagt, dass man ihn im Spiel herunterlädt. |
| `page` | Optionaler Link zu einer anderen Mod-Seite. |
| `hint` | Erscheint nach dem Installieren, z. B. dass man den Mod im Spiel einschalten muss. |

TouchDeck fragt vor dem Installieren, zeigt den Zielordner und bietet „Mod aktualisieren“ an, wenn
das Plugin eine neuere Fassung mitbringt; die regelmäßige Update-Suche meldet auch neue Mod-Fassungen
(GitHub-Releases, Factorio-Mod-Portal). Außerhalb des Zielordners wird nichts geschrieben.

## Nachrichten

Eine JSON-Nachricht pro Zeile: von TouchDeck auf **stdin**, an TouchDeck auf
**stdout**. Alles auf **stderr** erscheint im Protokoll. Es gibt keinen offenen
Netzwerk-Port.

**Von TouchDeck**

```json
{"type":"start","plugin":{"id":"…","name":"…","version":"…"},"settings":{…},"touchdeck":"0.12.3"}
{"type":"action","requestId":"r_1","id":"los","params":{…},"info":{"buttonId":"…","event":{…}}}
{"type":"value","requestId":"…","value":"…"}
{"type":"event","kind":"page_view","data":{…}}
{"type":"reply","requestId":"c1","ok":true,"result":…}
{"type":"stop"}
```

**An TouchDeck**

```json
{"type":"result","requestId":"r_1","ok":true,"message":"Fertig"}
{"type":"result","requestId":"r_1","ok":false,"error":"Was schiefging"}
{"type":"result","requestId":"r_1","ok":true,"data":{"players":7,"memory":4210}}
{"type":"setValue","name":"Status","value":"läuft"}
{"type":"getValue","requestId":"g1","name":"Status"}
{"type":"fire","trigger":"fertig","data":{"Datei":"bild.png"}}
{"type":"notify","title":"Fertig","body":"…"}
{"type":"log","level":"info","message":"…"}
{"type":"call","requestId":"c1","op":"deck.showPage","args":{"page":"OBS"}}
```

- `event`: TouchDeck-Ereignisse (Seite geöffnet, Programm im Vordergrund, Timer abgelaufen …)
  kommen von selbst, ohne Berechtigung.
- `call` mit Antwort `reply`: dieselben Funktionen wie `td.live` / `td.deck` / `td.status` bei
  normalen Plugins – `live.set` (`id`, `value`), `deck.pages`, `deck.showPage` (`page`),
  `deck.setLook` (`button`, `look`), `deck.resetLook` (`button`), `deck.timer` (`name`, `op`,
  `seconds`), `saver.set` (`title`, `text`, `items`, `color`), `saver.clear`, `status`. Erweiterte
  Plugins brauchen dafür keine Berechtigung, `live.set` nur die ID in `lives`.
- `result` mit `data`: Rückgabe als Daten, siehe [[Referenz]].

- Auf jede `action` muss genau ein `result` mit derselben `requestId` kommen (spätestens
  nach 30 Sekunden).
- Nach `stop` hat das Programm 2 Sekunden zum Aufräumen.
- Stürzt das Programm ab, startet TouchDeck es neu – höchstens dreimal pro Minute,
  danach bleibt es mit einer Fehlermeldung stehen.
- Nach geänderten Einstellungen startet TouchDeck das Programm neu.

## Beispiel in Python

```python
import json, sys

def send(msg):
    sys.stdout.write(json.dumps(msg, ensure_ascii=False) + "\n")
    sys.stdout.flush()

for line in sys.stdin:
    msg = json.loads(line)
    if msg["type"] == "action" and msg["id"] == "los":
        send({"type": "result", "requestId": msg["requestId"], "ok": True, "message": "Los geht's"})
    elif msg["type"] == "stop":
        break
```

Wichtig: nach jeder Nachricht `flush()`, sonst bleibt sie im Puffer hängen.

## Beispiel in Node.js

```js
import readline from 'node:readline';
const send = (msg) => process.stdout.write(`${JSON.stringify(msg)}\n`);

readline.createInterface({ input: process.stdin }).on('line', (line) => {
  const msg = JSON.parse(line);
  if (msg.type === 'action') send({ type: 'result', requestId: msg.requestId, ok: true, message: 'Los geht\'s' });
  else if (msg.type === 'stop') process.exit(0);
});
```

Vollständige Beispiele:
[`example-python`](https://github.com/Marcel1853/touchdeck-plugins/tree/main/examples/example-python) (Python) und
[`example-node`](https://github.com/Marcel1853/touchdeck-plugins/tree/main/examples/example-node) (Node.js).

## Abhängigkeiten

Das Programm läuft mit dem, was auf dem PC des Nutzers installiert ist. Am
einfachsten nur die Standardbibliothek nutzen oder Abhängigkeiten mit ins Repo legen
(z. B. `node_modules` oder ein fertig gebautes Programm). Im README des Plugins
angeben, was vorausgesetzt wird (z. B. „Python 3.10 oder neuer“).
