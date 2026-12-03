# Better Slavic

Europa Universalis IV mod that reworks a few Slavic cultures and the countries around them. It is the base of the Better Slavic set; the two addons need it.

Built for EU4 1.37.5 (works on any 1.37.x).

## What it changes

- **Kashubian culture.** New `kashubian` culture in the West Slavic group (and `kashubian_new` in the updated Slavic group). Danzig and its province start as Kashubian.
- **Hungarians** move from the Carpathian group to the Finno-Ugric group.
- **Belarus (BLR)** is a proper country: the primary nation of the Byelorussian culture (renamed Belarusian), with its own flag and national ideas. Forming it by decision comes with the Slavic Empire addon.
- **Slovakia.** The vanilla SLO tag (Nitra) is renamed Slovakia and is a historical friend of Bohemia.
- **Silesia** gets cores on Ratibor, Breslau, Glogau, Leignitz and Opole.
- **Polish Pomerania.** Marienburg and Pomorskie start Polish instead of Prussian; the Teutonic Order accepts Polish and Kashubian.
- Bulgaria and Transylvania are historical friends.

## Install

The mod is not on the Steam Workshop. Copy this folder into

```
~/.local/share/Paradox Interactive/Europa Universalis IV/mod/bscore
```

(`Documents/Paradox Interactive/Europa Universalis IV/mod/` on Windows) and put a `bscore.mod` next to it: the contents of `descriptor.mod` plus a `path="..."` line pointing at the folder. Then enable "Better Slavic" in the launcher.

## Compatibility

The mod replaces these vanilla files completely, so any other mod that edits them will conflict:

- `common/cultures/00_cultures.txt` (any culture mod, e.g. Cultural Delight or Culture Tweaks)
- `history/countries/`: Bohemia, Bulgaria, Danzig, Slovakia (Nyitra), Teutonic Order, Transylvania
- `history/provinces/`: Danzig, Marienburg, Pomorskie, Ratibor, Breslau, Glogau, Leignitz, Opole

Localisation only overrides keys through `localisation/replace/`, so it does not clash with other mods' text.

## Updating to a new EU4 patch

The replaced files above are vanilla files with a handful of edits. After a patch, copy the new vanilla version of each and reapply only those edits (`git log -p` shows them). Keep the game's encoding: these `.txt` files are Windows-1252, localisation is UTF-8 with BOM. Saving a `.txt` file as UTF-8 garbles every accented name in the game.
