# Richtlinien

Was ein gutes Plugin ausmacht – und was im Marktplatz nicht aufgenommen wird.

## Gut

- **So wenig Rechte wie möglich.** Nur die Adressen unter `permissions.http`, die
  wirklich gebraucht werden. Kein erweitertes Plugin, wenn ein normales reicht.
- **Klare Namen.** Aktionen beschreiben, was passiert („Licht einschalten“, nicht
  „Aktion 1“).
- **Verständliche Fehler.** `throw new Error('Bridge nicht erreichbar – Adresse in den
  Einstellungen prüfen')` statt technischer Meldungen.
- **Sparsam.** Zeitgeber nicht häufiger als nötig, Netzanfragen kurz halten.
- **Dokumentiert.** README mit Beschreibung, Einrichtung und Bildschirmfoto.
- **Übersetzt.** Texte möglichst auf Englisch und in deiner Sprache – siehe [[Referenz]].
- **Versioniert.** Releases mit Versionsnummer und kurzer Änderungsliste.

## Nicht erlaubt

- Daten der Nutzer ohne deren Wissen sammeln oder verschicken.
- Versteckte Funktionen, die nicht im README stehen.
- Nachgeladener Code aus dem Internet, der nicht im Repo steht (bei erweiterten
  Plugins): Was läuft, muss im Repo nachlesbar sein. Einzige Ausnahme sind Mods für Spiele, die über
  `mods` installiert werden – sie kommen aus dem Plugin-Ordner oder von GitHub, und auch ihr
  Quelltext muss öffentlich sein.
- Ein Plugin, das nur auf einem System läuft und das nicht sagt: mit `platforms` angeben.
- Plugins, die Rechte anderer verletzen (z. B. fremde Bilder oder Marken ohne
  Erlaubnis).

## Lizenz: öffentlich heißt nicht frei

Plugins müssen öffentlich sein, damit jeder den Code vor dem Installieren lesen kann.
Das heißt aber **nicht**, dass jeder ihn kopieren oder weiterverwenden darf.

- Eine `LICENSE`-Datei ins Repo legen und den Namen in `plugin.json` eintragen
  (`"license": "MIT"`). TouchDeck zeigt ihn vor dem Installieren an.
- **Ohne Lizenz bleiben alle Rechte beim Autor**: andere dürfen lesen, aber nicht
  kopieren, verändern oder veröffentlichen.
- Freie Lizenzen, wenn Weiterverwendung erwünscht ist: MIT, Apache-2.0, GPL-3.0.
  Sonst z. B. `"license": "Alle Rechte vorbehalten"`.

## Bilder

Nur Bilder verwenden, die du selbst erstellt hast oder die eine passende Lizenz haben.
