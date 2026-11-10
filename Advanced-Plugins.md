# Advanced plugins

Advanced plugins are **own programs** in any language. TouchDeck starts them and
exchanges messages with them. They are **not sandboxed** and can do everything the
user can do on the PC.

> Only use them if a [[regular plugin|Regular-Plugins]] is not enough – for example for
> files, other programs or hardware.

## For users

- Advanced plugins only run in **advanced mode** (Plugins › Advanced). Turning it on
  shows a warning, then the user has to type a confirmation phrase.
- Every advanced plugin is confirmed once more when it is installed.
- If the mode is off they are blocked and their actions disappear from the editor.

## plugin.json

Instead of `main` there is a start command:

```json
{
  "id": "my-tool",
  "name": "My tool",
  "version": "1.0.0",
  "license": "MIT",
  "native": { "command": ["python3", "plugin.py"] },
  "actions": [{ "id": "go", "label": "Go", "fields": [] }],
  "triggers": [{ "id": "done", "label": "Done" }],
  "settings": [{ "key": "target", "label": "Target", "type": "text" }]
}
```

- The command runs **without a shell** in the plugin folder.
- `./name` means a file in the plugin folder (e.g. a compiled program); `python3`,
  `node` etc. are looked up in the search path.
- The environment variable `TOUCHDECK_PLUGIN_DIR` contains the plugin folder.
- On Windows, `python3` is often called `python`; TouchDeck finds it either way.
- `"platforms": ["linux", "windows"]` states which systems the plugin runs on (missing
  means everywhere). If it needs Linux tools such as xclip or `/proc`, write
  `["linux"]` – the marketplace then shows “Linux only” on Windows.
- Subfolders and any files are allowed (up to 80 MB); executable files keep their
  executable bit.

## Game mods

An advanced plugin can bring the mod its game needs and let TouchDeck put it into
the game's mod folder with one click (plugin card › “🧩 Install mod”):

```json
"mods": [{
  "name": "TouchDeck Bridge",
  "file": "TouchDeckBridge_*.zip",
  "unpack": true,
  "keep": ["TouchDeckBridge/settings.json"],
  "conflicts": ["TouchDeckBridge-dev"],
  "targets": {
    "linux":   ["{steamGame:294100}/Mods"],
    "windows": ["{steamGame:294100}/Mods"],
    "proton":  ["{proton:1062090}/Documents/Timberborn/Mods"]
  },
  "page": "https://steamcommunity.com/sharedfiles/filedetails/?id=…",
  "hint": { "en": "Switch the mod on in the game.", "de": "Mod im Spiel einschalten." }
}]
```

| Field | Meaning |
|---|---|
| `file` | File in the plugin. A `*` stands for the version: TouchDeck takes the newest matching file and reads the version from its name, so a mod update only means replacing the ZIP. |
| `release` | Instead of `file`: `{ "repo": "owner/repo", "asset": "Mod_*.zip" }` – TouchDeck takes the matching file from the repo's **latest GitHub release**; the version comes from the `*` or the release tag. The regular update check looks for new releases, the card then offers “Update mod”. |
| `url` | Instead of `file`: a fixed download link on `https://github.com/…`. Then give `version`. |
| `sha256` | Optional checksum; TouchDeck refuses files that do not match. |
| `unpack` | `true`: unpack the ZIP into the folder (RimWorld, Timberborn). Otherwise the file is copied as is (Factorio) and older files matching the same pattern are removed. |
| `keep` | Files the mod writes itself (settings), kept when updating. |
| `conflicts` | Other versions TouchDeck must not touch (e.g. a development folder). If one is there, TouchDeck shows it and does not install. |
| `targets` | Mod folders per system. `proton` = Windows game under Linux. Placeholders: `{home}`, `{appdata}`, `{localappdata}`, `{documents}`, `{steamGame:APPID}` (game folder in any Steam library), `{proton:APPID}` (user folder in the Proton prefix). Folders that do not exist on the PC are left out. |
| `workshop` | `{ "steamApp": "294100", "item": "3012345678" }` – the mod is in the Steam Workshop. The card shows “Subscribe in the Steam Workshop” (opens Steam); Steam downloads and updates it. If it is already subscribed, TouchDeck sees it and offers no second copy. Can stand alone without `targets`. |
| `factorioPortal` | Name of the mod in the Factorio mod portal. TouchDeck shows the newest version and reports updates. Downloading needs the user's Factorio username and token (Settings › Factorio mod portal, optional); without them the card links to the portal and says to download it in the game. |
| `page` | Optional link to another mod page. |
| `hint` | Shown after installing, e.g. that the mod has to be switched on in the game. |

