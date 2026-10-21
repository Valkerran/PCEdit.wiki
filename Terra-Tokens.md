# Terra Tokens

Grants terra tokens — the currency spent on unlocking blueprints at the trading platform.

## How to grant

1. Choose a **player** from the dropdown.
2. Enter an **amount** — a positive whole number, digits only (`1000`, not `1,000`).
3. Press **Grant**.

The page shows the save's current balance and the all-time earned total, both of which update as you
grant.

## What the grant writes

One grant touches three counters:

| Counter | Effect |
|---|---|
| The save's spendable token balance | `+ amount` |
| The save's all-time earned total | `+ amount` |
| The selected player's own "terra tokens earned" | `+ amount` |

Keeping all three in step is deliberate: the game and its statistics screens read them separately,
and a balance that exceeds the all-time total is an inconsistency the game never produces itself.

Each counter is a 32-bit integer in the save format, so each stops at 2,147,483,647. From **v1.3.0**
a grant that would go past that saturates there instead of wrapping round to a negative balance, and
the confirmation reports what was actually granted rather than what you asked for.

Tokens are a **shared, save-wide balance** — the player you pick decides who gets the credit in the
per-player statistics, not who can spend them.

## Notes

- The amount must be positive. There is no "take tokens away" — grant only.
- Grants stack: press **Grant** twice for twice the tokens.
- The change is in memory until you press **Save** (`Ctrl+S`; `Cmd+S` on macOS) in the header.

## Related

- [Overview & Terraforming](Overview-and-Terraforming) — the per-player earned total is shown there
