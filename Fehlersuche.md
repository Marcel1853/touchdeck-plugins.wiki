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
