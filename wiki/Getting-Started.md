# Getting Started

Type **`/an`** (or `/attunenext`, or left-click the minimap emblem) to open or close the window. **Esc** also closes it.

## The home screen

The window opens on a dashboard:

- **Recommended Next**: a live card showing what AttuneNext would recommend right now (an item, or a whole run if you've turned on [whole-run mode](Recommendations#whole-run-mode)). **Show Me** (or a click anywhere on the card) opens it.
- **Three expansion cards** (Classic, The Burning Crusade, Wrath of the Lich King): attuned / total, percentage and a progress bar. Click one to browse that expansion.
- **Active Goals**: up to four of your tracked [goals](Goals-and-Favorites) with progress bars. Click the card to open the Goals screen.

While the first background scan is running, cards show placeholders and fill in a moment later.

## Window layout

```
┌──────────┬──────────────────────────────────────────────────────────┐
│ emblem   │ [AttuneNext]  [ Search ]  [Find: …] [Filters: …]  ⚙ ⟳ ✕ │  top bar
│          │ [Back] [Home] [Fav +]   Classic > Dungeons > …           │  nav row + breadcrumb
│ Home     │ [chip] [chip] [chip] [chip] [chip]                       │
│ Browse   │ [chip] [chip] [chip] [chip]                              │  filter chips
│ What's   │ ┌──────────────────────────────┐ ┌──────────────────┐   │
│  Left    │ │ list rows                    │ │ Item Details     │   │
│ Favorites│ │  (icon, name, source, drop%) │ │                  │   │
│ Goals    │ │                              │ │ Recommended Here │   │
│ Options  │ └──────────────────────────────┘ └──────────────────┘   │
│          │ status line                                              │
└──────────┴──────────────────────────────────────────────────────────┘
```

### Top bar
| Control | What it does |
|---|---|
| **AttuneNext** (the painted wordmark) | The [AttuneNext button](Recommendations#the-attunenext-button): jumps to a recommended next item (or run) and opens it. |
| **Search** field | Type at least two characters to search. See [Search](Search). Esc clears it. |
| **Find:** | Cycles what you're searching: Attunables, Vendors, Dungeons, Raids, Professions, Quests. |
| **Filters:** | Whether search results respect your active filters (On) or ignore them (Off). |
| ⚙ **gear** | Opens the [Options](Options) screen. |
| ⟳ **refresh** | Rescans the loot database, throwing away the saved scan. See [Performance and Caching](Performance-and-Caching#rescanning). |
| ✕ | Close. |

### Nav row
- **Back** goes up one screen. **Home** returns to the dashboard. Both hide on the home screen.
- **Fav +** saves the current screen *together with your active filters* as a [favorite](Goals-and-Favorites#favorites). On a screen that's already saved with the same filters it reads **Fav -** and removes it.
- The **breadcrumb** shows where you are (for example *Classic > Dungeons > The Deadmines*). Each segment is clickable and jumps straight back to that level.

### Filter chips
Every filter is a uniform chip showing its **current value** (e.g. *Character*, *Horde*, *Both binds*) in its own color, with an icon. Hover for a tooltip, click to cycle. Only the chips that apply to the current screen are shown; the rest hide. When they need a third row, the list moves down to make room. The **Stats** chip opens a picker instead of cycling. All of them are explained on [Filters and Sorting](Filters-and-Sorting).

### Sidebar
| Entry | Goes to |
|---|---|
| **Home** | The dashboard above. |
| **Browse** | *Browse by Expansion* or *Browse by Content Type*. See [Browsing](Browsing). |
| **What's Left** | The totals-only report. See [What's Left](Whats-Left). |
| **Favorites** | Your saved screens. See [Goals and Favorites](Goals-and-Favorites#favorites). |
| **Goals** | Your tracked goals. See [Goals and Favorites](Goals-and-Favorites#goals). |
| **Options** | All settings. See [Options](Options). |

The active section is outlined in teal. Sidebar entries work from anywhere.

### The list
Most screens are a scrolling list of rows. Each row has an icon, a name, a description line, a count on the right (*attuned / total* for places, drop % for items) and a **teal progress bar** (gold when complete). Rows with a known location show a small green `>`; clicking them sets a [waypoint arrow](Waypoint-Arrows).

### The side pane
Browse screens get a right-hand column:
- **Item Details** appears when you click an item: icon, name, progress, best source, cost. **Full details** opens the item's full source page. **Point the arrow** sets an arrow to its best source.
- **Recommended Here**: a recommendation drawn from *the screen you're looking at* (raid screens get a raid, vendor screens get a vendor item, and so on). **Show Me** opens it; **Track as a goal** adds it to your goals. See [Recommendations](Recommendations#the-recommended-cards).

## Mouse cheatsheet

| On an item row | |
|---|---|
| **Click** | Select it (details appear in the side pane) |
| **Click again** | Open its full source page (every source and drop rate) |
| **Shift-click** | Link it in chat |
| **Right-click** | Waypoint arrow to its best source (see [Waypoint Arrows](Waypoint-Arrows#right-click-any-item)) |
| **Hover** | The normal item tooltip, plus AttuneNext's lines |

| Elsewhere | |
|---|---|
| Favorite / goal row: **shift-click** | Remove it |
| Minimap button: **left / right-click, drag** | Open the window / open Interface Options settings / move it around the minimap |
| Breadcrumb segment: **click** | Jump back to that level |

## Two looks

By default the window uses the painted AttuneNext art pack (art by Jeff): ornate border and corners, painted chips, cards and thumbnails for all 74 dungeons and raids. If you prefer plain frames and standard Blizzard buttons, turn on **Unskinned layout** in [Options](Options) or type `/an unskinned`. The switch is instant; no reload needed. The logo and sidebar emblem stay painted either way.

There's also a separate, minimal [Simple Browse Window](Simple-Browse-Window) (`/an browse`).
