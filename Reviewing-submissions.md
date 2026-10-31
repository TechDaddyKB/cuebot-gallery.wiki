# Reviewing submissions (maintainers)

Every item is reviewed before it is merged. **Check items** catches format problems; people catch the rest.

## Review checklist

1. **Check passes.** If `index.json` is the only failure and the author could not run Python, run
   `python tools/gallery.py index` on their branch (or after merging) and commit it.
2. **Import it.** Download the package from the pull request (**Files changed → View file → Download**) and open it
   in Cuebot with **Import package…** (or **Add widget…** for a widget item). It should import with nothing left out.
3. **Watch it work.** Open the copy's link in a browser, fire sample events (**Emulate**), check every alert type
   it claims to cover.
4. **Preview is honest.** It matches what you just saw.
5. **Rights.** Every template box ticked. Look for signs of bought or copied work: creator names or shop links in
   the code or CSS comments, licence headers, assets you recognise. If `originalCode` is true, read the code.
6. **Code review** (when `originalCode` is true): no obfuscated code; no loading scripts from other sites (ask the
   author to bundle them); no requests beyond what the widget needs; nothing that collects viewer data. Widget
   frames are sandboxed and cannot reach Cuebot's control API, but they can reach the internet.
7. **Content.** Nothing hateful, sexual or misleading; no real people's data.
8. **Updates** come from the item's author (or a maintainer).

Then merge with **Squash and merge**, titled `Add <name>` / `Update <name>`.

## Takedowns

- Copyright or harmful report: remove the item's entry immediately by deleting its folder (or moving it out of
  `items/`) and running `python tools/gallery.py index`; commit straight to `main` with the issue number.
- Label the issue, mention the author, and close it once settled.

## Repository settings (for owners)

- `main` is protected (since 2026-10-30): changes need a pull request, the **Check items** status (`check`) must pass
  on a branch that is up to date with `main`, and force pushes and deleting `main` are blocked. No approving review is
  required, so a lone maintainer can merge their own pull requests.
- Admins are not held to these rules, so a maintainer can commit a takedown straight to `main`. Use that only for
  takedowns; everything else goes through a pull request.
- Keep the Actions workflow permissions read-only (it only checks; it never commits).
