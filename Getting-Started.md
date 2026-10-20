# Getting started

Your first plugin in five minutes: a button that says "Hello, name!".

## 1. Create a folder

A plugin is a folder with two files:

```
my-plugin/
├── plugin.json   description: name, actions, permissions
└── plugin.js     the code
```

## 2. plugin.json

```json
{
  "id": "my-plugin",
  "name": { "en": "My plugin", "de": "Mein Plugin" },
  "version": "1.0.0",
  "author": "Your name",
  "license": "MIT",
  "description": "My first TouchDeck plugin",
  "actions": [
    {
      "id": "hello",
      "label": { "en": "Say hello", "de": "Hallo sagen" },
      "icon": "👋",
      "fields": [{ "key": "name", "label": "Name", "type": "text" }]
    }
  ]
}
```

The plugin `id` consists of lowercase letters, digits and dashes and must be unique.
Keep identifiers (`id`, `key`) in English and ASCII; the texts shown to users can be
translated (see [[Reference]]).

## 3. plugin.js

```js
td.action('hello', (params) => {
  return `Hello, ${params.name || 'world'}!`;
});
```

Whatever the function returns shows up as a message in the editor and in the log.
`throw new Error('…')` reports an error.

## 4. Try it in TouchDeck

1. Open **Plugins › Develop**, enter the folder (e.g. `~/my-plugin`) and click **Load** – or
   choose a **ZIP file** of the plugin (test mode, it is unpacked and loaded).
2. Create a button, add the action "Say hello" from **Plugins › My plugin** in the
   action editor and press **Test**.
3. After changing the code, click **Reload** on the plugin. Output of `td.log` is
   shown under **Logs**.

## What next?

- More possibilities: [[Regular plugins|Regular-Plugins]]
- All fields and functions: [[Reference]]
- Done? [[Publishing]]
