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
