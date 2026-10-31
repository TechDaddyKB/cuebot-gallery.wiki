# Updating or removing an item

Only the item's author (or a maintainer) may change or remove it. Pull requests changing someone else's item are
closed; open an issue to suggest a change instead.

## Updating

1. Make the change in Cuebot (it is easiest to keep the overlay you exported from). Export it again with
   **Share → Export package…**.
2. In your fork, on a new branch, replace the files in `items/<id>/`:
   - `package.cuebot-overlay` with the new export;
   - `preview.*` if it looks different (keep exactly one preview file);
   - `item.json` if the name, description, tags or license change.
3. Keep the folder name: it is the item's id, and changing it makes it a different item.
4. Run `python tools/gallery.py check` and `python tools/gallery.py index`, commit both the item and `index.json`.
5. Open a pull request titled `Update <name>` and say what changed in a sentence (for example "fixed the tip
   alert's sound, added a raid design").

After it is merged, Cuebot shows the new version. People who imported the old one keep theirs; they import again to
get the update (Cuebot makes a new overlay, so their old one is not overwritten).

### Changing the license

You can move to a more open license (for example CC-BY-4.0 to CC0-1.0) at any time. Copies people already took keep
the license they came with.

## Removing

Open a pull request that deletes the `items/<id>/` folder and updates `index.json` (`python tools/gallery.py
index`), titled `Remove <name>`. Or open an issue asking a maintainer to remove it.
