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

## Nachrichten

Eine JSON-Nachricht pro Zeile: von TouchDeck auf **stdin**, an TouchDeck auf
**stdout**. Alles auf **stderr** erscheint im Protokoll. Es gibt keinen offenen
Netzwerk-Port.

**Von TouchDeck**

```json
{"type":"start","plugin":{"id":"…","name":"…","version":"…"},"settings":{…},"touchdeck":"0.11.0"}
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
  `seconds`), `status`. Erweiterte Plugins brauchen dafür keine Berechtigung, `live.set` nur die
  ID in `lives`.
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
