# New Game Version

What to do when The Planet Crafter ships a new build. This is the procedure that produced 2.102
(*Skeo*) support, where the answer turned out to be **one new key**.

## 0. Capture "before" saves — this is the step you cannot redo

**Before updating the game**, copy the whole save folder for each platform:

```
<compare-root>/
  2.102/
    steam/                      Backup.json, Chill-1.json, Standard-2.json, ...
    xbox gamepass windows/      GUID-named blobs + container.NNN
```

Then update the game, **load each save once and save in-game** so the new build rewrites the file,
and copy the folders again into `<compare-root>/<new-version>/`.

If you skip this, you cannot tell a format change from a content change, and the whole investigation
gets much harder.

## 1. Diff the format

```bash
python tools/save-diff/diff_saves.py OLD_SAVE NEW_SAVE
```

It reports the BOM, the section count, per-section record counts, JSON keys added or removed per
section, and a full value diff of the three single-object sections (0 unlocks, 5 statistics,
8 metadata). It reads a Steam save and a raw WGS blob equally — the framing is identical, only the
BOM differs.

Run it for **each matching pair, on both platforms**. A schema change that appears on one platform
and not the other would be a packaging difference worth knowing about. Full notes:
[`tools/save-diff/README.md`](https://github.com/Valkerran/PCEdit/blob/main/tools/save-diff/README.md).

## 2. Model any new keys

For each added key, add a property to the right model in `PCEdit.SaveFileHandler/Models/`:

- **Make it nullable.** `bool?`, not `bool`. The serializer ignores nulls when writing, so a save
  written before the key existed does not gain it and keeps round-tripping byte for byte. This is
  not a style preference — it is the difference between a clean diff and a rewritten file.
- Use `[JsonPropertyName]` only if the key is abbreviated or irregular.
- On `WorldObject`, remember the converter: a named key needs a `case` in `Read` **and** `WriteKey`,
  plus entries in `HasValue` and `DefaultOrder` — or leave it to `ExtensionData`, which the converter
  still positions correctly.

`SaveFileUnlocks.LogisticsPaused` is the worked example. Removed keys need nothing: the model already
tolerates their absence if the property is nullable.

Even with no code change at all, a save from a new build usually opens: unknown keys are preserved
through `[JsonExtensionData]`. See [Save File Library](Save-File-Library).

## 3. Refresh the catalogs

New content means new ids the UI cannot name:

```bash
python tools/item-catalog/report_missing.py <new saves...>
```

It lists unnamed `gId` and `unlockedGroups` values and logistics group ids missing their capability
flag, with occurrence counts so the ids worth naming first come out on top. Curate the results into
the generator tables and re-run `gen_catalog.py`. See [Item Catalog](Item-Catalog).

Also add a block for the new release to `VERSION_INFO` in `gen_catalog.py` — `added("<version>", …)`
for new items and `deprecated("<version>", …)` for retired ones — from the developer's version
history. A deprecated item keeps its name for old saves but leaves the logistics pick-lists.

This is worth doing thoroughly — the 2.102 pass took the catalog from 278 to 466 items, most of the
gap being content the original single-planet seed save had simply never seen; v1.4.0 then took it to
628 with real in-game names and version metadata.

## 4. Add a fixture

If the new build's save shape is materially different — a new platform, a new planet layout, a new
key — add a **byte-exact** fixture:

- Copy the raw file in, unmodified.
- Mark it `-text` in `.gitattributes`.
- Link it into the test project's `TestData/`.
- Add it to the round-trip theories, and check the BOM expectations: a BOM-less Game Pass fixture
  cannot join the "save then load is byte-identical" theory, because that theory writes to a path
  that does not exist yet, which is "Save As" and correctly emits a BOM.

See [Testing](Testing) for the fixture rules.

## 5. Verify

```bash
dotnet test PCEdit.SaveFileHandler.Tests/PCEdit.SaveFileHandler.Tests.csproj
dotnet test PCEdit.App.Core.Tests/PCEdit.App.Core.Tests.csproj
```

Then, by hand: open a new-version save in the app, check the Overview, Inventories and Teleport pages
look sane, save it, and **load it in the game**. Also open an *old*-version save and save it back —
backward compatibility is the thing most easily broken by a new-version change.

## 6. Ship it

New game-version support is a **minor** version bump, with a `CHANGELOG.md` entry saying plainly what
now works — and, if the catalog moved, by how much. Follow [Contributing](Contributing) and
[Releasing](Releasing).

## Result for 2.008 → 2.102

Framing, section count and order, BOM behaviour, and every key in sections 1–9 were unchanged on both
Steam and Game Pass. The only schema change was **`logisticsPaused` added to section 0**.

## Result for 2.102 → 2.103

Nothing changed (v1.6.0). The same Humble world saved by 2.102 and by 2.103 has identical keys in
every section, and every item in the 2.103 saves checked (Prime and Humble) already had its name in
the catalog. Checked on Steam only; `Humble-2.103.json` is the fixture. The game's changelog listed no
new items — wheat and cocoa seeds became usable in logistics, which the catalog already allowed.

## Result for 2.103 → 2.104

Nothing changed in the format (v1.8.10). A Steam 2.104 Prime save has the same keys as the 2.103
`Standard-2.json` in every section and round-trips byte-identical. It held one id the catalog lacked,
`SpaceMultiplierPurification` (a launched purification booster rocket); the game ships no English
name for it, so it is "Space Purification Multiplier" after its siblings. The same pass compared
the catalog with the game's own name table and added the seven ids it names that the catalog did
not. Checked on Steam only; no 2.104 save has been added as a fixture.

## Result for 2.104 → 2.206 (Magnetaris DLC)

The first format change since 2.102 (v1.10.0; full audit in [#202](https://github.com/Valkerran/PCEdit/issues/202)). Checked on six Steam saves, one per
start world, against the same worlds saved by 2.102 / 2.103:

- **`playerGaugeToxic` was renamed `playerGaugeDamages`** in every save, on every planet. The old key
  was required, so v1.9.0 refused every 2.206 save ([#197](https://github.com/Valkerran/PCEdit/issues/197)). Both spellings are now optional.
- **The no-purification sentinel became float.MinValue** (`-3.4028234663852887e38`, was `-1.0`),
  which showed a bogus Purification row until any negative value was treated as "none" ([#198](https://github.com/Valkerran/PCEdit/issues/198)).
- **`unitMagneticStabilizationLevel`** (Magnetaris's level) and **`specificUnlocks`** were added to
  every terraformation record; the level is now editable on the Overview ([#199](https://github.com/Valkerran/PCEdit/issues/199)).
- `hunger` and `liPlanet` appeared on world objects; preserved in place.
- **58 new content ids** plus 17 unnamed variants were catalogued from the game's name table ([#200](https://github.com/Valkerran/PCEdit/issues/200)).

The renamed key is the lesson: a required key that a build renames stops the load outright, so diff
a new build's saves before releasing against it. Open questions — what the damage gauge measures on
Magnetaris, a Game Pass 2.206 save, logistics use of the new items — are in [#201](https://github.com/Valkerran/PCEdit/issues/201).
`Magnetaris-2.206.json` is the fixture.
