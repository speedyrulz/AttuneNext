# Slash Commands

`/an` and `/attunenext` are interchangeable. Arguments aren't case-sensitive. Anything unrecognised just toggles the window.

## Everyday

| Command | What it does |
|---|---|
| `/an` | Open / close the main window |
| `/an help` | List the commands in chat |
| `/an browse` (or `/anbrowse`) | Open / close the [Simple Browse Window](Simple-Browse-Window). In a macro: `/run AttuneNextBrowse()` |
| `/an settings` (or `config`, `options`) | Open the Interface Options panel |
| `/an minimap` | Show / hide the minimap button |
| `/an hud` | Turn the [instance HUD](In-Game-Helpers#instance-hud) on / off |
| `/an unskinned` (or `classic`, `skin`) | Toggle the plain, unskinned layout |
| `/an scale <0.5–2.0>` | Resize the main window, e.g. `/an scale 1.25` |

## Recommendations and run times

| Command | What it does |
|---|---|
| `/an timemode <off\|builtin\|personal\|both>` | Set how [run length](Run-Length-and-Speed-Buff) weighs into recommendations. With no argument, prints the current mode. |
| `/an times` (or `/an challenge`) | List known personal clear times (from your Speed Buff) |
| `/an times reset` (or `/an challenge reset`) | Clear recorded Speed Buff / Dungeon Challenge data |

## Nameplates

| Command | What it does |
|---|---|
| `/an plates` | Cycle [nameplate marking](In-Game-Helpers#nameplate-marking): Off → On → Respect filters |
| `/an plates report` | Summary of the nameplate index for the current zone |
| `/an plates why` | Explain why the target / mouseover NPC is or isn't marked |

## Data, performance and troubleshooting

| Command | What it does |
|---|---|
| `/an src <itemId>` | Print every source of an item with its source type, object type/id, drop chance, object name and zone. Handy for [reporting data issues](FAQ-and-Troubleshooting#reporting-a-data-problem). |
| `/an reset` | Full rescan: clears every cache, including the saved scan, and rebuilds. Same as the ⟳ button. |
| `/an perf` | Performance telemetry (see below) |
| `/an perf reset` | Zero the telemetry counters, e.g. before a test |
| `/an srcstats` | Walk the loot database in the background and print its shape: rows-per-item buckets, the heaviest items, and how many zones list them. Runs once the login scan has finished. |
| `/an flush` | Release the item-source cache and report how much memory it freed |
| `/an debug` | Toggle verbose debug logging (also shows quest ids on quest rows) |
| `/an ldb [dump\|globals]` | Developer diagnostic: dumps the Leaderboards menu's frame text and related globals |

### What `/an perf` reports

Since v3.6.3, `/an perf` reports what the addon actually did on your client this session:

- Lua memory (current, after a garbage collection, and peak), background jobs, and whether the caches are warm
- cache sizes: sources, stats, zones, run rankings, picks, drop odds
- frame rate, item universe size, and how long the login scan took after the server data arrived
- the background pump: frames used, total time, the worst frame and the job that caused it, and which yield point ended the longest slice
- source rows read per item, the heaviest item, source-cache flushes, and rows streamed without building tables
- zone classification: items classified by zone name vs. the localized fallback, with samples of unrecognised zone names
- client calls: tooltip scans (bind / class / faction), item cache requests, zone-fetch calls and their timing
- deferred timers: count, total time and the slowest one, by name

To measure a fresh login scan: `/an reset`, wait for it to finish, then `/an perf` and `/an srcstats`.
