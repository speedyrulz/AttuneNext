# FAQ and Troubleshooting

## Setup

**AttuneNext doesn't show up in my AddOns list.**
The folder must be `Interface\AddOns\AttuneNext\` with `AttuneNext.toc` directly inside it. GitHub zips unpack to `AttuneNext-main`. Rename it. See [Installation](Installation).

**Chat says "Synastria attunement API not detected".**
You're not on the Synastria client. AttuneNext only works there.

**Lists are empty and it says the loot DB isn't loaded.**
AttuneNext needs Synastria's loot database, which loads with the client. If it was deleted or failed to load, item lists can't be built. Try `/reload`; if it persists, the server data files may need reinstalling.

## Numbers

**Numbers differ between characters.**
Expected in **Character** scope: a lower-level or different-class character can attune fewer items. Switch the scope chip to **Account** for the account-wide picture.

**A category never reaches 100%.**
Check the [Forge Level](Filters-and-Sorting#forge-level) chip. With Titanforged or higher, attuned items still count as left until they're forged. Quest rewards can't be forged and count as done once attuned.

**An item I know exists isn't listed.**
Probably a filter: Faction, Bind, Accessories, Zone-exclusive, In bags, Stats, Class, Difficulty, My quests, or the Current level filter. [Search](Search) for it with **Filters: Off**. If it shows up then, a filter is hiding it. Bind type, accessory type and stats need the item cached by the client; a [Rescan](Performance-and-Caching#rescanning) re-checks.

**A dungeon or raid shows no items.**
Difficulty data varies. If you're standing inside it, *Match my instance difficulty* is showing only your current difficulty. Otherwise run `/an src <itemId>` on a drop you know comes from there and check what zone/difficulty it reports.

**Quests, World Drops and Vendors show 0 on my non-English client.**
Fixed in v3.4.7. Update the addon.

## Memory and crashes

**WoW crashed at login with "Not enough memory resources".**
Fixed in v3.6.2, and the v4.0.0 scan uses far less memory again. Update the addon.

**Memory use is high with AttuneNext-Simple also installed.**
Running both scans the loot database twice. They work side by side, but if you only use one, disable the other.

**Login feels slow.**
Update to v4.0.0 or later, which rebuilt the scan. If it's still slow, run `/an reset`, wait for the scan to finish, then `/an perf` and `/an srcstats`, and include their output in an issue.

## Recommendations

**The AttuneNext button keeps picking something I don't want (a rare, a seasonal boss).**
Use **Ignore this item and pick another** on its page. Clear the list later with **Reset the ignore list** in [Options](Options).

**The button ignores the screen I'm on.**
That's by design: the button is **global**. The *Recommended Here* card is the context-sensitive one. See [Recommendations](Recommendations).

**It says "Finding your next attunement - one moment…".**
The background scan or pick is still running, usually only right after login. Click again in a moment.

## Arrows

**Clicking a quest or vendor gives no arrow.**
Install **Carbonite** or **TomTom**. Without one, the location is printed in chat. Some quests start from a dropped item (those arrow to the dropper, if mapped), and a few vendors are event-only with no fixed location; chat says so.

**A quest arrow stops early in a chain.**
The quest chain data (from Questie) occasionally misses a cross-zone link. Report the quest name/ID and it can be patched.

## Nameplates

**Vendors never glow.**
Friendly nameplates must be on (**Shift-V**), and vendors light up only after you've moused over, targeted or opened them once. `/an plates why` with the vendor targeted tells you which step fails.

**Nothing glows at all.**
Check *Mark nameplates* isn't Off (`/an plates` cycles it), that nameplates are shown (**V**), and run `/an plates report`.

## Reporting a data problem

Open an issue on the [GitHub repository](https://github.com/speedyrulz/AttuneNext/issues) with:
1. The item, quest or vendor name and ID.
2. The output of `/an src <itemId>` for items.
3. What you expected vs. what you saw, and your scope/filter chips.
4. Your addon version (shown in Interface Options and the login message).

Lua errors: turn on `/an debug`, reproduce, and include the error text.
