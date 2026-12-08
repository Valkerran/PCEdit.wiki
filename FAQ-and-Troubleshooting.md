# FAQ & Troubleshooting

## Frequently asked

**Is it safe?**
It is careful, but it is a save editor. PCEdit reproduces the game's file framing byte for byte —
an unedited load-and-save is asserted identical to the original in the test suite, so a diff after
an edit shows only your edit. Saves are written atomically, so an interrupted write cannot leave a
truncated file, and since **v1.3.0** PCEdit copies your save aside before it first writes to one.
That said, a *legal* file can still hold a nonsensical value, and none of that protects you from an
edit you meant to make and later regret. Keep your own backup too.

**Where does PCEdit keep its copies of my saves?**
From **v1.3.0**, the first time PCEdit saves a file after you open it, the original is copied here:

| Platform | Folder |
|---|---|
| Windows | `%LocalAppData%\PCEdit\backups` |
| Linux | `~/.local/share/PCEdit/backups` |
| macOS | `~/Library/Application Support/PCEdit/backups` — hidden in Finder, so use **Go → Go to Folder** |

The five most recent copies of each save file are kept, and the folder is shown on PCEdit's About
page. Since **v1.8.0** "each save file" means each file in its own folder: a Steam and a Game Pass
`Survival-1.json` no longer share one limit of five. Copies are named
`<save name>.<8 characters>.<date-time>.bak`. Copies made by earlier versions have no 8-character
part; PCEdit leaves those alone and no longer cleans them up, so delete them yourself when you no
longer want them. The copy is taken once per file you open rather than once per save, so it is the file as it
was before PCEdit touched it. If it cannot be written the save still goes ahead, so treat it as a
safety net rather than a guarantee. Since **v1.8.1** PCEdit tells you when that happens: the
message beside the Save button reads "Saved, but PCEdit could not make its backup copy first."
instead of "Saved."

**Does it work with my game version?**
PCEdit is tested against **2.008** and **2.102** (*Skeo*), on Steam and Xbox / PC Game Pass, and
since **v1.6.0** against **2.103** (September 2026) and since **v1.8.10** against **2.104** on Steam.
The format did not change across them beyond one new key in 2.102; 2.103 and 2.104 changed nothing at
all. The Game Pass versions of 2.103 and 2.104 have not been checked, but Game Pass has matched Steam
in every earlier version. Newer builds
will very likely open too; the
parser preserves keys it does not recognise, so it does not lose data it has never seen.

**Does it work with Game Pass / Xbox saves?**
Yes. Those saves are GUID-named blobs with no extension and no byte-order mark; PCEdit finds and
preserves that framing. See [Save File Locations](Save-File-Locations).

**Can I add an item that isn't in my save?**
No. PCEdit **moves** existing items between inventories; it does not create them. Terra tokens
and terraforming values are the two things it grants outright. The only thing that removes items is
**Repair**, for containers a mod has filled past their size — see below.

**Can I edit multiplayer saves?**
Yes, with one caveat: only the **host** player's position and planet apply reliably on load. See
[Teleport](Teleport).

**Why is an item showing a raw id instead of a name?**
That is the item's internal *type id* (the game's own names are often odd — uranium is `Uranim`),
shown because the bundled catalog has no friendly name for it. The catalog names 636 items
(since **v1.8.10**), including every item in the sample saves, so this is uncommon; it can still happen with
content from a newer game build. It is fully editable regardless. See [Item Catalog](Item-Catalog) —
adding a name is a small pull request.

**How do I find a particular container or item?**
Search on the [Inventories](Inventories) page. Text finds names and internal type ids (`iron`,
`Tree12Seed`); digits — with or without a `#` — find inventory, container and item ids by prefix
(since **v1.5.0**). A search that matches only some of a container's items shows just those items.

**What is the difference between the ids I see?**
Each card shows its **inventory id**; a container's label shows its **object number**, which is
usually a different number; each item shows its own **item id**. The internal **type id** (what the
item *is*, e.g. `Iron`) appears when you hover an item.

**Where is "Save As"?**
There isn't one. PCEdit writes back over the file you opened. Copy the file first. The exception is
**Repair** (since **v1.7.0**), which always writes its result to a new file.

