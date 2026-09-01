# Overview & Terraforming

The landing page for a loaded save: who is in it, how they are doing, and the terraforming state of
every planet.

## Players

One row per player in the save, showing:

| Field | From the save |
|---|---|
| Name, and whether they are the **host** | `name`, `host` |
| **Location** — planet and position | `planetId`, `playerPosition` |
| **Progress** — objects crafted and terra tokens earned | `totalCraftedObjects`, `totalTerraTokenEarned` |
| **Gauges** — oxygen, thirst, health, toxicity | `playerGauge*` |

The gauges are colour-coded by the same thresholds everywhere in the app (healthy / warning /
critical), so a player in trouble is obvious at a glance.

The game version the save was written by is shown at the top of the page. This block is read-only —
edit a player's position on the [Teleport](Teleport) page and their tokens on
[Terra Tokens](Terra-Tokens).

## Terraforming

Below the players, one collapsible card per planet in the save (the first is expanded on load). Each
card holds the planet's terraforming units:

| Value | Notes |
|---|---|
| Oxygen | |
| Heat | |
| Pressure | |
| Plants | |
| Insects | |
| Animals | |
| Purification | Only on planets that have it — see below |

Type a new value and press **Apply** for that planet. The change goes into memory; press **Save**
(or `Ctrl+S`) in the header to write the file.

Values are the raw *unit* totals the game stores, not the "Ti" figures shown in-game — the game
derives its display from these, so raising a value moves the terraforming stage with it.

### Purification

Planets where purification does not apply store `-1`. PCEdit recognises that, hides the row on those
planets, and writes the `-1` back untouched when you apply the other values. Do not try to
"initialise" it to `0` — that would make the game treat the planet as having a purification stage it
does not have.

### What a big jump does

The game recalculates stages from these totals on load, which means a large edit can unlock a run of
progression at once (biomass stages, terraforming milestones, unlocked blueprints). That is usually
the point — but it is also irreversible in the sense that the story flags will have fired. Move in
smaller steps if you want to keep the progression readable, and keep your backup.

## Related

- [Worlds & Planets](Worlds-and-Planets) — why a save has several terraforming cards
- [Terra Tokens](Terra-Tokens) · [Teleport](Teleport)
