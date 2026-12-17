# What's Left

**What's Left** (in the sidebar) is a deliberately simple report: every number on it is a *remaining* total, never an "attuned" count or a percentage.

The whole report follows the **[Scope](Filters-and-Sorting#scope) chip**: *Character* shows what this character still needs, *Account* what nobody on the account has attuned yet. It also respects **Faction**, **Bind**, **Accessories**, **Zone-exclusive**, **In bags**, **Stats** and the Prestige **Class** filter. It counts **base attunes**: the Forge Level target doesn't change it, because this report counts attunes, not forge upgrades.

The first time you open it, the totals are worked out in the background (cards show `...` and *"working it out…"* for a moment).

## The dashboard

| Card | Shows | Click |
|---|---|---|
| **Attunes Left** | Remaining attunes for the current scope | Breakdown by expansion and content type |
| **Crafted Items Left** | Remaining craftable attunes | Materials per profession |
| **Currency Needed** | How many currencies you still need to buy out everything left | Totals per currency |
| **Remaining by Expansion** | Items left per expansion, with a progress bar | Same breakdown as Attunes Left |
| **Active Goals** | Your first three [goals](Goals-and-Favorites#goals) with progress and estimated clears | The Goals screen |
| **Top Raw Materials Needed** | The four biggest raw-material needs: **Needed** vs **Owned** | **See All Materials** opens the full list |

## Attunes Left breakdown

- **By expansion**: Classic / TBC / WotLK. Click to browse that expansion.
- **By content type**: Dungeons, Raids, Quests, World Drops, Vendors, Crafting. Click to browse that content type.
- **Events & Holidays**: shown when any event gear is left. Click to pick an event (Hallow's End, Brewfest, Midsummer Fire Festival, Love is in the Air, Lunar Festival, Noblegarden) and browse its gear like any other list.

Clicking a row drops you into the normal browser with your full filters applied.

## Crafting materials calculator

Under **Crafted Items Left**:

- **Raw materials needed (everything crafted)**: every reagent totalled across all professions.
- **Crafted items left by profession**: click one for just that profession's materials.

Each material row shows how many you still need. **Click a material** to see which remaining items need it.

### How the numbers work
They are true **raw** materials:
- Craftable parts are broken down **the whole chain**: a Mithril Casing becomes bars, bars become ore.
- Everything the current character already has (**bags, bank and resource bank**) is subtracted **at every level** of the chain.
- Recipes that produce more than one item per craft are accounted for.

So if you need 2 casings and hold 1 casing and 1 bar, the list just says the ore for the remainder.

### Reagent data
Reagent lists for all eleven professions are **built in** (from the 3.3.5a client craft data), covering the attunable gear and every craftable intermediate its recipes reach, so the calculator works out of the box.

Synastria-custom recipes aren't in that data. AttuneNext **records them whenever you open a profession's crafting window**, on any character, shared account-wide. When remaining recipes still lack data, the materials screen says how many (*"3 remaining recipe(s) missing reagent data"*). Open that profession window once to fill them in.

## Currency needed

One row per currency (Gold last) with the total needed to buy out everything left, and *"you have N"* underneath. Click a currency for the list of remaining items it buys, with costs and stock. See [Vendors and Prices](Vendors-and-Prices).
