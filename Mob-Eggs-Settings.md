# Mob Eggs Settings

Guide for editing `easy-spawner-control-mob-eggs.cfg`, which controls spawn-egg drops per entity. Use this whenever you need finer control than the global `defaultChance` in the world config.

## File location

- **Path:** `serverconfig/easy-spawner-control-mob-eggs.cfg`
- **Generated:** Automatically on first server start. If it’s missing, delete the file (or the entire `serverconfig` folder) and restart to regenerate fresh defaults.

## How it’s loaded

- The file is read during server startup and again whenever `/reload` runs because `EasySpawnerControlConfig.load` is registered to both `SERVER_STARTED` and `END_DATA_PACK_RELOAD`.
- Parsed values end up inside `EasySpawnerControlConfig.Values.mobEggChances`, which the death-event hook checks before spawning egg drops.

## Format overview

```ini
[mob_egg_chances]
"namespace:entity_id" = 0.05  # chance between 0.0 and 1.0
```

- Quotes around the entity ID are optional but recommended to avoid typos.
- Lines beginning with `#` are comments. Blank lines are ignored.
- Any mob not listed falls back to the world config’s `eggDrops.defaultChance`.

## Editing steps

1. Stop the server or run `/reload` after you finish editing so the file is re-read.
2. Adjust the numeric value for each mob. Use `0.0` to fully disable that mob’s egg.
3. Save the file with UTF-8 encoding (default in most editors) so characters remain intact.
4. Run `/reload` (or restart) to apply changes live.

> **Safety reminder:** The dragon and Wither are already set to `0.0` by default. Only raise them if you want players to access those eggs, and consider also tweaking the main whitelist/blacklist to match.

## Common scenarios

| Scenario                     | What to edit                                                                               |
| ---------------------------- | ------------------------------------------------------------------------------------------ |
| Make chickens guaranteed     | Set `"minecraft:chicken" = 1.0`                                                            |
| Disable Wither skeleton eggs | Either keep the entry at `0.0` or remove it and rely on the blacklist in the world config. |
| Custom mob from another mod  | Add a new line inside `[mob_egg_chances]` using the mod’s entity ID.                       |

## Interaction with world config

- `eggDrops.enable` must remain `true` inside `easy-spawner-control-world.cfg`; otherwise, this file is ignored entirely
- Per-mob entries override `defaultChance`, but whitelist/blacklist rules still apply. If `whitelistOnly = true`, only mobs listed there drop eggs regardless of this file.
