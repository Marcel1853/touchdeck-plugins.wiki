# Regular plugins

Regular plugins are JavaScript and run **sandboxed** in a small JS engine of their own
inside TouchDeck. They have no access to files, programs, keyboard or mouse.
`require`, `fetch`, `process` and the like do not exist. Everything goes through the
object `td`.

## Actions

```js
td.action('send', (params, info) => {
  // params: the fields of the action, placeholders like {Value} are already filled in
  // info.buttonId: the button that triggered it (if any)
  // info.event: data of the triggering event, e.g. info.event['Event.User']
  return 'Sent';                       // optional: message
});
```

Every action must be described in `plugin.json` under `actions` with the same `id`s.
The `fields` define what the user enters in the editor – see [[Reference]].

## Triggers

Describe them in `plugin.json` under `triggers`, fire them in code:

```js
td.fire('new', { channel: 'general', User: 'anna' });
```

In TouchDeck the user creates an event with this trigger. The trigger's fields act as
filters: if a field is filled in, it must equal the entry of the same name in the
data; empty fields always match. All data is available in the event's actions as
`{Event.channel}`, `{Event.User}` and so on.

## Settings

For things like API keys or addresses. Describe them in `plugin.json` under
`settings`; the user fills them in under **Plugins › Installed**:

```js
const token = td.settings.token;
```

After saving, TouchDeck restarts the plugin.

## Values

Needs the permission `"values": true`.

```js
const n = Number(td.values.get('Counter')) || 0;
td.values.set('Counter', n + 1);
```

Values are TouchDeck's variables: buttons show them with `{Name}`, events react to
changes.

## Internet

Needs the addresses under `permissions.http`:

```json
"permissions": { "http": ["api.example.com", "*.example.org", "lan"] }
```

- `api.example.com` – exactly this address
- `*.example.org` – all subdomains
- `lan` – devices on the home network (e.g. `192.168.…`, `….local`)

```js
const res = td.http({
  method: 'POST',
  url: 'https://api.example.com/message',
  headers: { Authorization: `Bearer ${td.settings.token}` },
  json: { text: 'Hello' },
});
if (!res.ok) throw new Error(`Error ${res.status}`);
const data = res.json();
```

Short form for GET: `td.http('https://api.example.com/status')`. Redirects are not
followed, responses are limited to 1 MB, requests stop after 10 seconds.

## Timers

```js
td.every(30000, () => {
  td.values.set('Status', td.http('https://api.example.com/status').body);
});
```

At least 1 second. For live displays on buttons simply set a value and let the button
show the live display "Value of a variable".

## Notifications and log

```js
td.notify('Done', 'The upload has finished');   // needs "notify": true
td.log('Info'); td.warn('Careful'); console.log('works too');
```

## Limits

| | |
|---|---|
| Memory | 32 MB |
| Computing time | 5 seconds per call (then it is stopped) |
| Size | 10 MB, only files in the root folder (`.js`, `.json`, `.md`, `.txt`, images) |

All calls are synchronous, no `await` needed. Each plugin runs in its own thread, slow
requests don't hold up TouchDeck.

Complete example:
[`examples/example`](https://github.com/Marcel1853/touchdeck-plugins/tree/main/examples/example)
