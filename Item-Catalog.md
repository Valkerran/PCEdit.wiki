# Item Catalog

Two bundled data files give the UI friendly names and icons for the game's raw ids. Both are
**app-only** — they are never read from or written to a save file, and an id PCEdit does not know
still loads, still edits, and still moves between inventories.

| File | Contents | Used by |
|---|---|---|
| `PCEdit.App.Core/Data/ItemCatalog.json` | 466 items in 17 categories | [Inventories](Inventories) — item name + category icon |
| `PCEdit.App.Core/Data/LogisticsGroups.json` | 206 logistics group ids | [Logistics Editor](Logistics-Editor) — the demand / supply pick-list |

Both are embedded resources read through `IItemCatalog` / `ILogisticsGroupCatalog`.

## ItemCatalog.json

```jsonc
{
  "fallbackCategory": "misc",
  "categories": {
    "ore": { "displayName": "Ore & Minerals", "icon": "cat_ore.png" }
  },
  "items": {
    "Iron": { "displayName": "Iron", "category": "ore" }
  }
}
```

- Keyed by `WorldObject.gId`.
- An unknown id renders as the **raw id** with the `fallbackCategory` icon. Nothing breaks.
- An item may carry its own `"icon"`, which overrides the category icon — drop
  `item_<name>.png` into `PCEdit.Desktop/Assets/Icons/` and add the field. No code change.

## Regenerating

The JSON is generated. Edit the tables at the top of the scripts, then re-run them **from the repo
root**:

```bash
python tools/item-catalog/gen_catalog.py           # -> PCEdit.App.Core/Data/ItemCatalog.json
python tools/item-catalog/gen_logistics_groups.py  # -> PCEdit.App.Core/Data/LogisticsGroups.json
python tools/item-catalog/gen_icons.py             # -> PCEdit.Desktop/Assets/Icons/cat_*.svg
```

> [!WARNING]
> There is **no CI guard** on these files — unlike the localization satellites, nothing fails if the
> JSON and the generator drift apart. Only editing `gen_*.py` and re-running it keeps the JSON
> honest. Never hand-edit the JSON.

Every item's category must exist in the script's `CATEGORIES` table; the generator asserts it, and
`ItemCatalogTests` re-checks it at build time.

## Finding what is missing

After a new game version, or a save from a planet the seed saves never visited:

```bash
python tools/item-catalog/report_missing.py <save> [<save> ...]
```

It lists every `WorldObject.gId` and `unlockedGroups` entry absent from `ItemCatalog.json`, and every
`demandGrps` / `supplyGrps` id absent from `LogisticsGroups.json`, **with occurrence counts** — so
the ids worth naming first come out on top. Curate the output into the generator tables and re-run.

This is how the catalog went from 278 to 466 items for the 2.102 release: it had been seeded from a
single *Prime* save, which left most Humble / Toxicity / Aqualis / Selenea content unnamed. See
[New Game Version](New-Game-Version).

## Icons

`gen_icons.py` emits one 64×64 rounded-tile SVG per category — coloured background, white pictogram
— so the icons read on both light and dark inventory cards. The SVGs are the source; the `.png`
shipped beside each one is rasterised out of band.

## Contributing a name

A missing item name is one of the easiest useful contributions:

1. Run `report_missing.py` against your save, or note the raw id from the Inventories page.
2. Add an entry to the `ITEMS` table in `gen_catalog.py`:

   ```python
   ("Uranium1", ("Uranium", "ore")),
   ```
3. Re-run the generator, run `dotnet test PCEdit.App.Core.Tests`, commit **both** the script and the
   regenerated JSON.

Match the game's own wording for the display name where you can. See [Contributing](Contributing).
