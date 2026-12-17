# Developer Notes

Notes for anyone reading, patching or extending the addon.

## File layout

Load order is the order in `AttuneNext.toc`.

| File | Role |
|---|---|
| `Core.lua` | Namespace (`ANx`, exposed as the global `AttuneNext`), constants, saved-variable defaults, filter predicates, packed-data accessors, the item-flag cache, events, slash commands |
| `Data_*.lua` | Static data (see below) |
| `Engine.lua` | Loot-DB scanning, source classification, stats and caching, the background pump, recommendation picks and run ranking, the What's Left report |
| `SpeedAura.lua` | Reads Speed Buff / Dungeon Challenge auras for personal run times |
| `Nameplates.lua` | Nameplate marking |
| `MerchantScan.lua` | Records vendor prices and stock |
| `TradeSkillScan.lua` | Records recipe reagents from profession windows |
| `QuestArrow.lua` | Quest chains, waypoint dispatch (Carbonite → TomTom → chat), the right-click item router |
| `Tooltip.lua` | Tooltip lines |
| `Alerts.lua` | Loot / roll / fully-attuned alerts |
| `ZoneWatch.lua` | Zone-entry note and the instance HUD |
| `GoalHud.lua` | The on-screen goal window |
| `AltCache.lua` | Per-character "can attune" snapshots |
| `UI.lua` | The main window: frame, chips, sidebar, view builders, home / What's Left / side pane, recommendations UI |
| `Win_Browse.lua` | The simple browse window (reuses `UI.lua`'s builders) |
| `Settings.lua` | Interface Options panel and the minimap button |
| `RunTimer.lua` | Retired. Not loaded by the `.toc`, safe to delete. |
| `Textures/` | The art pack atlases (`.tga`) |
| `docs/` | Developer documents: `HANDOFF.md` (current state and workflow) and `perf-audit/` (the v3.6.2 performance audit report, measured prototype diffs and the headless Lua harness tools). Excluded from release archives by `.gitattributes`. |

Saved variables: `AttuneNextDB` (one per account). Defaults live in the `defaults` table in `Core.lua`. Missing keys, including keys inside existing sub-tables, are filled in on load.

## Data files

**Hand-editable** plain Lua tables:
- `Data_Instances.lua`: instances: expansion, kind (`D`/`R`), map id, difficulties.
- `Data_Zones.lua`: zones: AreaTable id, expansion, `city=true` for vendor-only entries.
- `Data_Events.lua`: holiday events and their boss / loot-object / container ids.
- `Data_Levels.lua`: minimum recommended levels per instance and zone (stock 3.3.5 values).

**Generated, plain** tables (regenerate rather than hand-edit):
- `Data_Times.lua`: clear-time estimates as multiples of an average run (1.0 = 15:00).
- `Data_Art.lua`: the art atlas coordinates, generated from the art-pack manifest.

**Generated, packed** files: quest givers and names, quest requirements, quest item starts, vendor costs, vendor locations, vendor stock, item bind types, item slots, item factions, mob spawn counts, rare NPCs and locations, profession recipes, reagents. They're stored as **sorted fixed-width hex-record strings or parallel arrays** rather than one Lua table per row, which is what keeps memory down.

- Each generated file **documents its own encoding in a header comment**.
- Read them through the accessors in `Core.lua` (`ANx.PackedFind`, `ANx.QuestGiver`, `ANx.QuestNameOf`, `ANx.VendorLoc`, `ANx.ItemBindSeed`, `ANx.QuestRaceMaskOf` / `QuestClassMaskOf`, …), never by indexing the raw data.
- **Edit the generator and regenerate rather than hand-editing rows.**
- When regenerating, **diff the full set of top-level `ANx.*` assignments** against the original file, not just the table you re-encoded. A regeneration that silently drops a sibling table (e.g. `ANx.ProfessionOrder` in `Data_Professions.lua`) breaks whole screens without an error.

## The item-flag cache

Per-item predicates (bind, faction, accessory, quest-side, quest-only, quest-char-blocked, zone-exclusive, min-level) share **one bit-packed table**, `ANx.ItemFlags`, read with `ANx.FlagGet` / `ANx.FlagSet(id, shift, mask)` and the `ANx.F_*` shift constants. **0 always means "unknown"**. The table is never replaced; invalidation clears entries in place, so hot paths can hold a reference to it.

## Adding a filter

1. Add its default to `defaults` in `Core.lua`, and to `FILTER_RESET_KEYS` so *Reset all filters* covers it.
2. Gate items in `Engine.Eligible` (or the relevant list builder).
3. If it reads a new per-item predicate, add that predicate to `NeededPredicates()` in `Engine.lua`. Otherwise the [filter-aware warm-up](Performance-and-Caching#filter-aware-warm-up) won't pre-compute it and the first render after enabling it computes inline.
4. Add a chip in `UI.lua` (`Chip(...)`, visibility in `UI.Render`) and an entry in `UI.FilterDefs` for the simple window.
5. Add the key to `FILTER_FIELDS` in `UI.lua` so favorites save it, and a phrase to `FilterSummary` so the favorite's description shows it.
6. If it also counts in What's Left, apply it in `Engine.ScopeLeft` too.

## Custom quest restrictions

Synastria-custom quests aren't in the generated race/class data. Add bitmasks to `ANx.QuestClassExtra` / `ANx.QuestRaceExtra` in `Core.lua`. `/an debug` shows quest ids on quest rows.

## Testing offline

The addon code can be loaded with a standalone Lua interpreter against a mock WoW API for logic tests. `docs/perf-audit/tools/` has the headless harness (Lua 5.1 through Python `lupa`) and the equivalence checkers used for the v4.0.0 scan rewrite. Two lessons from doing that:
- Stub only PascalCase keys as widget methods. A catch-all stub makes guards like `if not b.anxPlate then create() end` see a truthy value and skip creating things.
- A mock can't reproduce frame layout, taint or the custom client's button skinning. Offline green is necessary, not sufficient. Always check in game.

## Releasing

1. Bump `ANx.VERSION` in `Core.lua` and `## Version` in `AttuneNext.toc`. A version change rebuilds every user's saved scan once.
2. Add an entry at the top of [CHANGELOG.md](https://github.com/speedyrulz/AttuneNext/blob/main/CHANGELOG.md).
3. Update the wiki pages in the repository's [`wiki/`](https://github.com/speedyrulz/AttuneNext/tree/main/wiki) folder for any user-visible change, in the same commit or pull request. The *Sync wiki* workflow copies changed pages to this Wiki when they land on `main`, so edit them there rather than here: an edit made here is overwritten the next time that page changes in `wiki/`.
4. Push or merge to `main`. The *Tag release* workflow sees the new version in `AttuneNext.toc`, tags the commit `vX.Y.Z` and starts the *Release* workflow, which checks the tag against `AttuneNext.toc` and `Core.lua`, zips the commit with an `AttuneNext/` top folder (`docs/`, `wiki/` and `.github/` are left out by `.gitattributes`) as `AttuneNext-vX.Y.Z.zip`, and publishes the release with the version's changelog entry as its text. It fails if CHANGELOG.md has no `## vX.Y.Z` section. Pushing a `vX.Y.Z` tag by hand also starts it.
