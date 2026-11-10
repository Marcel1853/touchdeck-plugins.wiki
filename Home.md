# TouchDeck plugins – guide

🇩🇪 [[Deutsch|Startseite]]

Plugins add new **actions** (for buttons, events and flows) and new **triggers** (for
events) to TouchDeck.

## Two kinds

| | Regular plugins | Advanced plugins |
|---|---|---|
| Language | JavaScript | any (Python, Node.js, Rust, …) |
| Runs | sandboxed inside TouchDeck | as its own program |
| May do | only what `plugin.json` declares | everything (full rights) |
| For users | install right away | only in advanced mode, at their own risk |
| Use it for | almost everything: web APIs, devices on the home network, values, counters | when files, other programs or hardware are needed |

**Rule of thumb:** if a regular plugin can do it, write a regular one. Users are much
happier to install it.

## Contents

**Introduction**
- [[Getting started|Getting-Started]] – your first plugin in five minutes
- [[Publishing]] – put it on GitHub and into the marketplace

**Guides**
- [[Regular plugins|Regular-Plugins]] – actions, triggers, settings, values, internet, timers
- [[Advanced plugins|Advanced-Plugins]] – own programs, messages, examples in Python and Node.js

**Reference**
- [[Reference]] – `plugin.json`, translations, field types, the `td` object, messages
- [[Icon packs|Icon-Packs]] – image collections and designs, on their own or bundled with a plugin

**More**
- [[Guidelines]] – what makes a good plugin, licenses
- [[Troubleshooting]] – when something doesn't work

## What a plugin can bring

- **Actions and triggers** – the core of every plugin.
- **Live displays** on buttons, also as graphs, and **cards on the screensaver**.
- **Data** returned by an action, which TouchDeck shows as a list.
- **Ready-made pages** (`.tdprofile`) that users import with one click.
- **Icon packs and designs** that are installed along with the plugin.
- **Game mods** (advanced plugins): TouchDeck finds the game's mod folder and installs the mod
  with one click.
- **Translations** for every text – TouchDeck comes in eight languages and falls back to English.
- **Updates**: TouchDeck checks for new versions by itself and tells the user.

Examples to copy are in the repo under
[`examples/`](https://github.com/Marcel1853/touchdeck-plugins/tree/main/examples).
