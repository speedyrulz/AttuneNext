# Installation

## Steps

1. Download the addon (the green **Code → Download ZIP** button on the repository, or a release zip) and unzip it.
2. Copy the folder into your WoW install under `Interface\AddOns\` and make sure it is named exactly **`AttuneNext`**.
   The result must look like:
   ```
   World of Warcraft\Interface\AddOns\AttuneNext\AttuneNext.toc
   ```
   GitHub's zip unpacks to `AttuneNext-main`. Rename it to `AttuneNext`, or WoW won't load it.
3. Start WoW (or type `/reload` if you're already logged in) and tick **AttuneNext** in the AddOns list on the character-select screen.
4. In game, type **`/an`**.

On login you'll see `AttuneNext: v4.1.1 loaded. Type /attunenext or /an to open.` in chat.

## Requirements

- **The Synastria client.** AttuneNext reads Synastria's attunement APIs (`GetItemAttuneProgress`, `CanAttuneItemHelper`, …) and its loot database (`ItemLoc*`). On any other client it prints *"Synastria attunement API not detected"* and does nothing useful.
- **The loot database must be loaded.** It ships with the client. If it's missing you'll see *"Loot database not loaded - item lists will be empty."* See [FAQ and Troubleshooting](FAQ-and-Troubleshooting).
- Nothing else is required. There are no library dependencies. The minimap button is built in.

## Optional companions

| Addon | What it adds |
|---|---|
| **Carbonite** | Preferred waypoint arrow (Carbonite's goto + HUD arrow). |
| **TomTom** | Waypoint arrow if Carbonite isn't installed. |
| **ElvUI / KuiNameplates** | Supported by [nameplate marking](In-Game-Helpers#nameplate-marking). Plates are recognised by structure, not by texture. |

Without an arrow addon, every "arrow" action prints the location and coordinates in chat instead. See [Waypoint Arrows](Waypoint-Arrows).

## First login

The first time you open the window, AttuneNext scans the server's loot database in the background. Lists show **Scanning…** for a second or two. That scan is saved, so later logins open instantly. See [Performance and Caching](Performance-and-Caching).

## Updating

Replace the `AttuneNext` folder with the new one and `/reload`. Your settings, favorites, goals and scanned prices live in `WTF\Account\<account>\SavedVariables\AttuneNext.lua` and carry over. A new addon version rebuilds the saved scan once automatically, so expect one short "Scanning…" pass.

## Uninstalling

Delete `Interface\AddOns\AttuneNext`. To remove all saved data too, delete `WTF\Account\<account>\SavedVariables\AttuneNext.lua` (and the `.bak`).
