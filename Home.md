# Easy Spawner Control Wiki

Central hub for every setting the mod exposes. Use this page as the starting point before you dive into the specific configuration guides below.

## Where configs live

| File                                                 | Purpose                                                                                                           | When it loads                                                                                                                                                                                                                                               |
| ---------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `run/serverconfig/easy-spawner-control-world.cfg`    | Primary server config that defines menu access, mining rules, recipes, spawn speeds/counts, and global egg rules. | Generated on first launch and reloaded on `/reload` or full server restart thanks to the server lifecycle hooks in the mod entry point. |
| `run/serverconfig/easy-spawner-control-mob-eggs.cfg` | Per-entity mob egg drop chances that override the global defaults.                                                | Generated alongside the world config and read whenever configs reload.                                                  |

> **Tip:** Both files are hot-reloaded by `/reload` because the mod listens to `END_DATA_PACK_RELOAD`, so you do not need to reboot the JVM after every tweak.

## Quick links

1. [Spawner Control Settings](https://github.com/BoboTweaks/Easy-Spawner-Control/wiki/Spawner-Control-Settings) — breakdown of every section inside `easy-spawner-control-world.cfg`, including recommended workflows for survival servers.
2. [Mob Eggs Settings](https://github.com/BoboTweaks/Easy-Spawner-Control/wiki/Mob-Eggs-Settings) — explains how to safely edit `easy-spawner-control-mob-eggs.cfg`, whitelist/blacklist mobs, and tune drop rates.

## Editing workflow

1. Make sure the server created both files (start it once if not).
2. Open the relevant `.cfg` in any text editor; each entry already includes inline comments describing defaults.
3. Save your changes and run `/reload`, or restart the server if you modified other datapacks simultaneously.
4. Test the behavior in-game (mine a spawner, kill a mob, or open the Spawner Control menu) to confirm the change stuck. Gameplay systems read from `EasySpawnerControlConfig.Values`, so the new values apply immediately after reload.

If you maintain public documentation (GitHub wiki, Modrinth, CurseForge), copy snippets directly from these guides to keep every channel consistent.
