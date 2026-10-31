# Cuebot gallery wiki

The Cuebot gallery is where streamers share overlays and widgets made in [Cuebot](https://github.com/TechDaddyKB/cuebot).
Every item is a one-file Cuebot package plus a preview and a short description. Cuebot lists the gallery on its
**Overlays & Widgets** page (**Browse gallery…**) and imports an item with one click.

Nothing goes live on its own: every item arrives as a pull request and appears in Cuebot only after a maintainer
reviews and merges it.

## Start here

| I want to… | Read |
| --- | --- |
| Share something for the first time, step by step | [[Detailed guide]] |
| Make a good item in Cuebot (design, export, preview) | [[Creating an item]] |
| Send a new item | [[Submitting a new item]] |
| Change or remove an item I already shared | [[Updating or removing an item]] |
| Know exactly what the checks look for | [[Item format and checks]] |
| Make the preview image | [[Preview images]] |
| Understand what I may share, and the licenses | [[Licenses and rights]] |
| Report an item, or ask for a takedown | [[Reporting and takedowns]] |
| Review pull requests (maintainers) | [[Reviewing submissions]] |
| Quick answers | [[FAQ]] |

## The short version

1. In Cuebot, build your overlay, then **Share → Export package…**.
2. Make a 1280 × 720 preview image.
3. Add `items/<your-item>/` with `package.cuebot-overlay`, `preview.png` and `item.json` to a fork of
   [cuebot-gallery](https://github.com/TechDaddyKB/cuebot-gallery).
4. Run `python tools/gallery.py index`, commit, and open a pull request.

Only share what is yours: Cuebot's own widgets, your settings and designs, and code, images, sounds and fonts you made
or may share. Widgets bought from a creator are not accepted.
