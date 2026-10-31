# Reporting and takedowns

## Reporting an item

Open [Report an item](https://github.com/TechDaddyKB/cuebot-gallery/issues/new?template=report.yml) (Cuebot's
gallery list has a **Report** button that opens it). Pick a reason:

- **It contains my work (copyright).** Say what is yours and where you published it first.
- **It does not work.** Say what you tried and what happened (Cuebot version, the overlay's behaviour).
- **It is harmful or abusive.** Hateful content, code that misbehaves (tries to reach other computers, mines,
  tracks viewers), misleading previews.
- **Something else.**

## What happens

| Report | What maintainers do |
| --- | --- |
| Copyright | The item is removed from `index.json` straight away while the claim is looked at, so Cuebot stops listing it. The author is mentioned on the issue and can respond. If the claim holds, the item is deleted; if not, it is restored. |
| Harmful | Removed straight away; the author's other items may be reviewed again. |
| Does not work | The author is asked to fix it; after two weeks without a fix it is removed. |

Removing an item from the gallery does not reach into anyone's Cuebot: people who already imported it keep their
copy. Git history keeps old versions; for a copyright claim a maintainer can ask GitHub to purge it.

## For authors

You are mentioned on any report about your item. Reply on the issue; you can also fix or remove the item yourself
([[Updating or removing an item]]).
