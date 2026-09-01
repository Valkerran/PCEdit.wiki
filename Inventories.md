# Inventories

Every inventory in the save on one page: player backpacks, equipment slots, containers, and the
odds and ends that belong to nothing in particular. A real save has hundreds of them, so the page is
built around finding the one you want.

## Reading a card

Each inventory is one card:

- **Label** — the player, the equipment slot, or the container's own name if it has been labelled
  in-game.
- **Capacity** — `used/size`. The size is the game's slot count for that container.
- **World** — which planet it is on, when PCEdit can tell. See
  [Worlds & Planets](Worlds-and-Planets).
- **Items** — icon plus name for each item inside.
- **Logistics summary** — demand / supply / priority, on logistics containers only. See
  [Logistics Editor](Logistics-Editor).

Items whose id PCEdit has no friendly name for show the **raw in-game id** and a generic icon. They
are perfectly editable — the name is cosmetic, from a bundled catalog of 466 items. See
[Item Catalog](Item-Catalog).

## Finding an inventory

Three filters, combined:

| Control | What it does |
|---|---|
| **Search** | Matches the inventory label, its world, and the names of the items inside it |
| **Type** | All · Players · Equipment · Containers |
| **World** | One planet, or all — shown only on a save that spans more than one world |

The list is virtualised, so filtering hundreds of inventories stays quick.

## Moving an item

**Move** on an item opens a picker listing every other inventory in the save with its current
`used/size`. Choose one and the item moves.

What PCEdit enforces:

- The item leaves the source inventory before it is added to the destination — it is never in two
  places, and never duplicated.
- A move into an inventory that is **already full** is refused, with the counts in the message.
- The source inventory itself is not offered as a destination.

What PCEdit does *not* do: it does not create items, delete items, or change stack sizes. It moves
existing objects between inventories. To get an item you do not have, move it from somewhere in the
world that does have it.

> [!NOTE]
> Moving something into a container the player cannot physically reach is legal in the file and the
> game will honour it. Moving an item into a *machine's* inventory (a crafting or processing
> station) is legal too, but the machine may not do anything sensible with an item it never expects.

The change is in memory until you press **Save** (`Ctrl+S`).

## Related

- [Logistics Editor](Logistics-Editor) — demand/supply groups on logistics containers
- [Item Catalog](Item-Catalog) — where the names and icons come from, and how to add missing ones
