# Simple Browse Window

A deliberately plain, standalone window for people who just want the lists: the AttuneNext wordmark, the two browse entry points, the filters for whatever you're looking at, and the lists themselves, in standard WoW dialog styling.

It has no sidebar, goals, favorites, side pane or recommendation button.

## Opening it

| Way | |
|---|---|
| `/an browse` | Toggle the window |
| `/anbrowse` | Same, shorter |
| `/run AttuneNextBrowse()` | Same, handy in a macro |

You don't need to have opened the main window first.

## Using it

- Start with **Browse by Expansion** or **Browse by Content Type**, then drill down exactly as in the main window. See [Browsing](Browsing).
- **Back** goes up a level; the current level's name sits next to it.
- The **filter buttons** for the current screen (Attunes, Faction, Forge, Bind, Accessories, Class, Zone-excl, Stats, In bags, Difficulty, Size, Currency, Stock, Affordable, Rares only, Quests, Sort) wrap over as many rows as needed. They're the same filters as the main window's [chips](Filters-and-Sorting).
- **Stats** opens the stat picker in the **main window**, since the simple window has no picker of its own. **In bags** toggles Show / Hide in place.
- **Drag** the window to move it. Its position is saved.
- **Drag the bottom-right grip** to resize it (up to 1000×1000). A taller window simply shows more rows. The size is saved.
- The window follows the main window's **scale** setting.

## Shared with the main window

The simple window uses the main window's list builders and filter settings, so its lists, counts and filters **match exactly**. Changing a filter in one changes it in the other.
