# Publishing

TouchDeck only installs plugins from **public GitHub repos**. That way everyone can
read the source before installing a plugin.

## 1. Create a repo

- Public repo, e.g. `touchdeck-my-plugin`.
- `plugin.json` and code in the **root folder** (not in a subfolder).
- A `README.md` with a description, a screenshot and – for advanced plugins – the
  requirements.
- A license (`LICENSE` file and `license` in `plugin.json`) so others know what they
  may do with the code – see [[Guidelines]].

## 2. Create a release

On GitHub under **Releases › Draft a new release** create a tag like `v1.0.0`.
TouchDeck always installs the latest release, or the default branch if there is no
release. With releases users only get finished versions, not every work in progress.

For an update, raise `version` in `plugin.json` and create a new release. Users get it
via **Check for updates**.

## 3. Share without the marketplace

Anyone can install the plugin right away, even without a marketplace entry: open
**Plugins › Marketplace**, enter `your-name/touchdeck-my-plugin` (or the GitHub link) at
the top and click **Check**. TouchDeck then points out that the plugin is not in the
marketplace and that installing it is at the user's own risk.

## 4. Into the marketplace

Open a pull request against
[Marcel1853/touchdeck-plugins](https://github.com/Marcel1853/touchdeck-plugins) with a
new entry in `plugins.json`:

```json
{
  "repo": "your-name/touchdeck-my-plugin",
  "name": { "en": "My plugin", "de": "Mein Plugin" },
  "description": { "en": "What it does, in one sentence", "de": "Was es macht, in einem Satz" },
  "author": "Your name",
  "license": "MIT"
}
```

If your plugin lives in a sub-folder of a repo (several plugins in one repo), add
`"path": "folder/of/the/plugin"`. If it only runs on some systems, add the same
`"platforms"` list as in your `plugin.json`, e.g. `["linux"]`. In TouchDeck you can also enter `owner/repo/folder`.

Your `README.md` is shown in the marketplace as the description (button “📖 Description”) –
write it in English. If there is a `README.<language>.md` for the user's language (e.g.
`README.de.md`, `README.pt-BR.md`), TouchDeck shows that one instead. Relative images such as
`![Screenshot](screenshot.png)` are loaded from your repo.

Please read the [[Guidelines]] first.

## What TouchDeck checks when installing

- The repo is public.
- `plugin.json` is valid.
- The user sees source, version, license and permissions and confirms.
- Exactly the checked version is installed: if any file changes between preview and
  installation, TouchDeck aborts.

## Updates

TouchDeck checks for new versions of plugins installed from GitHub or the marketplace one minute after
it starts and then every six hours. For an update:

1. Raise `version` in `plugin.json` (e.g. `1.2.0` → `1.3.0`).
2. Push it or create a new release.

Users then see “Update to 1.3.0” and update with one click; their settings are kept. Changed ready-made
pages (`.tdprofile`) are replaced if they want. Bundled icon packs need a higher `version` in
`pack.json` to be updated too. Game mods are compared by their version (from the file name or the
GitHub release); the plugin card then offers “Update mod”.
