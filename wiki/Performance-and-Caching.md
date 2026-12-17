# Performance and Caching

AttuneNext works on a database of tens of thousands of items and millions of source rows, but it's built so that nothing heavy runs on the main thread while you play. v4.0.0 rebuilt the login scan around reading the server's loot database without copying it.

## What happens at login

1. **Instant numbers.** On logout the addon saves a snapshot of every item's status. At login it shows real numbers from that snapshot right away, refreshes in the background once the server's data arrives, and announces when it's current.
2. **The structural scan.** The first time ever (and after a rescan), AttuneNext walks the server's loot database to work out which items belong to which expansion, instance, difficulty, zone, vendor and profession. Lists show **Scanning…** while it runs.
3. **The saved scan.** That scan is **saved between sessions**, so later logins skip it. It's keyed to the **server data version and the addon version**, and a change to either triggers one automatic rebuild.
4. **Background warm-up.** After the scan, and also on logins that restored the saved scan, a warm-up pre-computes the per-item details your **active filters** need, so the first visit to a screen doesn't stall. It waits until the server's data is ready.

Your **attunement progress is always read live**, so the numbers are never stale. Only the structure is cached.

## How the scan reads the loot database

Since v4.0.0:
- **Source rows are streamed, never copied.** Every scan, count and filter reads rows straight off the server API and stops at the first row that decides it, instead of building a Lua table per row.
- **Each item is classified once per scan** into a compact memo that every zone reads, instead of once per zone that lists it.
- **Each zone and instance difficulty is fetched once per session.** The zone-fetch API costs 60–140 ms per call on the live client, so it's never repeated.
- **Best-source lookups use a per-item index.** One walk per item answers every "best source in this zone" question for zone lists, rankings and the instance HUD.

## The background pump

Expensive work (scans, run rankings, recommendation picks, the What's Left report, the stat sweep) runs on a background pump with a frame budget of **10 ms**, dropping to **4 ms in combat**. Work yields after **2 ms slices**, and the garbage collector gets small bounded steps inside the same budget. Screens paint immediately and fill in a moment later. That's why you'll occasionally see *Scanning…*, *Finding a pick…* or `...` placeholders.

## Filter-aware warm-up

The warm-up only computes what your current filters actually read. With default settings it skips bind types, accessory slots, quest-side data, item levels and item stats for the whole database. Switch one of those filters on (Bind, Accessories Off, a one-faction filter, a level filter, or a [Stats](Filters-and-Sorting#stats) pick) and the missing data is topped up in the background instead of stalling the next screen.

## Caches and when they clear

- Stats and lists are cached until something actually changes: a filter, an attune **completing**, a zone change that matters, new vendor or profession data.
- Progress ticks from the server (which arrive on almost every kill while wearing attuning gear) don't wipe the caches. Only a finished attune does.
- **Tooltip results are remembered across sessions.** Bind type, faction lock and class lock come from item tooltips; they're saved at scan end and logout and restored at load, so a saved Bind or Faction filter no longer re-reads thousands of tooltips every login.
- **In bags: Hide** builds one owned-items set per bag, bank or equipment change instead of asking the client about each item.
- Item **stats** (for the Stats filter) are cached for the session.
- Merchant, profession-window, currency and aura events check whether anything really changed before invalidating anything.
- Scrolling only repaints rows; it never rebuilds the list.
- While caches are cold at login, the zone-entry note and instance HUD are worked out in the background and appear when ready.

## Rescanning

Press **⟳ Rescan** in the top bar, **Rescan loot DB** in Interface Options, or type `/an reset`. This throws the saved scan away, clears the remembered tooltip results and the stat cache, and rebuilds. Do it:
- after a big server content patch, if lists look wrong;
- if a filter is hiding items the client hadn't cached yet (bind type, accessories, stats), since a rescan re-checks them.

You usually don't need to: a new server data version or addon version rebuilds automatically.

## Memory

- v3.6.0 roughly halved the addon's data memory: the bulk data files are stored packed, and per-item flags share one compact table. See [Developer Notes](Developer-Notes).
- v3.6.2 fixed an out-of-memory crash during the login scan. The source cache is capped by record count, not just item count.
- v4.0.0's streamed scan cut peak memory during the scan from about 109 MB to 37 MB in testing.

**Running AttuneNext and AttuneNext-Simple together** scans the loot database twice. They work side by side, but if you only use one, disable the other to save a lot of memory.

| Command | Shows / does |
|---|---|
| `/an perf` | Full performance telemetry. See [Slash Commands](Slash-Commands#what-an-perf-reports). |
| `/an perf reset` | Zeroes the counters |
| `/an srcstats` | The loot database's shape: rows per item, heaviest items |
| `/an flush` | Releases the item-source working set and reports what was freed |

## Saved data size

To keep `AttuneNext.lua` in SavedVariables small:
- vendor prices and stock are stored only for **attunable** items;
- "unlimited stock" isn't written at all (it's the default);
- alt snapshots are one compact string per character and expire after 60 days unplayed;
- old-format saved data is cleaned up automatically, once.
