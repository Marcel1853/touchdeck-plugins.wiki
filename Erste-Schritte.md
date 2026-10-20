# Erste Schritte

In fünf Minuten zum ersten Plugin: ein Button, der „Hallo, Name!“ meldet.

## 1. Ordner anlegen

Ein Plugin ist ein Ordner mit zwei Dateien:

```
mein-plugin/
├── plugin.json   Beschreibung: Name, Aktionen, Berechtigungen
└── plugin.js     der Code
```

## 2. plugin.json

```json
{
  "id": "mein-plugin",
  "name": "Mein Plugin",
  "version": "1.0.0",
  "author": "Dein Name",
  "description": "Mein erstes TouchDeck-Plugin",
  "actions": [
    {
      "id": "hallo",
      "label": "Hallo sagen",
      "icon": "👋",
      "fields": [{ "key": "name", "label": "Name", "type": "text" }]
    }
  ]
}
```

Die `id` des Plugins besteht aus Kleinbuchstaben, Ziffern und Bindestrichen und muss
eindeutig sein. Kennungen (`id`, `key`) am besten auf Englisch und ohne Umlaute; die
angezeigten Texte dürfen übersetzt werden (siehe [[Referenz]]).

## 3. plugin.js

```js
td.action('hallo', (params) => {
  return `Hallo, ${params.name || 'Welt'}!`;
});
```

Was die Funktion zurückgibt, erscheint als Meldung im Editor und im Protokoll.
Ein `throw new Error('…')` meldet einen Fehler.

## 4. In TouchDeck testen

1. **Plugins › Entwickeln** öffnen, den Ordner angeben (z. B. `~/mein-plugin`) und
   **Laden** klicken – oder eine **ZIP-Datei** des Plugins wählen (Testmodus, wird ausgepackt
   und geladen).
2. Einen Button anlegen, im Aktions-Editor unter **Plugins › Mein Plugin** die
   Aktion „Hallo sagen“ hinzufügen und **Testen** drücken.
3. Nach Änderungen am Code beim Plugin **Neu laden** klicken. Ausgaben von `td.log`
   stehen unter **Logs**.

## Wie geht es weiter?

- Mehr Möglichkeiten: [[Normale Plugins]]
- Alle Felder und Funktionen: [[Referenz]]
- Fertig? [[Veröffentlichen]]
