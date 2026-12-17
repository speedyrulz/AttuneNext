# Browsing

Click **Browse** in the sidebar. You get two entry points that lead to the same item lists:

- **Browse by Expansion**: Classic / TBC / WotLK first, then a content type. The classic flow.
- **Browse by Content Type**: Dungeons / Raids / Quests / … first, then the expansion. Handy when you want, say, "all the raids I still need". The content-type rows show totals across all three expansions.

Every row along the way shows **attuned / total** and a progress bar, and every count follows your active [filters](Filters-and-Sorting).

## Expansions

The three expansions are **Classic**, **The Burning Crusade** and **Wrath of the Lich King**. Click one to pick a content type. While an expansion's database is still being built, its row reads **Scanning…**.

## Content types

| Content type | Next screen | What it lists |
|---|---|---|
| **Dungeons** | Instance list | Every dungeon of the expansion. TBC and WotLK dungeons split into **Normal / Heroic / Mythic**, each counted separately. |
| **Raids** | Instance list | Every raid. WotLK raids split into **10 / 25** player (and 10N / 25N / 10H / 25H where the raid has them). |
| **Quests** | Zone list → quest list | Zones that have quests rewarding gear you still need. |
| **Zone World Drops** | Zone list | Open-world zones where gear drops off mobs, chests, lockboxes, fishing or pickpocketing. |
| **Vendors** | Zone list → currency → vendor | Zones and cities with vendors, grouped by the currency they charge. |
| **Crafting** | Profession list | Professions with attunable gear you can craft. |

### Dungeons and raids
Each instance shows its painted thumbnail. Single-difficulty instances are one row; multi-difficulty instances show a header with one row per difficulty. The description line under each row is the **single best item to chase there**: the highest-drop-rate thing you're still missing.

The [Difficulty and Size chips](Filters-and-Sorting#difficulty-and-size) narrow this list. While you're **standing inside** an instance, its list automatically shows only the difficulty you're in (the *Match my instance difficulty* option, on by default).

At the top of the list there's a **Track this set as a goal** row, which tracks every dungeon (or raid) of the expansion as one [goal](Goals-and-Favorites#goals).

### Quests
Pick a zone, then you see its quests with the number of attunable rewards. Clicking a quest **sets a waypoint arrow to its quest giver** and opens its rewards. Quest rows carry state tags:

| Tag | Meaning |
|---|---|
| `[chain]` | You can't pick it up yet. The arrow points at the **next quest in the chain** you *can* do, and chat explains what unlocks what. |
| `[in log]` | Already in your quest log. |
| `[done]` | Already completed on this character. |
| green `>` | A giver location is known. |

Quests your character's class or race can never take are hidden by the **My quests** chip (on by default). See [Filters and Sorting](Filters-and-Sorting#quests-my-quests--all-classes). More on arrows: [Waypoint Arrows](Waypoint-Arrows).

### Zone World Drops
Each zone shows its best world drop under the name. The **Rares only** chip limits everything to gear that drops from rare / rare-elite spawns, and tags zones `(rares)` while it's on.

### Vendors
Zone (cities are tagged `(city)`) → **which currency** (Gold, Honor, Arena, Emblem of Triumph, …) → **vendor** → items. Clicking a vendor **sets a waypoint arrow to the vendor** and opens their stock. An item you can buy several ways is listed under each currency. A currency row named *Unknown (visit vendor to scan)* means those prices aren't in the built-in data yet: open that vendor once. See [Vendors and Prices](Vendors-and-Prices).

### Crafting
One row per profession with attunable crafts for that expansion. The item list shows the **skill level** each recipe needs. Only items that are actually *crafted* appear here. Items that are merely quest turn-ins requiring a profession are listed under Quests.

### Events & Holidays
Seasonal gear (Hallow's End, Brewfest, Midsummer Fire Festival, Love is in the Air, Lunar Festival, Noblegarden) lives under **[What's Left](Whats-Left) → Attunes Left → Events & Holidays**. Each event lists its attunable gear, pulled live from the event boss's loot table and the loot objects it leaves (e.g. Ahune's Ice Chest, Noblegarden's Brightly Colored Eggs). Events with nothing attunable are hidden.

## Item lists

Every drill-down ends in a list of the actual items left, **sorted by drop rate** (most likely first) unless you change the [sort](Filters-and-Sorting#sort).

Each item row shows:
- the item (quality-colored) and its icon
- its best source in this context (*Creature: Captain Greenskin*)
- on the right: the **drop %**, or **Skill N** for crafts, or nothing on vendor lists (the price is in the description line)
- **TF / WF / LF** tags for forged items, **Attuned** for finished ones (visible when the [Forge Level](Filters-and-Sorting#forge-level) filter makes them "left")
- **N% progress** for partially attuned items, or **account has variant** when another version is done account-wide
- on vendor lists: the **cost** (every option, e.g. *50 Emblem of Triumph or 340g*) and **stock** (limited stock highlighted)

On a dungeon or raid list you can also **Track this difficulty as a goal** or **Track the whole instance**.

| Action | Result |
|---|---|
| Click | Select. The [side pane](Getting-Started#the-side-pane) shows its details. |
| Click again | Full source page (below) |
| Shift-click | Link in chat |
| Right-click | [Arrow to its best source](Waypoint-Arrows#right-click-any-item) |

When a list is empty, the message tells you which filter emptied it (*"No Bind-on-Equip items here"*, *"Nothing here you can afford right now"*, …).

## The item source page

Opened by clicking an item twice, by **Full details** in the side pane, or from a [search](Search) result. It shows:

- **Header**: name, attunement state (*Attuned*, *N% progress*, *Not attuned*), *account has a variant*, the cost if it's sold, and red warnings when it **can't be attuned by anyone** or **isn't attunable by this character**. In that case it names which of your alts *can* attune it (see [alt awareness](In-Game-Helpers#alt-awareness)).
- **Every source**, sorted by drop chance, with its type and zone:
  - **Quest** sources are clickable: arrow to the giver (or the next chain step), tagged `[chain]` / `[in log]` / `[done]`. The other faction's copy of a dual-faction quest is tagged *[Alliance quest]* / *[Horde quest]* and sorted to the bottom.
  - **Vendor** sources show price and stock instead of a chance.
  - **Rare spawns** are tagged `[rare]`. Click for an arrow to a spawn point, and click again to cycle through its other camps.
- If you got here from the AttuneNext button: **Ignore this item and pick another**. See [Recommendations](Recommendations#the-ignore-list).

`/an src <itemId>` prints the raw source data for an item in chat, which is handy for [reporting data issues](FAQ-and-Troubleshooting#reporting-a-data-problem).