**The game stutters or freezes after I used an inventory-stacking mod**
A stacking mod keeps each container's size but stores every stacked item, so a container can end up
holding thousands of items — and the game loads at most 8,000 into one inventory, dropping the rest.
Since **v1.7.0** PCEdit warns about this on the Overview page and marks those containers on the
[Inventories](Inventories) page. **Repair…** trims them back to their size, optionally moving the
item types you choose into free space in your own storage first, and writes the result to **a new
save file** in the next free save slot. The save you opened is never changed. See
[Overview & Terraforming](Overview-and-Terraforming#containers-that-need-attention).

**Does it send anything anywhere?**
No. No network calls, no telemetry, no update check. Since **v1.4.3** building PCEdit from source
does not phone home either — the Avalonia UI framework's build-time usage reporting is excluded. See
the [Privacy](https://github.com/Valkerran/PCEdit#privacy) section of the README.

## Opening a save

**"Could not open the file" / it is rejected**
The file must be a Planet Crafter save. On Game Pass, `container.NNN` is the WGS index, not a save —
try the largest GUID-named blob instead.

**"PCEdit can only use files on this computer"**
The file you picked, or the folder you chose for a repaired copy, has no path on this computer — a
network or cloud location reached through the file picker, for example. PCEdit reads and writes
saves by path, so copy the save to a local folder first. Before **v1.8.9** such a pick simply did
nothing, as if you had cancelled.

**I opened it, but the game does not show my changes**
Two usual causes: the game was running while you saved (it wrote its own copy back over yours), or
you edited a different file from the one the game loads. Close the game before editing, and check
the path in PCEdit's footer against [Save File Locations](Save-File-Locations).

**PCEdit refuses a number I typed, such as `12,5`**
Type decimals with a dot: `12.5`. PCEdit shows and reads numbers in the save's own format in every
language. Before **v1.7.4** a comma was not refused but silently dropped, so `12,5` became `125`. If
you teleported a player or set a terraform level using a comma in an earlier version, check the
value: it may be ten or more times what you meant.

**My save will not open in PCEdit**
On versions before **v1.3.0**, an `@` anywhere in a container label, a sign, or a player name was
enough: that character separates the sections of a save file, and the editor could not tell one of
those from one you had typed. A `|` in the same places did the same until **v1.7.2**, as did a
terraform level past about 10²⁸. Update to a current version.

Since v1.7.2 PCEdit also refuses a save that is damaged, and says where: the error message on the
**Open File** page ends with a detail such as
`Save-file section 4 (inventories), record 2 is not valid: … Path: $.id.` That covers text that is
not valid UTF-8, an empty value where the game always writes one, and a record with no id. Since
**v1.7.3** it also covers a record that names the same key twice, an empty (`null`) value in any key
PCEdit knows, and a record missing a value the game always writes. Earlier versions opened such a
file and made the damage permanent on the next save.

**A save last played in a game version older than 2.008** has not been checked against these rules
and may lack a value that later versions always write, in which case PCEdit declines it and names
the missing key. Load it in the current game and save it once, then open it in PCEdit. The detail is in English
in every language. If a current version refuses a save the game itself loads, please
[open an issue](https://github.com/Valkerran/PCEdit/issues) with that message, your platform and
game version.

**"The save file has changed" when I press Save**
Since **v1.8.0** PCEdit notices when the file was rewritten or removed after you opened it,
usually because the game saved while PCEdit had it open. **Cancel** leaves the file alone and keeps
your edits unsaved; reopen the file to pick up what the game wrote. **Overwrite** replaces what is
on disk with what PCEdit has open, after first backing up the file as it is now. On a network or
cloud-synced folder that re-stamps files you may see this more often than you should.

**"Save failed: the file is read-only..."**
Since **v1.8.0** PCEdit refuses to replace a save you have made read-only, on every platform, and
says so; before that, Linux and macOS replaced it anyway. Make the file writable and save again. The
same message appears if PCEdit is not allowed to write in that folder.

**"Unexpected error"**
Since **v1.8.0** an error PCEdit did not expect no longer closes it. Your save and unsaved edits are
still there; if anything looks wrong afterwards, restart PCEdit. The details are written to a log:

| Platform | File |
|---|---|
| Windows | `%LocalAppData%\PCEdit\pcedit.log` |
| Linux | `~/.local/share/PCEdit/pcedit.log` |
| macOS | `~/Library/Application Support/PCEdit/pcedit.log` |

The log stays on your computer and is kept to about a megabyte. It contains file paths, so look it
over before attaching it to a bug report.

**The game says "file error" after editing**
This was a real bug affecting Xbox / PC Game Pass saves before **v1.1.1** — the editor added a
byte-order mark that the Game Pass build does not write. Update to a current version and restore your
backup. If you see it on a current version, please
[open an issue](https://github.com/Valkerran/PCEdit/issues) with your platform and game version.

## Linux

**It will not start at all**
On distros with no system `libicu`, versions before **v1.2.1** aborted at startup. Current AppImages
carry their own ICU. Update.

**`... AppImage: cannot mount AppImage` / FUSE errors**
Run it without FUSE:

```bash
./PCEdit-*.AppImage --appimage-extract-and-run
```

**`DllNotFoundException` from an X11 constructor**
The image is missing `libICE` / `libSM` — common on bare container or WSL rootfs images, never on a
real desktop. Install `libice6` + `libsm6` (or `libICE` + `libSM`).

**Empty boxes instead of Chinese / Japanese / Korean text**
Install your distro's Noto CJK font package — see [Languages & Settings](Languages-and-Settings).

## Windows

**"Windows protected your PC"**
The build is not code-signed. **More info → Run anyway**.

## macOS

**"PCEdit.app is damaged" or Gatekeeper refuses to open it**
The bundle is unsigned and quarantined on download. Right-click → **Open**, or:

```bash
xattr -dr com.apple.quarantine /Applications/PCEdit.app
```

macOS is also the least-tested platform — the maintainer has no Mac. Reports welcome.

## Reporting a bug

[Open an issue](https://github.com/Valkerran/PCEdit/issues) with:

- your OS and how you installed PCEdit (AppImage / zip / from source);
- the **PCEdit version** from the About page;
- the **game version** and platform (Steam / Game Pass);
- what you did, what happened, and what you expected;
- since **v1.8.0**, the relevant lines of `pcedit.log` if PCEdit showed "Unexpected error" (see
  above for where it is; check it for paths you would rather not share).

Please do **not** attach a save file unless asked — they are large and can contain your player name.
