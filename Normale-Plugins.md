# Normale Plugins

Normale Plugins sind JavaScript und laufen **abgeschottet** in einer eigenen kleinen
JS-Engine in TouchDeck. Sie haben keinen Zugriff auf Dateien, Programme, Tastatur oder
Maus. `require`, `fetch`, `process` und Ähnliches gibt es nicht. Alles läuft über das
Objekt `td`.

## Aktionen

```js
td.action('senden', (params, info) => {
  // params: die Felder der Aktion, Platzhalter wie {Wert} sind schon ersetzt
  // info.buttonId: auslösender Button (falls es einer war)
  // info.event: Daten des auslösenden Events, z. B. info.event['Event.Nutzer']
  return 'Gesendet';                  // optional: Meldung
});
```

Jede Aktion muss in `plugin.json` unter `actions` beschrieben sein, mit denselben
`id`s. Die Felder (`fields`) bestimmen, was der Nutzer im Editor eingibt – siehe
[[Referenz]].

## Auslöser

In `plugin.json` unter `triggers` beschreiben, im Code melden:

```js
td.fire('neu', { kanal: 'allgemein', Nutzer: 'anna' });
```

In TouchDeck legt der Nutzer ein Event mit diesem Auslöser an. Die Felder des
Auslösers wirken als Filter: Ist ein Feld ausgefüllt, muss es gleich dem
gleichnamigen Eintrag in den Daten sein; leere Felder passen immer. Alle Daten stehen
in den Aktionen des Events als `{Event.kanal}`, `{Event.Nutzer}` usw. bereit.

## Einstellungen

Für Dinge wie API-Schlüssel oder Adressen. In `plugin.json` unter `settings`
beschreiben, der Nutzer füllt sie unter **Plugins › Installiert** aus:

```js
const token = td.settings.token;
```

Nach dem Speichern startet TouchDeck das Plugin neu.

## Werte

Braucht die Berechtigung `"values": true`.

```js
const n = Number(td.values.get('Zähler')) || 0;
td.values.set('Zähler', n + 1);
```

Werte sind die Variablen von TouchDeck: Buttons zeigen sie mit `{Name}` an, Events
reagieren auf Änderungen.

## Internet

Braucht die Adressen unter `permissions.http`:

```json
"permissions": { "http": ["api.example.com", "*.example.org", "lan"] }
```

- `api.example.com` – genau diese Adresse
- `*.example.org` – alle Unteradressen
- `lan` – Geräte im Heimnetz (z. B. `192.168.…`, `….local`)

```js
const res = td.http({
  method: 'POST',
  url: 'https://api.example.com/nachricht',
  headers: { Authorization: `Bearer ${td.settings.token}` },
  json: { text: 'Hallo' },
});
if (!res.ok) throw new Error(`Fehler ${res.status}`);
const daten = res.json();
```

Kurzform für GET: `td.http('https://api.example.com/status')`. Weiterleitungen werden
nicht verfolgt, Antworten sind auf 1 MB begrenzt, nach 10 Sekunden ist Schluss.

## Zeitgeber

```js
td.every(30000, () => {
  td.values.set('Status', td.http('https://api.example.com/status').body);
});
```

Mindestens 1 Sekunde. Für Live-Anzeigen auf Buttons einfach einen Wert setzen und
den Button die Live-Anzeige „Wert einer Variable“ zeigen lassen.

## Benachrichtigungen und Protokoll

```js
td.notify('Fertig', 'Der Upload ist durch');   // braucht "notify": true
td.log('Info'); td.warn('Achtung'); console.log('geht auch');
```

## Ereignisse, Live-Anzeigen, Bedienfeld und Daten

Normale Plugins können mehr als Aktionen – jedes davon braucht seine Berechtigung in `plugin.json`
und ist in der [[Referenz]] beschrieben:

```js
td.on('page_view', (data) => td.log(JSON.stringify(data)));   // "events": true – auf TouchDeck reagieren
td.live.set('strom', { text: '35,2 MW', number: 35.2 });      // eigene Live-Anzeige aus "lives"
td.deck.showPage('OBS');                                      // "deck": true – Bedienfeld steuern
td.saver.set({ title: 'Server', text: '7 Spieler' });         // "deck": true – Karte auf dem Bildschirmschoner
const s = td.status();                                        // "status": true – Geräte, OBS, Twitch, Discord
```

Eine Aktion kann statt einer Meldung auch **Daten zurückgeben** (`return { players: 7 }` plus
`returns` in `plugin.json`). TouchDeck zeigt sie als Liste auf einem Button und gibt sie an die
folgenden Aktionen weiter.

## Grenzen

| | |
|---|---|
| Speicher | 32 MB |
| Rechenzeit | 5 Sekunden je Aufruf (danach Abbruch) |
| Größe | 10 MB insgesamt, 2 MB je Datei; `.js`, `.json`, `.md`, `.txt` im Hauptordner, Bilder, fertige Seiten (`.tdprofile`) und Icon-Pakete (`.tdicons`) auch in Unterordnern (bis drei Ebenen) |

Alle Aufrufe sind synchron, `await` ist nicht nötig. Jedes Plugin läuft in einem
eigenen Thread, langsame Anfragen halten TouchDeck nicht auf.

Vollständiges Beispiel:
[`examples/example`](https://github.com/Marcel1853/touchdeck-plugins/tree/main/examples/example)
