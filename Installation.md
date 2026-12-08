# Installation

Every download is a **native build** (Native AOT, since v1.9.0) — nothing needs installing
first. Grab the file for your platform from the
[latest release](https://github.com/Valkerran/PCEdit/releases/latest).

| Platform | File | Notes |
|---|---|---|
| Linux x86_64 | `PCEdit-<version>-<build>.x86_64.AppImage` | Carries its own ICU. Needs **glibc 2.34+** (Ubuntu 22.04, Debian 12, Fedora 35, RHEL 9 or newer) |
| Windows x64 | `PCEdit-<version>-win-x64.zip` | Unzip, run `PCEdit.exe`. Unsigned → SmartScreen prompt |
| macOS (Apple Silicon) | `PCEdit-<version>-macos-arm64.zip` | Unsigned `.app` → right-click **Open** on first launch |
| macOS (Intel) | `PCEdit-<version>-macos-x64.zip` | Same; also runs on Apple Silicon under Rosetta |

`SHA256SUMS.txt` is attached to every release if you want to verify the download.

> [!NOTE]
> The macOS builds are **untested** — the maintainer has no Mac. They build and are published, but
> nobody has confirmed them in anger. Reports welcome.

## Linux

The file name carries the release version and a build number — e.g. `PCEdit-1.5.0-16.x86_64.AppImage`.

```bash
chmod +x PCEdit-*.AppImage
./PCEdit-*.AppImage
```

- **No FUSE on your distro?** Either install it (`libfuse2` on Debian/Ubuntu, `fuse` elsewhere) or
  run without it:

  ```bash
  ./PCEdit-*.AppImage --appimage-extract-and-run
  ```

- **Runtime libraries.** A desktop install already has what the app needs: `libX11`, `libICE`,
  `libSM`, `fontconfig`, `libGL`. Bare container/WSL rootfs images often lack `libICE`/`libSM`, and
  Avalonia loads those at runtime — install them if the app exits with a `DllNotFoundException`.
- **glibc 2.34 or newer** since v1.9.0 (Ubuntu 22.04, Debian 12, Fedora 35, RHEL / Rocky 9,
  openSUSE Leap 16, any current rolling distro). On Ubuntu 20.04, Debian 11, RHEL / Rocky 8 or
  openSUSE Leap 15, use [v1.8.10](https://github.com/Valkerran/PCEdit/releases/tag/v1.8.10): the
  native build is linked against the glibc of the Ubuntu 22.04 machine that builds it.
- **ICU is bundled** since v1.2.1, so PCEdit starts even on distros with no system `libicu`
  (openSUSE Tumbleweed, minimal images).
- **CJK menus** (Chinese / Japanese / Korean) rely on the system font fallback — install your
  distro's Noto CJK package (`fonts-noto-cjk`, `google-noto-sans-cjk-fonts`,
  `noto-sans-cjk-fonts`) if text shows as empty boxes.

## Windows

Unzip anywhere and run `PCEdit.exe`. There is no installer.

The build is **not code-signed**, so Windows shows *"Windows protected your PC"* on first run —
choose **More info → Run anyway**.

## macOS

Unzip and move `PCEdit.app` to `/Applications` (or anywhere). The bundle is **not signed or
notarised**, so Gatekeeper quarantines it. On first launch, right-click the app and choose
**Open**, or clear the quarantine flag:

```bash
xattr -dr com.apple.quarantine /Applications/PCEdit.app
```

Minimum macOS version is 12.0 (Monterey), since **v1.8.6** — Avalonia's own native minimum.

## Run from source

Requires the [.NET 10 SDK](https://dotnet.microsoft.com/download) (the repo pins SDK `10.0.404`
exactly in `global.json`).

```bash
git clone https://github.com/Valkerran/PCEdit.git
cd PCEdit
dotnet run --project PCEdit.Desktop/PCEdit.Desktop.csproj
```

See [Building & Packaging](Building-and-Packaging) to produce the distributable artifacts yourself.

## Next steps

- [Save File Locations](Save-File-Locations) — find the file to open (and back it up first)
- [Quick Start](Quick-Start) — the first edit, end to end
