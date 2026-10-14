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
- **Versioniert.** Releases mit Versionsnummer und kurzer Änderungsliste.

## Nicht erlaubt

- Daten der Nutzer ohne deren Wissen sammeln oder verschicken.
- Versteckte Funktionen, die nicht im README stehen.
- Nachgeladener Code aus dem Internet, der nicht im Repo steht (bei erweiterten
  Plugins): Was läuft, muss im Repo nachlesbar sein.
- Plugins, die Rechte anderer verletzen (z. B. fremde Bilder oder Marken ohne
  Erlaubnis).

## Bilder

Nur Bilder verwenden, die du selbst erstellt hast oder die eine passende Lizenz haben.
