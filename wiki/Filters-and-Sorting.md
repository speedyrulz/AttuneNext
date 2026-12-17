# Filters and Sorting

Filters are the chips under the top bar. Each chip shows its **current value**, so you can see what's active at a glance. Click to cycle; hover for a tooltip.

Almost every filter is **global**: it changes the counts at *every* level of the menu, not just the final item list. With *BoE only* on, the dungeon list already shows how many Bind-on-Equip pieces each dungeon has left, without drilling in.

When the chips need a **third row** (for example a Prestige character on a vendor or raid screen), the list moves down one row to make room instead of being covered.

Filters are saved between sessions. **Reset all filters** in [Options](Options) puts every filter and sort back to its default. [Favorites](Goals-and-Favorites#favorites) save a screen *with* its filter set.

## Summary

| Chip (values) | Default | Where it appears |
|---|---|---|
| [Scope](#scope): Character / Account | Character | Everywhere |
| [Faction](#faction): Both factions / Alliance / Horde | Both | Everywhere |
| [Forge Level](#forge-level): Attunable / Titanforged / Warforged / Lightforged | Attunable | Everywhere |
| [Bind](#bind): Both binds / BoP only / BoE only | Both | Everywhere |
| [Accessories](#accessories): On / Off | On | Everywhere |
| [Zone-exclusive](#zone-exclusive): On / Off | Off | Everywhere |
| [In bags](#in-bags): Show / Hide | Show | Everywhere |
| [Stats](#stats): Any / picked stats | Any | Everywhere (opens a picker) |
| [Class](#class-prestige-mode): All / a class | All | Everywhere, only with Prestige mode on |
| [Difficulty](#difficulty-and-size): Any / Normal / Heroic / Mythic | Any | Dungeon and raid selection screens |
| [Raid size](#difficulty-and-size): Any / 10-man / 25-man | Any | Raid selection screens |
| [Currency](#currency): All currencies / Gold / Honor & Arena / Emblem / Token vendors | All | Vendor zone list, currency list |
| [Stock](#stock): All / Limited / Unlimited | All | Every vendor screen |
| [Affordable](#affordable): Any price / Affordable only | Any price | Every vendor screen |
| [Rares](#rare-spawns): All spawns / Rares only | All spawns | World Drops screens |
| [Quests](#quests-my-quests--all-classes): My quests / All classes | My quests | Quest screens |
| [Sort](#sort) | per screen | Sortable lists |

## Scope
**Character** (default) counts what *this character* can attune. It respects your class, armor type and level, and an item is done when this character has it at 100%.
**Account** counts every attunable item, and an item is done if **any** of your characters has attuned **any** version of it.

Numbers differing between characters is expected in Character scope: a lower-level or different-class character can attune fewer items.

## Faction
Hides content locked to the other faction: faction-only quests, faction vendors, and faction-restricted gear (heirlooms, tabards, PvP sets, and raid loot such as Trial of the Crusader's Alliance/Horde items). Neutral content always shows.

Faction data is built in (the same server-authoritative list behind the in-game "Faction:" tooltip line), so it works without caching anything. Quests are gated too: other-faction quest rows are hidden, and items obtainable **only** from the other faction's quests disappear from every list, count and recommendation. Items that also drop or are sold somewhere are unaffected.

## Forge Level
Sets the state you're working toward. An item counts as **left** until it reaches that level:

| Forge Level | "Left" means |
|---|---|
| **Attunable** | not yet attuned |
| **Titanforged** | not yet Titanforged or better |
| **Warforged** | not yet Warforged or better |
| **Lightforged** | not yet Lightforged |

Item lists show forged items tagged **TF / WF / LF**. Quest rewards can't be forged, so they count as complete once attuned.

## Bind
**Both binds / BoP only / BoE only.** Bind type is built in for vendor gear and read from the item tooltip otherwise. An item the client hasn't cached yet may not classify until you've seen it once; AttuneNext re-checks once the client knows it, and a [Rescan](Performance-and-Caching#rescanning) re-checks everything.

## Accessories
Cloaks, rings, necklaces and trinkets aren't restricted by armor type, so *any* of your characters can attune them account-wide. Turn Accessories **Off** to hide them and focus each character on class-specific gear (armor of its type and its weapons). Uncached items are treated as non-accessory until checked.

## Zone-exclusive
When **On**, every level only counts and shows items that drop **nowhere but a single zone**. Great for prioritising a lockout: you can see from the dungeon list how many exclusive items each place still has.

## In bags
*Added in v3.6.1.*

**In bags: Hide** drops items you already **carry but haven't attuned yet** from every list, count, recommendation and filtered nameplate. You've looted them, so there's nothing left to chase. "Carry" means your bags, your bank (including bank bags) or equipped. The resource bank isn't checked.

It updates by itself as you loot, bank or equip things. The default is **Show**.

## Stats
*Added in v4.1.0; resistances added in v4.1.1.*

Click the **Stats** chip to open a picker and tick the stats you want. Every list, count, recommendation and filtered nameplate then shows only gear carrying them. There are 26 to choose from:

| | | |
|---|---|---|
| Strength | Agility | Stamina |
| Intellect | Spirit | Attack Power |
| Spell Power | Hit | Critical Strike |
| Haste | Expertise | Armor Penetration |
| Spell Penetration | Mana per 5 sec | Defense |
| Dodge | Parry | Block |
| Resilience | Health per 5 sec | Fire Resistance |
| Nature Resistance | Frost Resistance | Shadow Resistance |
| Arcane Resistance | Gem sockets | |

At the top of the picker:
- **Show gear with:** switches between **any** of the picked stats (Haste *or* Crit) and **all** of them (Haste *and* Crit).
- **Clear all** turns the filter off.

Click the chip again (or **Back**) to close the picker. The chip shows your pick: *Stats: Any*, *Stats: Haste*, or *Stats: 3 (any)*.

How stats are read:
- From the item itself, with the client's `GetItemStats`. Older items with separate melee/ranged/spell ratings count toward the combined stat (melee hit counts as Hit, and so on). Attack Power includes ranged and feral attack power; Spell Power includes the old spell damage and healing stats; Block includes block value. Resistances are the five schools found on gear (Fire, Nature, Frost, Shadow, Arcane); armor isn't counted as a resistance.
- **Random-enchant gear** ("of the Bear") matches on its **base stats only**.
- An item **your client hasn't cached yet stays hidden** until it is, because its stats can't be confirmed.
- The first time you pick a stat, a background sweep reads the whole item list. Results are cached for the session, and a [Rescan](Performance-and-Caching#rescanning) clears them.

## Class (Prestige mode)
After prestiging you attune as two classes at once. Turn on **Prestige mode** in [Options](Options) to get a **Class** chip that narrows everything to one class's gear: its armor types, learnable weapon types, its relic, and explicit "Classes: …" tooltip locks (which always win). Cloaks, rings, necks and trinkets count for every class, and items the client hasn't seen yet are never hidden.

A second option, **Class filter means**, picks between:
- **The class's own gear** (default): a Warrior does *not* pass cloth.
- **Anything it can equip**: a Warrior passes cloth too.

Weapons, shields, relics and class locks stay strict in both. Turning Prestige mode off resets the Class filter to All. Counts, What's Left, recommendations and nameplates (in Respect-filters mode) all follow it.

## Difficulty and Size
On dungeon/raid selection screens (before you pick an instance):
- **Difficulty** cycles Any / Normal / Heroic / Mythic. On a dungeon it collapses each entry to the matching difficulty.
- **Raid size** (raid screens) cycles Any / 10-man / 25-man.

Combine them: *Heroic + 25-man* shows only 25-man Heroic. Dungeons and single-difficulty raids ignore Size.

**Match my instance difficulty** (option, on by default): while you're inside a dungeon or raid, *that* instance's list shows only the difficulty you're in (e.g. only 10-man while in Ulduar-10). It follows you if you change difficulty, only affects the instance you're physically in, and switches off as soon as you set the Difficulty or Size chip yourself. The [instance HUD](In-Game-Helpers#instance-hud) and run recommendations follow the same narrowing.

## Currency
On vendor screens: All currencies / Gold vendors / Honor & Arena / Emblem vendors / Token vendors. You can set it **before** picking a zone, so the zone list only shows zones that sell things for, say, Emblems.

## Stock
On every vendor screen (zone list, currency list, vendor list, item list): **All / Limited / Unlimited**. Limited-stock items sell a few at a time and restock on a timer. On a specific vendor it uses that vendor's exact stock; on the broader lists an item counts as limited if any vendor sells it that way.

## Affordable
On every vendor screen. When on, only items you can pay for **right now** with your current gold, honor, arena points and emblems/tokens (an item counts if you can afford any one of the ways it's sold). It refreshes automatically as your balances change.

## Rare spawns
On World Drops screens: **Rares only** limits everything to gear that drops from rare / rare-elite spawns (505 rare NPCs, 356 with mapped spawn points). Zones are tagged `(rares)` while it's on.

## Quests (My quests / All classes)
On quest screens. **My quests** (default) hides quests your character's class or race can never take, like the class-locked ring trios. Under Character scope it also removes rewards obtainable **only** through such quests from every list, count and recommendation. Account scope keeps them, since an alt can do the quest. Switch to **All classes** to see everything.

Synastria's custom quests aren't in the generated class/race data. Masks for them can be added to `ANx.QuestClassExtra` / `ANx.QuestRaceExtra` in `Core.lua`. With `/an debug` on, quest rows show their quest id to make collecting these easy.

## Current level filter
Not a chip. It's an option on the [On-screen recommendations](Recommendations#options) section of the Options screen. When on, the **whole window** hides content above your level: every list, count and card hides items whose required level you don't meet (vendor stock included), and it re-checks when you level up. The AttuneNext button has its own separate level filter that only affects the button's picks.

## Sort
Cycles the order of the current list. Your choice is **remembered per screen type**.

| List | Sort modes |
|---|---|
| Instance, zone, quest, currency, vendor, profession and event lists | Default → Name → Attuned % → Attunes Left → Distance |
| Item lists | Drop % → Name → Progress → Distance |
| Search results | Name → Distance |

**Distance** puts what's near you first: same zone, then same continent, then everything else. Instances have no world coordinates, so Distance falls back to name order there. Your position is read at most once a second and never while the world map is open, so sorting doesn't yank your map around.
