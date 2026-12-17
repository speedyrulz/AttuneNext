# In-Game Helpers

AttuneNext does more than the main window. These features work while you play, and each one can be switched off in [Options](Options).

## Item tooltips

*Option: **Tooltip info** (on by default)*

Item tooltips everywhere (bags, bank, vendors, loot, chat links, the AttuneNext window) get extra lines, **only on items you still need**, so tooltips stay clean:

```
AttuneNext: still needed
best source: 42% - Captain Greenskin (The Deadmines)
```

If this character can't attune the item but someone on your account can, it says so instead:

```
AttuneNext: needed on the account - Roguey (Rogue) can attune it
```

## Alerts

*Option: **Alerts** (on by default)*

So you never pass on an attune by accident:

| When | Alert |
|---|---|
| A loot window contains an item this character still needs | **Attunable drop:** [item] - you still need it! |
| A group loot roll starts for one | **Roll started:** [item] - you still need it! |
| An item you're **wearing** finishes attuning | **Fully attuned:** [item] - swap it for the next one! |

Alerts appear in chat and as on-screen text. Loot alerts are throttled, so re-opening the same corpse doesn't spam you. The "fully attuned" alert fires **once per item**, only when it actually reaches 100% (not on every progress tick).

## Zone-entry note

*Option: **Zone-entry chat note** (on by default)*

Entering a zone or instance prints how much is left there:

> **12** attunables left in **The Deadmines**

It prints once per zone you enter, and follows your filters. Right after login, while caches are still cold, the count is worked out in the background, so the note (and the instance HUD) can appear a moment after you arrive.

## Instance HUD

*Option: **Instance HUD** (on by default), or `/an hud`*

Inside a dungeon or raid, a small window lists **what's left in that instance**, with each item's drop chance and source. It updates live as you attune things.

- **Drag** it to move it. **Drag the bottom-right grip** to resize it; a taller HUD shows more lines (otherwise extra items collapse into *+N more…*).
- The title shows the instance and how many items are left.
- It follows your filters, including [Match my instance difficulty](Filters-and-Sorting#difficulty-and-size), so in Ulduar-10 it lists only the 10-man loot.
- The **X** hides it. Turn it back on in Options or with `/an hud`.
- **Reset the HUD size & position** in Options (or *Reset HUD size/pos* in Interface Options) puts it back at the top-center of the screen.

## Goal window

*Option: **Goal window** (on by default)*

A small draggable window with a progress bar for each tracked goal (up to ten). See [Goals and Favorites](Goals-and-Favorites#the-goal-window).

## Nameplate marking

*Options: **Nameplates** section of the Options screen, or `/an plates`*

Mobs that still **drop** something you haven't attuned get a **green** glow on their nameplate and a *drops N* tag. NPCs that **sell** something unattuned glow **blue** with *sells N*.

| Setting | Values |
|---|---|
| **Mark nameplates** | **Off** (standard plates) / **On** (default: anything unattuned) / **Respect filters** (only items that pass the window's filter chips, including In bags and Stats) |
| **Attunes counted** | **Whole account** (default: marks what no character has attuned) / **This character**. Applies in On mode; Respect-filters mode follows the window's own scope chip. |
| **Pulse the glow** | On (the mark breathes) / Off (steady glow) |

How it works:
- Mobs are marked automatically from the zone's loot data, by name.
- Vendors light up once you **mouse over, target or open** them, because vendor stock isn't part of the zone loot data.
- Vendors need **friendly nameplates** on (**Shift-V**). The addon reminds you if they're off. **V** toggles enemy plates.
- Works with the default plates, **ElvUI** and **KuiNameplates**.

Diagnostics:

| Command | Does |
|---|---|
| `/an plates` | Cycle Off → On → Respect filters |
| `/an plates report` | How many NPC names are indexed for this zone, how many were learned by sight, and how many plates are marked |
| `/an plates why` | Target (or mouse over) an NPC first. Walks the full decision and says exactly which step fails |

## Alt awareness

Each character you log in records which items **it** can attune (account-wide, refreshed every login). Item pages and tooltips can then tell you:

> not for this character - **Roguey (Rogue)** can attune it

Snapshots of characters you haven't logged in for 60 days expire automatically.

## Background scanners

These run silently; there's nothing to configure.
- **Merchant scanner**: records the prices and stock of attunable items at every vendor you open. See [Vendors and Prices](Vendors-and-Prices).
- **Profession scanner**: records the reagents of every recipe in any profession window you open, which fills in Synastria-custom recipes for the [materials calculator](Whats-Left#crafting-materials-calculator).
- **Speed Buff reader**: reads your Dungeon Challenge / Speed Buff auras inside instances. See [Run Length and Speed Buff](Run-Length-and-Speed-Buff).
