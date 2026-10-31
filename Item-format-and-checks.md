# Item format and checks

Every pull request and every push to `main` runs **Check items** (`python tools/gallery.py check`). You can run the
same command locally; it needs only Python 3.

## The package (`package.cuebot-overlay`)

A zip file Cuebot writes:

```
package.json                 what is in it (see below)
widgets/w1/widget.html       each widget's panes...
widgets/w1/widget.css
widgets/w1/widget.js
widgets/w1/fields.json
widgets/w1/data.json         ...its settings
widgets/w1/override.css      ...and its My CSS
assets/<sha256>.<ext>        uploaded images, video, sounds and fonts, named by their content
```

`package.json`:

```json
{
  "format": "cuebot-overlay",
  "version": 1,
  "kind": "overlay",
  "name": "Neon scene",
  "width": 1920,
  "height": 1080,
  "layers": [ { "name": "Chat box", "type": "custom", "x": 20, "y": 460, "width": 480, "height": 600,
                "opacity": 1, "rotation": 0, "visible": true, "enter": {"name": "fadeIn", "duration": 1},
                "exit": {"name": "none", "duration": 1}, "widget": "w1" } ],
  "widgets": { "w1": { "name": "Chat box", "builtIn": null, "cuebot": true } },
  "assets": [ "…sha256….png" ],
  "leftOut": []
}
```

## What the check enforces

| Rule | Why |
| --- | --- |
| The folder name is 2 to 49 lower-case letters, digits or dashes | It is the item's id and part of its address |
| The folder has `item.json`, `package.cuebot-overlay` and exactly one `preview.png/.jpg/.webp`, nothing else | Predictable items |
| `item.json` has `name` (≤ 80), `author` (≤ 60), `description` (≤ 500), `kind`, `license`, up to 8 `tags` | Shown in Cuebot |
| The package is a zip of at most 25 MB that unpacks to at most 100 MB | Download size, zip bombs |
| It contains only `package.json`, `widgets/w<n>/<pane>` and `assets/<sha256>.<ext>` | No stray or unsafe paths |
| `package.json` is a version 1 Cuebot package of the `kind` in `item.json` | Cuebot can import it |
| Nothing was left out (`leftOut` empty, no layer marked left out) | Items must work when imported |
| Every widget is Cuebot's own (`"cuebot": true`), or `item.json` has `"originalCode": true` | No bought or copied code |
| Every asset's SHA-256 matches its name, its type is one overlays use, and `assets` lists exactly the files present | Integrity |
| The preview is at most 2 MB | Fast gallery |
| `index.json` matches the items (`python tools/gallery.py index`) | Cuebot reads the gallery from it |

## What Cuebot does on import

- Downloads the package only from this repository, checks its size and SHA-256 against `index.json`.
- Overlay items become a new overlay with a new link; widget items are added to the overlay the user picks.
- Cuebot's alert box and media player always run Cuebot's own code; only their settings come from the package.
- Widget code runs in Cuebot's sandboxed widget frames, like any widget.

## index.json

Generated; never edit it by hand. Each entry has the item's fields plus `package`, `preview`, `size` and `sha256`.
