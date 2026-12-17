# Waypoint Arrows

AttuneNext can point an arrow at almost anything that gives you an item: quest givers (chain-aware), vendors, rare spawns, or an item's best source. Rows with a known location show a small green `>`.

## Which arrow is used

1. **Carbonite**, if installed: Carbonite's goto + HUD arrow. This works even with Carbonite's *Emulate TomTom* option disabled.
2. **TomTom**, if installed.
3. **Neither**: the location and coordinates are printed in chat (*"No arrow addon found (install Carbonite or TomTom)"*).

Chat confirms every arrow, e.g. *Waypoint set via TomTom: Gryan Stoutmantle (56.3, 47.5) in Westfall*. Locations in zones that aren't on the world map are printed only.

## Quests

Click a quest on a quest list, a **Quests** [search](Search) result, or a quest source on an [item's source page](Browsing#the-item-source-page). The arrow points at the **quest giver**.

### Chain-aware
If you can't pick the quest up yet, AttuneNext walks its prerequisite chain using your server-side completed-quest history and points at the **next quest you *can* do** instead. Chat explains:

> You can't pick up "X" yet. **Next step:** "Y" (3 quests in the chain before it unlocks)

It also warns when that next step needs a higher level. Other states:

| Tag | Chat says | Arrow |
|---|---|---|
| `[chain]` | Next step in the chain | To the next actionable quest's giver |
| `[in log]` | Already in your quest log, go finish it | None |
| `[done]` | Already completed on this character | None |
| *(a prerequisite is in your log)* | Finish that one first | None |

If the completed-quest history hasn't arrived from the server yet, it says *"Prerequisite check pending - server queried, click again in a moment"* and points at the giver in the meantime.

### Faction-aware
Dual-faction quests (an Alliance copy and a Horde copy sharing the same reward, like *Besieged!*) route to **your faction's version**. Chain steps that either faction can complete use the version your character can take. If every alternative belongs to the other faction, the arrow stops rather than routing somewhere unusable. On item pages the other faction's copy is tagged *[Alliance quest]* / *[Horde quest]*.

### Quests that start from a dropped item
Some quests have no fixed giver: they start from an item that drops. Those arrow to the **creature or chest that drops the starter** instead (141 such quests are mapped).

## Vendors

Click a vendor on a vendor list or a **Vendors** search result. The arrow points at the vendor, and their stock opens. About 1,050 equipment vendors have known locations. A small number of vendors are event-only and have no fixed location; chat says so.

## Rare spawns

On an item's source page, sources from rare / rare-elite mobs are tagged `[rare]`. Click one for an arrow to a **spawn point**. Rares patrol several camps, so **click again to cycle** through them (*Rare spawn point 2 of 4 - click again for the next one*). 356 rares have mapped spawn points, up to six each.

## Right-click any item

**Right-click** an item row anywhere in the window (or use **Point the arrow** in the side pane) to route to its **best source**:

1. **Drops**: the highest drop chance (ties go to the closest zone). A rare gets its spawn point; otherwise the arrow goes to the middle of the zone, since drop data names the zone, not the mob's patrol path. Instance drops with no overworld route are printed in chat.
2. **Quests**: the first quest your character can take, chain-aware as above.
3. **Vendors**: the **closest** vendor that sells it.
4. **Craft-only**: opens the profession's window instead (if this character knows it).

If the item only comes from a quest your character can't take, chat says which faction's quest it is.
