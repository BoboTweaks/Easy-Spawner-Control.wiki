# Spawner Control Settings

Reference guide for `run/serverconfig/easy-spawner-control-world.cfg`. Use it to explain the meaning of every section when documenting the mod on GitHub or walking server owners through setup.

## File location

- **Path:** `serverconfig/easy-spawner-control-world.cfg`
- **Generated:** First server boot. Delete and restart to reset to defaults if needed.
- **Reload behavior:** Automatically reloaded on `/reload` and full restarts because the mod listens for config reload events.

## Editing checklist

1. Stop the server or prepare to run `/reload`.
2. Open the `.cfg` in any text editor; each line already includes inline comments describing defaults.
3. Save, then `/reload` (or restart) so the new numbers load into the runtime config cache.
4. Validate in-game by mining a spawner, opening the menu, or killing mobs depending on the section you changed.

## Default settings at a glance

| Section                 | Key                      | Default         | Summary                                                       |
| ----------------------- | ------------------------ | --------------- | ------------------------------------------------------------- |
| egg_drop_settings       | `eggDrops.enable`        | `true`          | Mob eggs can drop globally.                                   |
| egg_drop_settings       | `eggDrops.defaultChance` | `0.05`          | Fallback chance for mobs not overridden in the mob-eggs file. |
| spawner_mining_rules    | `requireSilkTouch`       | `true`          | Need Silk Touch for intact spawner drops.                     |
| spawner_mining_rules    | `dropMobEgg`             | `true`          | Spawners eject stored eggs when broken.                       |
| fragment_drops          | `fragmentDrops.enable`   | `true`          | Players can earn fragments when intact drops fail.            |
| menu_access             | `menu.requiresKey`       | `true`          | Spawner Key item needed to open the GUI.                      |
| recipes                 | `enableSpawner`          | `true`          | Crafting recipe for spawners is active.                       |
| spawn_delays            | `default`                | `200–800 ticks` | Baseline spawn delay preset.                                  |
| spawn_counts            | `default`                | `4 mobs`        | Vanilla-like spawn count.                                     |
| player_activation_range | `default`                | `16 blocks`     | Standard required distance to keep the spawner active.        |

## Section-by-section breakdown

### `[egg_drop_settings]`

| Key                                | Description                                                          | Notes                                                                      |
| ---------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `eggDrops.enable`                  | Master toggle for mob egg drops.                                     | Disable to ignore per-mob chances entirely.                                |
| `eggDrops.defaultChance`           | Fallback drop chance (0–1) for mobs not listed in the mob-eggs file. | Overrides apply when entries exist in `easy-spawner-control-mob-eggs.cfg`. |
| `eggDrops.whitelist` / `blacklist` | CSV lists of entity IDs.                                             | Blacklist always wins; `whitelistOnly` forces whitelist-only behavior.     |
| `eggDrops.whitelistOnly`           | If `true`, only whitelisted mobs can drop eggs.                      |
| `eggDrops.cooldownTicks`           | Per-player cooldown between egg drops.                               | Prevents players from farming eggs too quickly.                            |

### `[spawner_mining_rules]`

Controls what happens when a player mines a spawner.

| Key                | Description                                                     | Default         |
| ------------------ | --------------------------------------------------------------- | --------------- |
| `requireSilkTouch` | Require Silk Touch for intact block drops.                      | `true`          |
| `dropSpawner`      | Allow intact spawner drops (subject to Silk Touch).             | `true`          |
| `dropMobEgg`       | Decide whether stored eggs pop out when a spawner breaks.       | `true`          |
| `enforceToolTier`  | Enforce pickaxe tier requirement.                               | `false`         |
| `minPickaxeTier`   | Tier needed if enforcement is enabled (0–4 = Wood → Netherite). | `2`             |
| `replaceBlockWith` | Block placed after mining (e.g., air, obsidian).                | `minecraft:air` |
| `awardXp`          | Custom XP reward for breaking a spawner.                        | `15`            |

**Drop outcomes**

| Condition                                | Result                                                                             |
| ---------------------------------------- | ---------------------------------------------------------------------------------- |
| Silk Touch + `dropSpawner = true`        | Spawner block drops intact; fragments skipped.                                     |
| No Silk Touch + `dropSpawner = true`     | No intact drop; rely on fragment settings below.                                   |
| `dropMobEgg = true` & spawner stored egg | Egg item spawns (subject to per-player cooldown).                                  |
| `dropMobEgg = false`                     | Stored egg is destroyed with the block.                                            |
| `replaceBlockWith = minecraft:air`       | Spawner space becomes air after mining. Replace with any block ID to leave rubble. |