TouchDeck asks before installing, shows the target folder and offers “Update mod” when the plugin
brings a newer version; the regular update check also reports new mod versions (GitHub releases,
Factorio mod portal). Nothing is written outside the target folder.

## Messages

One JSON message per line: from TouchDeck on **stdin**, to TouchDeck on **stdout**.
Everything on **stderr** goes into the log. There is no open network port.

**From TouchDeck**

```json
{"type":"start","plugin":{"id":"…","name":"…","version":"…"},"settings":{…},"touchdeck":"0.12.3"}
{"type":"action","requestId":"r_1","id":"go","params":{…},"info":{"buttonId":"…","event":{…}}}
{"type":"value","requestId":"…","value":"…"}
{"type":"event","kind":"page_view","data":{…}}
{"type":"reply","requestId":"c1","ok":true,"result":…}
{"type":"stop"}
```

**To TouchDeck**

```json
{"type":"result","requestId":"r_1","ok":true,"message":"Done"}
{"type":"result","requestId":"r_1","ok":false,"error":"What went wrong"}
{"type":"result","requestId":"r_1","ok":true,"data":{"players":7,"memory":4210}}
{"type":"setValue","name":"Status","value":"running"}
{"type":"getValue","requestId":"g1","name":"Status"}
{"type":"fire","trigger":"done","data":{"File":"image.png"}}
{"type":"notify","title":"Done","body":"…"}
{"type":"log","level":"info","message":"…"}
{"type":"call","requestId":"c1","op":"deck.showPage","args":{"page":"OBS"}}
```

- `event`: TouchDeck events (page opened, program in foreground, timer finished …) arrive on their
  own, without a permission.
- `call` with the answer `reply`: the same functions as `td.live` / `td.deck` / `td.status` for
  regular plugins – `live.set` (`id`, `value`), `deck.pages`, `deck.showPage` (`page`),
  `deck.setLook` (`button`, `look`), `deck.resetLook` (`button`), `deck.timer` (`name`, `op`,
  `seconds`), `saver.set` (`title`, `text`, `items`, `color`), `saver.clear`, `status`. Advanced
  plugins need no permission for this, `live.set` only the ID in `lives`.
- `result` with `data`: returning data, see [[Reference]].

- Every `action` needs exactly one `result` with the same `requestId` (within 30
  seconds).
- After `stop` the program has 2 seconds to clean up.
- If the program crashes, TouchDeck restarts it – at most three times per minute,
  then it stays stopped with an error message.
- After the settings change, TouchDeck restarts the program.

## Example in Python

```python
import json, sys

def send(msg):
    sys.stdout.write(json.dumps(msg, ensure_ascii=False) + "\n")
    sys.stdout.flush()

for line in sys.stdin:
    msg = json.loads(line)
    if msg["type"] == "action" and msg["id"] == "go":
        send({"type": "result", "requestId": msg["requestId"], "ok": True, "message": "Here we go"})
    elif msg["type"] == "stop":
        break
```

Important: `flush()` after every message, otherwise it stays in the buffer.

## Example in Node.js

```js
import readline from 'node:readline';
const send = (msg) => process.stdout.write(`${JSON.stringify(msg)}\n`);

readline.createInterface({ input: process.stdin }).on('line', (line) => {
  const msg = JSON.parse(line);
  if (msg.type === 'action') send({ type: 'result', requestId: msg.requestId, ok: true, message: 'Here we go' });
  else if (msg.type === 'stop') process.exit(0);
});
```

Complete examples:
[`example-python`](https://github.com/Marcel1853/touchdeck-plugins/tree/main/examples/example-python) and
[`example-node`](https://github.com/Marcel1853/touchdeck-plugins/tree/main/examples/example-node).

## Dependencies

The program runs with whatever is installed on the user's PC. The easiest way is to
use only the standard library or ship dependencies in the repo (e.g. `node_modules`
or a compiled program). State the requirements in the plugin's README (e.g.
"Python 3.10 or newer").
