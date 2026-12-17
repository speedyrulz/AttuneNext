# Options

There are two places to change settings. They mirror each other: change something in one and the other updates.

- **The Options screen** inside the addon: the ⚙ gear in the top bar, or **Options** in the sidebar. It has every setting.
- **The Interface Options panel**: Esc → Interface → AddOns → **AttuneNext**, `/an settings`, or **right-click** the minimap button. It has the common settings plus action buttons.

Every setting is saved account-wide in `AttuneNextDB`.

## General

| Setting | Default | What it does |
|---|---|---|
| **Window scale** | 100% | 50%–200%. The Options screen cycles 50 / 75 / 90 / 100 / 110 / 125 / 150 / 200%; the Interface panel has a slider; `/an scale <0.5–2.0>` sets any value. |
| **Minimap button** | On | The AttuneNext emblem on the minimap. Left-click opens the window, right-click opens Interface Options, drag moves it around the minimap edge. Also `/an minimap`. |
| **Tooltip info** | On | *Still needed* + best source on item tooltips. See [In-Game Helpers](In-Game-Helpers#item-tooltips). |
| **Alerts** | On | Needed loot drops, group rolls, and "fully attuned, swap it". See [Alerts](In-Game-Helpers#alerts). |
| **Zone-entry chat note** | On | *N attunables left in <zone>* when you change zones. |
| **Instance HUD** | On | The what's-left window inside dungeons/raids. Also `/an hud`. |
| **Goal window** | On | On-screen goal progress bars. |
| **Match my instance difficulty** | On | Inside an instance, its list shows only the difficulty you're in. See [Filters](Filters-and-Sorting#difficulty-and-size). |
| **Prestige mode** | Off | Adds the **Class** filter chip. See [Filters](Filters-and-Sorting#class-prestige-mode). |
| **Class filter means** | The class's own gear | Shown while Prestige mode is on: *The class's own gear* or *Anything it can equip*. |
| **Run length** | Off | Off / Built-in estimates / Personal times only / Built-in + personal. See [Run Length and Speed Buff](Run-Length-and-Speed-Buff). |
| **Unskinned layout** | Off | Plain frames and standard buttons instead of the painted art pack (the logo stays). Instant, no reload. Also `/an unskinned`. The Interface panel calls it *Classic layout*. |
| **Debug logging** | Off | Extra chat output for troubleshooting, and quest ids on quest rows. Also `/an debug`. Not saved between sessions. |
| **Reset the HUD size & position** | | Puts the instance HUD back at its default spot and size. |
| **Reset all filters** | | Every filter chip and every screen's sort back to defaults. |

## The AttuneNext button

See [Recommendations](Recommendations#the-attunenext-button) for details.

| Setting | Default |
|---|---|
| **Focus the place with the most left** | Off |
| **Factor in drop rates** | Off |
| **Current level filter** (dungeons/raids/zones your level supports, items you can equip) | Off |
| **Recommend a whole dungeon/raid/zone**: Off / Dungeons only / Raids only / Dungeons & raids / Zones / All | Off |
| **Reset the ignore list** (shows the count; shared with the cards) | |

## On-screen recommendations

The *Recommended Next* / *Recommended Here* cards. They're always context sensitive, and what they recommend follows the screen. See [Recommendations](Recommendations#the-recommended-cards).

| Setting | Default |
|---|---|
| **Focus the place with the most left** | Off |
| **Factor in drop rates** | Off |
| **Current level filter**: filters the *whole window* (every list, count and card) to your level | Off |

## Nameplates

See [Nameplate marking](In-Game-Helpers#nameplate-marking).

| Setting | Default |
|---|---|
| **Mark nameplates**: Off / On / Respect filters | On |
| **Attunes counted**: This character / Whole account | Whole account |
| **Pulse the glow** | On |

## Interface Options panel extras

The panel has the General checkboxes, the AttuneNext button's options, and these buttons along the bottom:

| Button | Does |
|---|---|
| **Open AttuneNext** | Opens the main window and closes Interface Options |
| **Rescan loot DB** | Throws away the saved scan and rebuilds it. See [Performance and Caching](Performance-and-Caching#rescanning). |
| **Reset filters** | Same as *Reset all filters* |
| **Reset HUD size/pos** | Same as *Reset the HUD size & position* |
| **Reset ignore list (N)** | Clears ignored items and runs |

The nameplate and on-screen-recommendation options are only on the in-addon Options screen.
