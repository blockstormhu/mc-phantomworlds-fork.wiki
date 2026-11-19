# Placeholders

When [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) is installed, PhantomWorlds registers
its own expansion with the identifier `pworlds`. No eCloud download is needed. If PlaceholderAPI is enabled after
PhantomWorlds, the expansion is registered as soon as PlaceholderAPI enables.

All placeholders describe the world the player is currently in, so they need a player.

| Placeholder | Returns | Example |
|---|---|---|
| `%pworlds_name%` | The world's name | `world_nether` |
| `%pworlds_environment%` | The world's environment | `NORMAL`, `NETHER`, `THE_END` |
| `%pworlds_time%` | The world's time in ticks (0-23999) | `13250` |
| `%pworlds_period%` | A name for the time of day | see below |

`%pworlds_period%` uses these ranges of the world time:

| Ticks | Value |
|---|---|
| 1000 - 5999 | `day` |
| 6000 - 11999 | `noon` |
| 12000 - 12999 | `sunset` |
| 13000 - 17999 | `night` |
| 18000 - 22999 | `midnight` |
| 23000 - 999 | `sunrise` |

Source: [`PAPIHook.java`](https://github.com/BlockStormHU/mc-phantomworlds-fork/blob/master/src/main/java/me/lokka30/phantomworlds/misc/PAPIHook.java).
