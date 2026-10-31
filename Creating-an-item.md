# Creating an item

## Overlay or widget?

- **Overlay item** (`"kind": "overlay"`): a whole canvas with every layer. Importing makes a new overlay with its
  own OBS link. Good for complete scenes (starting soon, just chatting, gameplay frame).
- **Widget item** (`"kind": "widget"`): one widget with its settings, such as an alert box with designs for every
  alert type, or a styled chat box. Importing adds it to an overlay the user picks. Good for things people mix into
  their own scenes.

## What travels in a package

| Travels | Does not travel |
| --- | --- |
| Every layer's place, size, rotation, opacity, visibility and animations | The overlay's link (the importer gets a new one) |
| Text, image, video and slideshow layers and their settings | Files linked from other websites (they stay links) |
| Cuebot's widgets with all their settings, designs and **My CSS** | Widgets whose code is not Cuebot's own, unless you export with your code |
| Images, video, sounds and fonts uploaded in Cuebot | Your stream totals, chat, points, giveaways or any account data |

## Good practice

- **Design for 1920 × 1080** unless the item is meant for something else (say so in the description).
- **Use uploaded files** rather than links to other sites, so the item keeps working if that site changes. Upload
  them in the designer or the widget editor; they are stored inside Cuebot and exported with the package.
- **Fonts:** Google Fonts names work everywhere. Uploaded font files travel in the package.
- **Name the layers** in the designer so the importer knows what is what.
- **Leave sensible defaults** in settings that are personal: generic goal titles, no channel names, no links to
  your socials unless that is the point of the item.
- **Test with Emulate** on every alert type you designed, and with long names and long messages.
- **Keep it small:** the package can be at most 25 MB. Compress videos (WebM or MP4, 720p is plenty for most
  alerts) and sounds (MP3 or OGG).

## Your own widget code

You can write a widget from scratch (Cuebot's widget editor, StreamElements-style HTML/CSS/JS/fields) and share
it. Export with **Export with custom widget code (I own the rights to share it)** and put `"originalCode": true` in
`item.json`. Code that loads scripts from other sites may be asked to bundle them instead (see
[[Reviewing submissions]]).

Code you bought, or imported from StreamElements or Streamlabs without having written it, cannot be shared; see
[[Licenses and rights]].

## Exporting

**Share → Export package…** on the overlay (overlay item) or on one widget's row (widget item). Then import the
file once yourself (**Import package…**, or **Add widget…** for a widget item) to make sure the copy works.
