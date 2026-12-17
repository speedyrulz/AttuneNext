# Data Sources and Credits

## Read live from the server

| Data | Source |
|---|---|
| Attunement status and progress, forge tiers | Synastria APIs: `GetItemAttuneProgress`, `CanAttuneItemHelper`, `HasAttunedAnyVariantOfItem`, `GetItemTagsCustom` |
| Item sources, drop rates, per-difficulty and per-zone loot | Synastria's loot database (`ItemLoc*` APIs) |
| Event gear | Read live from the loot DB by event boss / loot-object id |
| Speed Buff / Dungeon Challenge times | Your own buffs inside instances |
| Live vendor prices and stock | Merchant windows you open |
| Custom recipe reagents | Profession windows you open |
| Item stats (for the Stats filter) | The client's `GetItemStats` |
| Items you carry (for In bags) | Your bags, bank and equipped items |

These APIs are documented by **meh321** in the Synastria Discord and in the **SynastriaCoreLib** wiki by **imevul**.

## Built into the addon

| Data | Source |
|---|---|
| Quest givers, quest names, quest chains and prerequisites | **Questie** 3.3.5 database (widxwer/Questie) |
| Quest race/class restrictions (4,800+ race, 1,000+ class) | Questie 3.3.5 |
| Quests that start from a dropped item | Questie dropped-item quests + spawns |
| Vendor and NPC locations, vendor faction | Questie 3.3.5 |
| Rare NPCs (505) and their spawn points (356, up to six each) | Questie 3.3.5 |
| Item faction locks (3,600+) | synastrialoot (server-authoritative, matches the in-game "Faction:" tooltip line) |
| Vendor prices (~5,400 items, 6,800+ variants) and stock | **TrinityCore** TDB 3.3.5 world data |
| Creature spawn counts (~4,900 loot-bearing creatures) | TrinityCore world data |
| Profession recipe lists | **AtlasLoot** 3.3.5 |
| Recipe reagents (all eleven professions) | 3.3.5a client craft data |
| Instance clear-time estimates (73 instances) and minimum levels (74 instances, 72 zones) | Built-in tables (`Data_Times.lua`, `Data_Levels.lua`) |
| Instance, zone and event lists | Hand-editable `Data_*.lua` tables |

## Inspiration

Structure and API usage were inspired by **TheJournal**, **synastrialoot** and **VendorForgeList**. Nameplate marking is ported from **AttuneMaster**'s Hunt module and adapted to AttuneNext's data.

## Art

The painted AttuneNext art pack (border, emblem, wordmark, chips, cards, icons and thumbnails for all 74 dungeons and raids) is by **Jeff**. Item and material icons come from the game client.

## Author

AttuneNext is by **Jeff**, built with Claude.
