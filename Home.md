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

**More**
- [[Guidelines]] – what makes a good plugin, licenses
- [[Troubleshooting]] – when something doesn't work

Examples to copy are in the repo under
[`examples/`](https://github.com/Marcel1853/touchdeck-plugins/tree/main/examples).
