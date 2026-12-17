# Recommendations

AttuneNext has two recommendation features. They have **separate options** and behave differently on purpose:

| | The AttuneNext button | The Recommended cards |
|---|---|---|
| Where | The painted **AttuneNext** wordmark, top-left of the window | *Recommended Next* on the home screen, *Recommended Here* in the browse side pane |
| Scope | **Global**: picks from everything you still need, wherever you are | **Context sensitive**: follows the screen you're looking at |
| What it recommends | An item, or a whole run if you set a [run mode](#whole-run-mode) | Decided by the screen (see below) |
| Options | Options → *The AttuneNext button* (also in Interface Options) | Options → *On-screen recommendations* |

Both respect every active [filter](Filters-and-Sorting) (scope, faction, forge level, bind, accessories, in bags, stats, class, difficulty, size, …) and share one [ignore list](#the-ignore-list). Picks are computed in the background and cached, so pressing the button is instant. Right after login you may briefly see *"Finding your next attunement - one moment…"*.

## The AttuneNext button

Click the wordmark. With default options it opens the source page of a **random** item from everything you still need. The page shows where it drops, the drop rates, cost, and an **Ignore this item and pick another** row.

### Options
| Option | Effect |
|---|---|
| **Focus the place with the most left** | Aims at the single zone / instance / profession / currency with the most items remaining, so you get the biggest haul in one trip. |
| **Factor in drop rates** | Gives you the *easiest* (highest drop-rate) item instead of a random one, and Ignore steps to the next best. Items with a drop rate are preferred over vendor / quest / crafted items (which have none). If that would leave nothing, it falls back to the full pool instead of dead-ending. |
| **Current level filter** | Only dungeons/raids/zones whose minimum recommended level is at or below yours, and only items you can equip at your level. Built-in level data covers all 74 instances and 72 zones. |
| **Recommend a whole dungeon/raid/zone** | Off / Dungeons only / Raids only / Dungeons & raids / Zones / All. See below. |
| **Reset the ignore list** | Clears every skipped item and run (shows the count). |

### Whole-run mode
Instead of one item, the button points you at the best **run**:

- **Dungeons / raids**: the best instance + difficulty to clear, with the **expected number of new attunes per clear**.
- **Zones**: the best open-world zone to sweep (quests + world drops), with expected new attunes for the sweep.

Chat prints the pick, e.g. *Best run: Utgarde Keep (Heroic) - ~1.8 expected new attunes (12 left, 0.3x avg run)*, and the item list for that run opens with a header row. **Click the header to ignore that run** and get the next best.

#### How runs are scored
- A drop chance is *per kill*. AttuneNext converts it to a **per-clear** chance using built-in spawn counts for ~4,900 loot-bearing creatures: the chance of at least one drop in a full clear is `1 − (1 − p)^n` for a mob spawned *n* times (capped at 60). So 2.5% off 40 trash spawns correctly rates above 20% off a single boss.
- Expected new attunes = the sum of those per-clear chances over everything you still need there.
- Runs are ranked by **expected new attunes per unit of time**, so a 15-minute dungeon can beat a 2-hour raid. Run length comes from the [Run length](Run-Length-and-Speed-Buff) setting. With it Off, every run counts as the same length. A zone sweep counts as one average run.
- Ignored runs, the Difficulty/Size chips and the level filter are all honored.

## The Recommended cards

The cards always draw from **the screen you're looking at**:

| You're on | The card recommends |
|---|---|
| Raid list (or Raids content type) | The best **raid run** |
| Dungeon list (or Dungeons content type) | The best **dungeon run** |
| Zone list (Quests / World Drops) | The best **zone sweep** |
| Home, Browse, an expansion overview | The best of **everything** (falls back to an item when nothing is runnable) |
| A vendor, quest, profession, item list or search | A single **item** from that screen |

Context applies in both directions: a Classic screen never recommends a TBC zone, and a dungeon/raid screen never recommends a zone sweep.

The card shows the pick's icon, name and why (best source, expected attunes, run length). **Show Me** opens it. **Track as a goal** adds it to your [goals](Goals-and-Favorites#goals). While a pick is being computed the card reads *Finding a pick…*.

### Options
The cards have **Focus the place with the most left**, **Factor in drop rates** and **Current level filter** (same meanings as the button's). The cards' level filter is stronger: it filters the **whole window**, so every list, count and card hides content above your level. There's no run-mode option: the screen decides.

## The ignore list

Every recommendation you're shown can be skipped:
- On an item page opened from a recommendation: **Ignore this item and pick another**.
- On a recommended run's item list: click the **header row** to ignore that run.

Ignored items and runs stay skipped for future picks (shared by the button and the cards) until you clear them with **Reset the ignore list** in [Options](Options) or the Interface Options panel. Handy when the "best" pick is a rare spawn or a seasonal boss you'd rather skip.

## Run length tags

When [Run length](Run-Length-and-Speed-Buff) is on, recommendations show the length they used: *0.3x avg run*, or *~4:30 at 50% speed* once your Speed Buff there is known.
