# Search

The **Search** field sits in the top bar and works from every screen. Type at least **two letters** and the results replace the current screen. Clear the box (or press **Esc** in it) to go back to where you were.

Results update about a quarter of a second after you stop typing, so typing quickly doesn't stall the game.

## What you can search: the Find chip

Click **Find:** to cycle what the box searches:

| Find | Matches | Clicking a result |
|---|---|---|
| **Attunables** (default) | Attunable items by name | Opens the item's [source page](Browsing#the-item-source-page): every source and drop rate |
| **Vendors** | Vendor NPCs by name | Sets a [waypoint arrow](Waypoint-Arrows) to the vendor and opens their stock |
| **Dungeons** | Dungeon names, **one result per difficulty** | Opens that dungeon's item list at that difficulty |
| **Raids** | Raid names, one result per difficulty/size | Opens that raid's item list |
| **Professions** | Profession names, one result per expansion | Opens the profession's craftable item list |
| **Quests** | Quest names | Sets the arrow to the quest giver (or next chain step) and opens its rewards |

Each result shows *attuned / total* so you can see at a glance whether it's worth going.

## Filters: On / Off

The **Filters:** chip next to Find decides whether results respect your active [filters](Filters-and-Sorting):

- **On** (default): results follow faction, bind, accessories, zone-exclusive, in bags, stats, scope, forge level and the other filters, consistent with the rest of the addon.
- **Off**: shows matches your filters would hide. Use it to find something your faction/bind/difficulty filters are hiding.

When matches are hidden, the results say so: *"3 item(s) match "band" but are hidden by your current filters"*.

## Notes

- Item results are capped at 60. Type more letters to narrow down. The list says how many more there are.
- Item results sort by **Name** or **Distance** (the [Sort](Filters-and-Sorting#sort) chip). Distance uses each item's best source zone.
- Searching runs against the scanned item database. Right after the first login it may say *"Indexing in the background - try again in a moment…"*.
- Items the client doesn't know the name of yet won't match until they're cached. Search never floods the server with item requests.
- A search (query + Find type) can be saved as a [favorite](Goals-and-Favorites#favorites).
