# Submitting a new item

## Checklist before you start

- [ ] The package imports and works in Cuebot (you tried the copy).
- [ ] Nothing was left out on export.
- [ ] Every file in it is yours or allowed under the license you pick.
- [ ] You have a 1280 × 720 preview (at most 2 MB).

## The folder

```
items/
  neon-scene/
    item.json
    package.cuebot-overlay
    preview.png          (or preview.jpg / preview.webp)
```

- The folder name is the item's id: lower-case letters, digits and dashes, 2 to 49 characters, unique in the
  gallery. Pick something descriptive (`neon-scene`, `pixel-alert-box`).
- Exactly these three files; nothing else may be in the folder.

## item.json

| Field | Required | Notes |
| --- | --- | --- |
| `name` | yes | Up to 80 characters, shown in Cuebot. |
| `author` | yes | Up to 60 characters; your name or channel. |
| `description` | yes | Up to 500 characters: what it is, what it shows, anything the user should set after importing. |
| `kind` | yes | `overlay` or `widget`; must match the package. |
| `license` | yes | `MIT`, `CC-BY-4.0` or `CC0-1.0`. |
| `tags` | no | Up to 8 short words. |
| `originalCode` | when needed | `true` if the package has widget code that is not Cuebot's own, which you wrote. |

## The pull request

1. One item per pull request (it makes review quick).
2. Run `python tools/gallery.py check`, then `python tools/gallery.py index`, and commit `index.json` with the item.
3. Title: `Add <name>`. Tick every box in the template; a box you cannot tick means the item cannot be accepted yet.
4. Wait for **Check items** to pass and for a maintainer's review. Answer questions in the pull request.

The step-by-step version, including doing it all in the browser, is in [[Detailed guide]].
