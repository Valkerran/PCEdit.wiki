# FAQ & Troubleshooting

## Frequently asked

**Is it safe?**
It is careful, but it is a save editor. PCEdit reproduces the game's file framing byte for byte —
an unedited load-and-save is asserted identical to the original in the test suite, so a diff after
an edit shows only your edit. That said, a *legal* file can still hold a nonsensical value.
Back up your save.

**Does it work with my game version?**
PCEdit is tested against **2.008** and **2.102** (*Skeo*), on Steam and Xbox / PC Game Pass. The
format did not change between them beyond one new key. Newer builds will very likely open too; the
parser preserves keys it does not recognise, so it does not lose data it has never seen.

**Does it work with Game Pass / Xbox saves?**
Yes. Those saves are GUID-named blobs with no extension and no byte-order mark; PCEdit finds and
preserves that framing. See [Save File Locations](Save-File-Locations).

**Can I add an item that isn't in my save?**
No. PCEdit **moves** existing items between inventories; it does not create or delete them. Terra
tokens and terraforming values are the two things it grants outright.

**Can I edit multiplayer saves?**
Yes, with one caveat: only the **host** player's position and planet apply reliably on load. See
[Teleport](Teleport).

**Why is an item showing a raw id like `Uranium1`?**
Because the bundled name catalog has no friendly name for it yet. It is fully editable regardless.
See [Item Catalog](Item-Catalog) — adding a name is a small pull request.

**Where is "Save As"?**
There isn't one. PCEdit writes back over the file you opened. Copy the file first.

**Does it send anything anywhere?**
No. No network calls, no telemetry, no update check.

## Opening a save

**"Could not open the file" / it is rejected**
The file must be a Planet Crafter save. On Game Pass, `container.NNN` is the WGS index, not a save —
try the largest GUID-named blob instead.

**I opened it, but the game does not show my changes**
Two usual causes: the game was running while you saved (it wrote its own copy back over yours), or
you edited a different file from the one the game loads. Close the game before editing, and check
the path in PCEdit's footer against [Save File Locations](Save-File-Locations).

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
./PCEdit-*-x86_64.AppImage --appimage-extract-and-run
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
- what you did, what happened, and what you expected.

Please do **not** attach a save file unless asked — they are large and can contain your player name.
