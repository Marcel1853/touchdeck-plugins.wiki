# Fehlersuche

| Problem | Lösung |
|---|---|
| Plugin startet nicht | Unter **Logs** nachsehen; meist ein Tippfehler in `plugin.js` oder `plugin.json` |
| „Keine Erlaubnis für …“ | Adresse fehlt in `permissions.http`, oder `values`/`notify` fehlt |
| „Das Plugin hat zu lange gerechnet“ | Eine Aktion brauchte über 5 Sekunden Rechenzeit – Schleifen prüfen |
| „out of memory“ | Über 32 MB Speicher – große Daten nicht im Speicher sammeln |
| Aktion fehlt im Editor | `id` in `plugin.json` und in `td.action` vergleichen; Plugin eingeschaltet? |
| Änderungen kommen nicht an | Im Testmodus **Neu laden** klicken |
| „Repo gibt es nicht oder es ist privat“ | Repo auf GitHub öffentlich machen |
| „Im Repo fehlt plugin.json“ | `plugin.json` muss im Hauptordner liegen |
| Erweitertes Plugin „gesperrt“ | Erweiterten Modus einschalten (Plugins › Erweitert) |
| Erweitertes Plugin antwortet nicht | Nach jeder Ausgabe `flush()`; auf jede `action` ein `result` mit gleicher `requestId` |
| Erweitertes Plugin „mehrfach abgestürzt“ | Fehlermeldungen auf stderr stehen unter **Logs**; Programm von Hand im Plugin-Ordner starten und testen |
| Texte erscheinen auf Englisch | Das Plugin hat keine Übersetzung für deine Sprache – dann gilt Englisch, sonst Deutsch |
| Marktplatz zeigt „nur Linux“ / „nur Windows“ | Das Plugin gibt seine Systeme mit `platforms` an und läuft auf deinem nicht |
| „GitHub hat zu viele Abfragen gezählt“ | GitHub erlaubt ohne Anmeldung 60 Abfragen pro Stunde; TouchDeck nennt die Uhrzeit, ab der es wieder geht |
| Update wird nicht angeboten | Wurde `version` in `plugin.json` erhöht? TouchDeck sucht eine Minute nach dem Start und alle sechs Stunden – oder auf **Nach Updates suchen** klicken |
| „Mod installieren“ fehlt, „Spiel auf diesem PC nicht gefunden“ | Das Spiel ist nicht installiert, oder sein Mod-Ordner liegt woanders, als das Plugin sucht – den Mod von Hand installieren, wie es in der README des Plugins steht |
| „Andere Fassung im Mod-Ordner“ | TouchDeck installiert nicht daneben (das Spiel hätte den Mod doppelt) – diese Fassung erst selbst entfernen |
| Mod „über den Steam Workshop installiert“ | Steam hält ihn aktuell; TouchDeck bietet keine zweite Kopie an |
| Factorio-Mod lässt sich nicht herunterladen | Im Spiel herunterladen (Hauptmenü › Mods) oder Factorio-Benutzername und Token unter Einstellungen › Factorio-Mod-Portal eintragen |
| Erweitertes Plugin startet unter Windows nicht | Ist Python von python.org installiert (nicht nur der Platzhalter aus dem Microsoft Store)? Windows ist eine ganz frühe Alpha |
