# Guidelines

What makes a good plugin – and what will not be accepted into the marketplace.

## Good

- **As few rights as possible.** Only the addresses under `permissions.http` that are
  really needed. No advanced plugin if a regular one is enough.
- **Clear names.** Actions describe what happens ("Turn light on", not "Action 1").
- **Understandable errors.** `throw new Error('Bridge not reachable – check the address
  in the settings')` instead of technical messages.
- **Economical.** Timers no more often than needed, keep network requests short.
- **Documented.** README with description, setup and a screenshot.
- **Translated.** Texts in English and, if possible, in your language – see
  [[Reference]].
- **Versioned.** Releases with a version number and a short changelog.

## License: public does not mean free

Plugins have to be public so that everyone can read the code before installing it.
That does **not** mean anyone may copy or reuse it.

- Put a `LICENSE` file into the repo and the license name into `plugin.json`
  (`"license": "MIT"`). TouchDeck shows it before installing.
- **Without a license all rights stay with the author**: others may read the code, but
  not copy, change or publish it.
- Open licenses if reuse is welcome: MIT, Apache-2.0, GPL-3.0. Otherwise e.g.
  `"license": "All rights reserved"`.

## Not allowed

- Collecting or sending users' data without their knowledge.
- Hidden features that are not mentioned in the README.
- Code downloaded from the internet that is not in the repo (for advanced plugins):
  whatever runs must be readable in the repo. The one exception are game mods installed through
  `mods` – they come from the plugin folder or from GitHub, and their source must be public too.
- A plugin that only works on one system without saying so: state it with `platforms`.
- Plugins that violate others' rights (e.g. foreign images or trademarks without
  permission).

## Images

Only use images you made yourself or that come with a suitable license.
