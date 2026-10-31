# Detailed guide: from an idea to the gallery

This walks through everything once, start to finish. It assumes no experience with GitHub. Later pages go deeper on
each part.

## What you need

- Cuebot (with its overlay server on: **Servers** page → Overlays).
- A GitHub account (free).
- Python 3 for one command (no packages to install). If you would rather not install it, see
  [Option B](#option-b-all-in-the-browser) below; a maintainer can run it for you.

## Part 1: build it in Cuebot

1. Open **Overlays & Widgets** and create an overlay with **+ Overlay** (pick the canvas: 1920 × 1080 is the
   usual one).
2. Add what you want from **Add Cuebot widget** (chat box, alert box, labels, goals, event list, credits, countdown,
   emote rain, hype cup, hype boss, polls, giveaway, media player, charity, products, seasonal effects).
3. Arrange it with **Design…** (drag, resize, rotate, animations; text, image, video and slideshow layers).
4. Style each widget with **Edit…**: settings, colours, fonts, **My CSS**; the alert box opens the alert designer
   for each alert type and its variations.
5. Try it with sample events: in the widget editor or designer use **Emulate**, or watch the overlay link in a
   browser while chatting on stream.

Images, videos, sounds and fonts you upload in Cuebot travel inside the package. Files linked from other websites
do not; see [[Item format and checks]].

## Part 2: export the package

1. On the overlay's row choose **Share → Export package…** and save, for example, `neon-scene.cuebot-overlay`.
   - To share a single widget (say, an alert box with all its designs) use **Share** on that widget's row instead.
     That makes a *widget* item.
2. If the overlay has widgets whose code is not Cuebot's own, the plain export leaves them out and says which. Use
   **Export with custom widget code (I own the rights to share it)** only when you wrote that code yourself. The
   gallery does not accept packages with widgets left out.
3. Check it: on the same page use **Import package…** and open the file. A copy of the overlay appears; open its
   link and make sure it looks right. Then delete the copy.

## Part 3: make the preview

Take a 1280 × 720 screenshot of the overlay doing something (an alert showing, chat filled in). Save it as
`preview.png` (PNG, JPG or WebP; at most 2 MB). Tips in [[Preview images]].

## Part 4: write item.json

```json
{
  "name": "Neon scene",
  "author": "YourName",
  "description": "Chat box and alert box in neon pink and cyan, with a follower goal.",
  "kind": "overlay",
  "license": "CC-BY-4.0",
  "tags": ["neon", "chat", "alerts", "goal"]
}
```

- `kind`: `overlay` for a whole overlay, `widget` for a single widget.
- `license`: `MIT`, `CC-BY-4.0` or `CC0-1.0` ([[Licenses and rights]]).
- Add `"originalCode": true` only if the package contains widget code you wrote (not Cuebot's own).

## Part 5: send it

### Option A: with git (recommended)

```bash
# once: fork https://github.com/TechDaddyKB/cuebot-gallery on GitHub (Fork button), then
git clone https://github.com/<you>/cuebot-gallery.git
cd cuebot-gallery
git checkout -b add-neon-scene
mkdir -p items/neon-scene
# copy package.cuebot-overlay, preview.png and item.json into items/neon-scene/
python tools/gallery.py check      # shows any problem; fix and run again
python tools/gallery.py index      # updates index.json
git add items/neon-scene index.json
git commit -m "Add Neon scene"
git push -u origin add-neon-scene
```

Then open the link git prints (or your fork on GitHub) and press **Compare & pull request**. Fill in the template
and tick the boxes.

### Option B: all in the browser

1. Fork the repository (Fork button).
2. In your fork go to `items/`, choose **Add file → Upload files**, and drag your three files in. In the path box
   type `items/neon-scene/` first so they land in their own folder. Commit to a new branch.
3. Open the pull request. The check will say `index.json is out of date`: write in the pull request that you could
   not run the index command, and a maintainer will update it for you.

## Part 6: after you open the pull request

- The **Check items** job runs within a minute or two. A red cross means a problem; open **Details** to read it
  (the messages say what to change). Push a fix to the same branch and it runs again.
- A maintainer imports your item, looks at it and either merges it or asks for changes.
- Once merged it shows in every Cuebot's **Browse gallery…** list (it may take a few minutes for GitHub's cache).

To change it later, see [[Updating or removing an item]].
