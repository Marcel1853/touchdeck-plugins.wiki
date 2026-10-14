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
(`pt-br`). Identifiers (`id`, `key`) always stay the same – only what is shown gets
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

### Settings

```json
{ "key": "token", "label": "API key", "type": "password", "default": "" }
```

Types: `text`, `password`, `number`, `checkbox`. A regular plugin gets the values in
`td.settings`, an advanced one in the `start` message.

## The `td` object (regular plugins)

| Call | Meaning |
|---|---|
| `td.action(id, (params, info) => …)` | run an action; return value = message, `throw` = error |
| `td.every(ms, () => …)` | timer, at least 1000 ms |
| `td.fire(trigger, data)` | fire an own trigger |
| `td.http(request)` | internet: `{ method, url, headers, body, json }` → `{ status, ok, body, json() }` |
| `td.values.get(name)` / `td.values.set(name, value)` | values (permission `values`) |
| `td.notify(title, text)` | notification (permission `notify`) |
| `td.log(…)` / `td.warn(…)` / `console.log(…)` | log |
| `td.settings` | the user's settings |
| `td.plugin` | `{ id, name, version }` |

## Messages (advanced plugins)

See [[Advanced plugins|Advanced-Plugins]].
