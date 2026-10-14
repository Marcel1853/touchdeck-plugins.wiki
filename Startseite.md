# TouchDeck-Plugins – Anleitung

🇬🇧 [[English|Home]]

Plugins bringen neue **Aktionen** (für Buttons, Events und Vorlagen) und neue
**Auslöser** (für Events) in TouchDeck.

## Zwei Arten

| | Normale Plugins | Erweiterte Plugins |
|---|---|---|
| Sprache | JavaScript | beliebig (Python, Node.js, Rust, …) |
| Läuft | abgeschottet in TouchDeck | als eigenes Programm |
| Darf | nur, was in `plugin.json` steht | alles (volle Rechte) |
| Für Nutzer | direkt installierbar | nur im erweiterten Modus, auf eigene Gefahr |
| Wann nehmen? | fast immer: Web-APIs, Geräte im Heimnetz, Werte, Zähler | wenn Dateien, Programme oder Hardware gebraucht werden |

**Faustregel:** Wenn es mit einem normalen Plugin geht, nimm ein normales. Nutzer
installieren es viel lieber.

## Inhalt

**Einführung**
- [[Erste Schritte]] – das erste Plugin in fünf Minuten
- [[Veröffentlichen]] – auf GitHub stellen und in den Marktplatz bringen

**Anleitungen**
- [[Normale Plugins]] – Aktionen, Auslöser, Einstellungen, Werte, Internet, Zeitgeber
- [[Erweiterte Plugins]] – eigene Programme, Nachrichten, Beispiele in Python und Node.js

**Referenz**
- [[Referenz]] – `plugin.json`, Feldtypen, `td`-Objekt, Nachrichten

**Sonstiges**
- [[Richtlinien]] – was ein gutes Plugin ausmacht, Lizenzen
- [[Fehlersuche]] – wenn etwas nicht klappt

Beispiele zum Kopieren liegen im Repo unter
[`examples/`](https://github.com/Marcel1853/touchdeck-plugins/tree/main/examples).