### `[fragment_drops]`

Defines fragment fallback behavior when spawners don’t drop as blocks.

| Trigger                                    | Drop outcome                         | Count formula                                        | Notes                                                                     |
| ------------------------------------------ | ------------------------------------ | ---------------------------------------------------- | ------------------------------------------------------------------------- |
| RNG roll succeeds (`chance`)               | Fragments drop.                      | Random value between `minCount` and `maxCount`.      | If `min` > `max`, config auto-clamps them equal.                          |
| RNG roll fails                             | No fragments.                        | `0`                                                  | Consider increasing `chance` to make fragments more common.               |
| Fortune present & `useFortune = true`      | Bonus fragments applied.             | `baseCount + bonusPerLevel` within `min/max` bounds. | Higher Fortune increases the amount but still respects configured limits. |
| Player still on cooldown (`cooldownTicks`) | Drop cancelled even if RNG succeeds. | `0`                                                  | Cooldown is tracked per-player to avoid abuse.                            |
| Fragment system disabled                   | No fragments ever drop.              | `0`                                                  | Toggle `fragmentDrops.enable = true` to re-enable.           

**Fragment drop table**

| Situation                                | Outcome                                                           |
| ---------------------------------------- | ----------------------------------------------------------------- |
| Fragment system enabled and RNG succeeds | Drop between `minCount` and `maxCount` fragments.                 |
| `useFortune = true`                      | Each Fortune level increases the amount within configured bounds. |
| Player still on cooldown                 | Fragment drop denied regardless of RNG result.                    |

### `[menu_access]`

Determines who can open the Spawner Control GUI.

| Key                        | Description                                                | Default |
| -------------------------- | ---------------------------------------------------------- | ------- |
| `menu.requiresKey`         | Require the Spawner Key item to open the menu.             | `true`  |
| `menu.allowOpsBypass`      | Allow server operators to bypass the key requirement.      | `true`  |
| `menu.allowCreativeBypass` | Allow Creative-mode players to bypass the key requirement. | `true`  |
| `menu.cooldownTicks`       | Cooldown before the same player can re-open the menu.      | `20`    |

**Access outcomes**

| Situation                                       | Result                                                |
| ----------------------------------------------- | ----------------------------------------------------- |
| Player holds a Spawner Key and cooldown expired | Menu opens, key durability decreases.                 |
| Player has bypass (OP/Creative)                 | Menu opens without consuming key.                     |
| Player lacks key and bypass                     | Interaction is ignored.                               |
| Cooldown active                                 | Player receives cooldown feedback; menu stays closed. |

### `[spawn_delays]`

These entries define the preset tiers that appear inside the Spawner Control menu. Each tier has a `min` and `max` delay (ticks) that the GUI cycles through.

| Tier      | Use case              | Default min | Default max |
| --------- | --------------------- | ----------- | ----------- |
| `default` | Vanilla-like pacing   | `200`       | `800`       |
| `medium`  | Mildly faster farms   | `120`       | `480`       |
| `high`    | Aggressive farm rates | `40`        | `160`       |
| `extreme` | Near-instant spawns   | `10`        | `40`        |

### `[spawn_counts]`

Maps to the same preset buttons in the menu.

| Tier      | Default count | Suggested use                                       |
| --------- | ------------- | --------------------------------------------------- |
| `default` | `4`           | Standard mob farms.                                 |
| `medium`  | `8`           | Efficient survival grinders.                        |
| `high`    | `12`          | Large farms with good hardware.                     |
| `extreme` | `16`          | Dedicated servers willing to push mob density caps. |

### `[player_activation_range]`

Sets the player-detection radius presets used by the menu. Larger ranges keep spawners active even if players move away.

| Tier      | Range (blocks) | Notes                                     |
| --------- | -------------- | ----------------------------------------- |
| `default` | `16`           | Vanilla distance.                         |
| `medium`  | `32`           | Useful for multi-floor grinders.          |
| `high`    | `64`           | Keeps distant AFK spots active.           |
| `extreme` | `128`          | Only use if server performance allows it. |

## Troubleshooting

- **Changes not applying:** Ensure `/reload` ran successfully—check the server log for `EasySpawnerControl` messages. Mis-typed keys fall back to defaults silently.
- **Spawner menu ignores presets:** Confirm `menu.requiresKey` isn’t blocking you and that you’re holding a Spawner Key if required.
- **Egg drops feel too common:** Lower `defaultChance`, increase `cooldownTicks`, or tighten the whitelist/blacklist.