# PCEdit

A save-file editor for the game *[The Planet Crafter](https://store.steampowered.com/app/1284190/)* — view and
edit players, world terraforming, inventories, logistics containers and terra tokens, and teleport
a player between locations.

PCEdit is an unofficial fan tool. It is **not** affiliated with, endorsed by, or supported by the
developers of The Planet Crafter.

> [!WARNING]
> PCEdit writes over the save file you opened — there is no "Save As" (the one exception is
> **Repair**, which always writes a new file). Since **v1.3.0** it copies the original aside before
> it first writes to a file, but that is a safety net rather than a substitute: **keep your own
> backup as well.** A bad edit can corrupt a save and lose progress.
> See the [Disclaimer](https://github.com/Valkerran/PCEdit/blob/main/DISCLAIMER.md).

## Start here

| I want to… | Go to |
|---|---|
| Install and run PCEdit | [Installation](Installation) |
| Find my save file | [Save File Locations](Save-File-Locations) |
| Make my first edit | [Quick Start](Quick-Start) |
| Fix a problem | [FAQ & Troubleshooting](FAQ-and-Troubleshooting) |
| Understand the code | [Architecture](Architecture) |
| Contribute a change | [Contributing](Contributing) |

## At a glance

| | |
|---|---|
| **Platforms** | Linux (AppImage), Windows (zip), macOS (unsigned `.app`) |
| **Game versions tested** | The Planet Crafter **2.008** and **2.102** (*Skeo*) on Steam and Xbox / PC Game Pass; **2.103** on Steam (since v1.6.0); **2.104** on Steam (since v1.8.10); **2.206** (*Magnetaris*) on Steam (since v1.10.0) |
| **Languages** | 15 — English (US/UK), French, German, Spanish, Italian, Polish, Portuguese (PT/BR), Russian, Turkish, Japanese, Korean, Chinese (Simplified/Traditional) |
| **License** | [GNU GPL v3-or-later](https://github.com/Valkerran/PCEdit/blob/main/LICENSE) |
| **Downloads** | [Latest release](https://github.com/Valkerran/PCEdit/releases/latest) · [all releases](https://github.com/Valkerran/PCEdit/releases) |
| **What changed** | [CHANGELOG.md](https://github.com/Valkerran/PCEdit/blob/main/CHANGELOG.md) |

## What PCEdit can edit

| Page | What it does | Details |
|---|---|---|
| **Overview** | Player summary, per-planet terraforming levels (oxygen, heat, pressure, plants, insects, animals, purification, magnetic stabilization), and a warning with **Repair** for a save left with over-full containers | [Overview & Terraforming](Overview-and-Terraforming) |
| **Inventories** | Browse every inventory in the save, find inventories and items by name or id, see which containers you built, move items (or part of a stack) from one inventory to another | [Inventories](Inventories) |
| **Logistics** | Edit a logistics container's demand groups, supply groups and priority | [Logistics Editor](Logistics-Editor) |
| **Terra Tokens** | Grant terra tokens to a player | [Terra Tokens](Terra-Tokens) |
| **Teleport** | Move one player to a landmark, a world's arrival point, or raw X/Y/Z coordinates | [Teleport](Teleport) |

Saves from the interplanetary update span several planets; where PCEdit can work out which world
something belongs to, it says so — see [Worlds & Planets](Worlds-and-Planets).

## For developers

PCEdit is a .NET 10 solution: a dependency-free save-file library, a UI-framework-agnostic app
layer, and an Avalonia desktop head.

| Topic | Page |
|---|---|
| Projects, layering, dependency injection | [Architecture](Architecture) |
| The save-file format itself, byte for byte | [Save File Format](Save-File-Format) |
| Using / extending `PCEdit.SaveFileHandler` | [Save File Library](Save-File-Library) |
| ViewModels, services, the workspace | [App Core](App-Core) |
| Avalonia views, theming, XAML rules | [Desktop UI](Desktop-UI) |
| Strings, the 14 generated satellites | [Localization](Localization) |
| Item names, icons, logistics groups | [Item Catalog](Item-Catalog) |
| Test projects and fixtures | [Testing](Testing) |
| Build scripts, AppImage, ICU, signing | [Building & Packaging](Building-and-Packaging) |
| Version bumps, tags, the Release workflow | [Releasing](Releasing) |
| Supporting a new game build | [New Game Version](New-Game-Version) |

## Getting help

- **Bugs and feature requests:** [open an issue](https://github.com/Valkerran/PCEdit/issues) —
  include your platform, the PCEdit version (About page), and the game version.
- **Translation problems:** all non-English text is AI-translated. Corrections are welcome as an
  issue or a PR; see [Localization](Localization).
