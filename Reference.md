# Reference

## plugin.json

| Field | Required | Meaning |
|---|---|---|
| `id` | yes | 1–32 characters: lowercase letters, digits, dash; unique |
| `name` | yes | display name (up to 60 characters) |
| `version` | | e.g. `1.2.0` |
| `author` | | developer name |
| `description` | | short description (up to 400 characters) |
| `license` | | license, e.g. `MIT` or `All rights reserved` – see [[Guidelines]] |
| `main` | | script of a regular plugin, default `plugin.js` (in the root folder) |
| `native.command` | | start command of an [[advanced plugin|Advanced-Plugins]] as a list, e.g. `["python3", "plugin.py"]` |
| `permissions.http` | | allowed addresses (regular plugins only): `"api.example.com"`, `"*.example.org"`, `"lan"` |
| `permissions.values` | | `true`: read and set values (regular plugins only) |
| `permissions.notify` | | `true`: notifications (regular plugins only) |
| `permissions.events` | | `true`: react to TouchDeck events with `td.on` (regular plugins only) |
| `permissions.deck` | | `true`: control the deck – show pages, change the look of buttons, timers (regular plugins only) |
| `permissions.status` | | `true`: read connected devices and the state of OBS, Twitch, Discord (regular plugins only) |
| `lives` | | own live displays `[{ "id", "label" }]` – in the editor under “Plugin › Label” |
| `looks` | | designs for buttons and sliders (see [[Icon packs|Icon-Packs]]) |
| `iconPacks` | | icon packs that are imported on install: `.tdicons` files in the plugin folder, or links to such a file on `https://github.com/…` (see [[Icon packs|Icon-Packs]]) |
| `platforms` | | operating systems the plugin runs on: `["linux"]`, `["windows"]` or both; missing = everywhere. Elsewhere the marketplace shows “Linux only” and TouchDeck does not start it |
| `mods` | | game mods the plugin brings; TouchDeck puts them into the game's mod folder with one click (advanced plugins only, see [[Advanced plugins|Advanced-Plugins]]) |
| `settings` | | plugin settings (see below) |
| `actions` | | actions (up to 50) |
| `triggers` | | triggers (up to 50) |

### Translations

Every text (`name`, `description`, `label`, `placeholder`, labels of choices) may be a
translation instead of a plain text:

```json
"label": { "en": "Turn on", "de": "Einschalten" }
```

TouchDeck shows the configured language; if it is missing, English, then German, then
the first one. Language codes: two letters (`de`, `en`, `fr`) or with country
(`pt-br`, also `pt-BR`). TouchDeck itself comes in `de`, `en`, `es`, `fr`, `pl`, `pt-br`, `ru`
and `zh-cn`. The marketplace description comes from `README.<language>.md` (e.g.
`README.pt-BR.md`), otherwise from `README.md` – so that one should be in English. Identifiers (`id`, `key`) always stay the same – only what is shown gets
translated.

### Actions and triggers

```json
{ "id": "send", "label": "Send message", "icon": "📨", "fields": [ … ] }
```

| Field | Meaning |
|---|---|
| `id` | 1–24 characters: letters, digits, `_`, `-` |
| `label` | name in the editor |
| `icon` | an emoji |
| `fields` | input fields (up to 20) |
| `returns` | actions only: which data the action returns (see below) |

### Field types

| `type` | Input | Extra properties |
|---|---|---|
| `text` | single line | `placeholder`, `default` |
| `textarea` | multiple lines | `placeholder` |
| `number` | number | `min`, `max`, `default` |
| `checkbox` | on/off | `default` |
| `select` | choice | `options: [{ "value": "a", "label": "A" }]`, `default` |
| `color` | color | |
| `dynamic` | choice from TouchDeck | `source` (see below), `allowNew: true` for own input |

Fields can depend on others: `"showIf": { "mode": ["a", "b"] }` shows the field only
when the field `mode` has the value `a` or `b`.

