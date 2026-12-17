# Run Length and Speed Buff

When AttuneNext [recommends a whole run](Recommendations#whole-run-mode), it can weigh **how long that run takes**, ranking by *expected new attunes per unit of time* instead of per clear. This is **off by default**.

## The setting

**Run length** lives in [Options](Options), in the Interface Options panel, and in `/an timemode <mode>`:

| Mode | `/an timemode` | What it uses |
|---|---|---|
| **Off (ignore run length)** | `off` | Every run counts as the same length. Ranking is purely expected attunes per clear. |
| **Built-in estimates** | `builtin` | Shipped clear-time estimates for all 73 dungeons and raids, per difficulty. Mythic and each raid size have their own time. |
| **Personal times only** | `personal` | Only instances you have a personal time for (see below). Everything else stays neutral (1.00x). |
| **Built-in + personal** | `both` | Built-in estimates, replaced by your personal time wherever one is known. |

`/an timemode` with no argument prints the current mode.

## The scale

Times are expressed against a **1.00x = 15:00** baseline. A 7:30 clear reads as **0.50x**, a 30-minute raid as 2.00x. Recommendations show the factor they used (*0.3x avg run*), or the real time once your Speed Buff there is known (*~4:30 at 50% speed*). Mythic runs with no explicit estimate are taken as 10x their normal time, matching every mythic time in the data.

## Personal times come from your Speed Buff

AttuneNext never times your runs. It reads Synastria's own **Dungeon Challenge** system off your buffs when you're inside an instance:

- **Speed Buff**: the movement speed your account has earned in that instance.
- **Dungeon Challenge**: the time to beat to improve it.

The earned speed is a direct function of how fast your account has cleared the instance. Synastria's thresholds are linear, with 70% as the ceiling. Measured from the server's own numbers for Scholomance: 30% = 7:39, 40% = 5:44, 50% = 3:49. So:

```
clear time ≈ built-in estimate × (1 − P / 70)
```

where *P* is your earned Speed Buff percent. This works even when the challenge itself fails because you out-level the instance: the buff is still there. When no buff is known yet, the Dungeon Challenge target is used as a fallback.

- The buff is read when you **enter** an instance and whenever your auras change. The highest value seen is kept.
- Each difficulty is tracked separately.
- Times are **account-wide** (stored in `AttuneNextDB`).

## Commands

| Command | Does |
|---|---|
| `/an times` (or `/an challenge`) | Lists every instance with a known personal time: estimated clear, factor, and Speed Buff %. |
| `/an times reset` | Clears all recorded Speed Buff and Dungeon Challenge data. It's read again on your next runs. |
| `/an timemode <off\|builtin\|personal\|both>` | Sets the Run length mode. |

`/an ldb` is a diagnostic that dumps the Leaderboards menu's frames and globals. It exists to investigate where challenge times are exposed and isn't needed for normal use.
