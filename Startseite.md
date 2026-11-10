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
- [[Referenz]] – `plugin.json`, Übersetzungen, Feldtypen, `td`-Objekt, Nachrichten
- [[Icon-Pakete]] – Bildersammlungen und Designs, einzeln oder mit einem Plugin mitgeliefert

**Sonstiges**
- [[Richtlinien]] – was ein gutes Plugin ausmacht, Lizenzen
- [[Fehlersuche]] – wenn etwas nicht klappt

## Was ein Plugin mitbringen kann

- **Aktionen und Auslöser** – der Kern jedes Plugins.
- **Live-Anzeigen** auf Buttons, auch als Graph, und **Karten auf dem Bildschirmschoner**.
- **Daten**, die eine Aktion zurückgibt und die TouchDeck als Liste anzeigt.
- **Fertige Seiten** (`.tdprofile`), die Nutzer mit einem Klick importieren.
- **Icon-Pakete und Designs**, die mit dem Plugin installiert werden.
- **Mods für Spiele** (erweiterte Plugins): TouchDeck findet den Mod-Ordner des Spiels und
  installiert den Mod mit einem Klick.
- **Übersetzungen** für jeden Text – TouchDeck gibt es in acht Sprachen, fehlt eine, gilt Englisch.
- **Updates**: TouchDeck sucht selbst nach neuen Versionen und weist den Nutzer darauf hin.

Beispiele zum Kopieren liegen im Repo unter
[`examples/`](https://github.com/Marcel1853/touchdeck-plugins/tree/main/examples).