Sources for `dynamic`: `variables` (values), `flows`, `buttons`, `toggle-buttons`,
`audio-sinks`, `audio-sources`, `windows`, `steam-games`, `obs-scenes`, `obs-inputs`.

### Returning data

Instead of a message, an action can return **data**. TouchDeck builds a display from it itself; the
plugin needs no user interface for that.

```json
{ "id": "status", "label": "Server status", "fields": [],
  "returns": [
    { "key": "players", "label": { "en": "Players", "de": "Spieler" }, "unit": "number" },
    { "key": "memory",  "label": "RAM", "unit": "mb" },
    { "key": "uptime",  "label": { "en": "Uptime", "de": "Laufzeit" }, "unit": "seconds" }
  ] }
```

Units: `number`, `bytes`, `kb`, `mb`, `gb`, `seconds`, `ms`, `percent`, `text` – TouchDeck turns
them into readable values (4210 MB → “4.1 GB”, 50432 s → “14 h”).

- **Display:** the live display “Plugin › Action (result)” on a button shows a list of label and
  value after every call.
- **Reuse:** following actions in the same list get `{Result.players}` (German
  `{Ergebnis.players}`).

### Settings

```json
{ "key": "token", "label": "API key", "type": "password", "default": "" }
```

Types: `text`, `password`, `number`, `checkbox`. A regular plugin gets the values in
`td.settings`, an advanced one in the `start` message.

## The `td` object (regular plugins)

| Call | Meaning |
|---|---|
| `td.action(id, (params, info) => …)` | run an action; return value = message, an **object** = data (see above), `throw` = error |
| `td.every(ms, () => …)` | timer, at least 1000 ms |
| `td.fire(trigger, data)` | fire an own trigger |
| `td.http(request)` | internet: `{ method, url, headers, body, json }` → `{ status, ok, body, json() }` |
| `td.values.get(name)` / `td.values.set(name, value)` | values (permission `values`) |
| `td.notify(title, text)` | notification (permission `notify`) |
| `td.on(event, (data) => …)` | react to TouchDeck events, e.g. `page_view`, `app_focus`, `timer_done`, `value_change`; `'*'` = all (permission `events`) |
| `td.live.set(id, value)` | own live display from `lives`: text or `{ text, value, number, on, series }` (see below) |
| `td.deck.pages()` | pages with buttons `[{ id, name, buttons: [{ id, title }] }]` (permission `deck`) |
| `td.deck.showPage(page)` | show a page (ID or name) on all devices (permission `deck`) |
| `td.deck.setLook(button, { title, color, textColor, icon })` / `td.deck.resetLook(button)` | change or reset the look of a button (permission `deck`) |
| `td.deck.timer(name, op, seconds)` | control a timer: `start`, `stop`, `reset`, `toggle` (permission `deck`) |
| `td.saver.set({ title, text, items: [{ label, text }], color })` / `td.saver.clear()` | card on the screensaver below the clock (permission `deck`; advanced plugins: `call` with `saver.set` / `saver.clear`) |
| `td.status()` | `{ version, devices: [{ name, ip, page }], obs, twitch, discord }` (permission `status`) |
| `td.log(…)` / `td.warn(…)` / `console.log(…)` | log |
| `td.settings` | the user's settings |
| `td.plugin` | `{ id, name, version }` |

### Live displays with numbers and graphs

```js
td.live.set('power', { text: '35.2 MW', number: 35.2 });            // real number for graphs
td.live.set('power', { text: '66 MW', number: 66,
                       series: { Steam: 30.5, Solar: 12, Nuclear: 23.5 } }); // several series (stacked)
td.live.set('progress', { text: '40 %', value: 40, on: true });     // bar 0–100, look “on”
```

## Ready-made pages

If there are `.tdprofile` files in the plugin folder (also in subfolders, up to three levels; a
folder `pages/` is left out in the display), TouchDeck shows them with the plugin and under
**Pages › Ready-made pages**. One click imports them. You export a page in the editor via the
page list › “⋯” › Export profile.

## Messages (advanced plugins)

See [[Advanced plugins|Advanced-Plugins]].
