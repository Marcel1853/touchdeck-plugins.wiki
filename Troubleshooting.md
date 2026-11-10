# Troubleshooting

| Problem | Solution |
|---|---|
| Plugin doesn't start | Check **Logs**; usually a typo in `plugin.js` or `plugin.json` |
| "No permission for …" | Address missing in `permissions.http`, or `values`/`notify` missing |
| "The plugin computed for too long" | An action needed more than 5 seconds of computing time – check loops |
| "out of memory" | More than 32 MB of memory – don't collect large data in memory |
| Action missing in the editor | Compare the `id` in `plugin.json` and in `td.action`; is the plugin enabled? |
| Changes don't show up | In test mode click **Reload** |
| "The repo doesn't exist or is private" | Make the repo public on GitHub |
| "plugin.json is missing in the repo" | `plugin.json` must be in the root folder |
| Advanced plugin "blocked" | Turn on advanced mode (Plugins › Advanced) |
| Advanced plugin doesn't answer | `flush()` after every output; one `result` with the same `requestId` per `action` |
| Advanced plugin "crashed several times" | Error output on stderr is under **Logs**; start the program by hand in the plugin folder and test it |
| Texts appear in English | The plugin has no translation for your language – then English is used, otherwise German |
| Marketplace shows “Linux only” / “Windows only” | The plugin states its systems with `platforms` and does not run on yours |
| “GitHub has counted too many requests” | GitHub allows 60 requests per hour without a login; TouchDeck names the time from which it works again |
| Update is not offered | Was `version` in `plugin.json` raised? TouchDeck checks one minute after start and every six hours – or click **Check for updates** |
| “Install mod” is missing, “game not found on this PC” | The game is not installed, or its mod folder is somewhere the plugin does not look – install the mod by hand as the plugin's README says |
| “Another version is in the mod folder” | TouchDeck does not install next to it (the game would load the mod twice) – remove that version yourself first |
| Mod “installed via the Steam Workshop” | Steam keeps it up to date; TouchDeck offers no second copy |
| Factorio mod cannot be downloaded | Download it in the game (main menu › Mods), or enter your Factorio username and token under Settings › Factorio mod portal |
| Advanced plugin does not start on Windows | Is Python installed from python.org (not only the Microsoft Store placeholder)? Windows support is a very early alpha |
