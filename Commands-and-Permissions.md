# Commands and Permissions

All commands are subcommands of `/pw`, which also answers to `/phantomworlds` and `/worlds`. The subcommands,
their aliases and permissions below are taken from
[`PWCommand.java`](https://github.com/BlockStormHU/mc-phantomworlds-fork/blob/master/src/main/java/me/lokka30/phantomworlds/commands/PWCommand.java).
`<argument>` is required, `[argument]` is optional. Wrong usage prints the expected syntax.

A "managed world" is a world listed under `worlds-to-load` in `data.yml`: one created, copied or imported with
PhantomWorlds. See [Configuration](Configuration#per-world-settings-datayml).

## World management

| Command | Aliases | Permission | What it does |
|---|---|---|---|
| `/pw create <name> <environment> <options...>` | `+`, `new` | `...create` | Creates a new world and makes it managed. See [Creating worlds](#creating-worlds) and [World names](#world-names). |
| `/pw copy <new name> <source world>` | | `...copy` | Saves a **loaded** world and copies its folder (without `uid.dat` and `session.lock`) to a new world, then makes the copy managed and loads it. The copy gets the source's current world properties, game mode, generator and generator settings; its spawn, effects, whitelist and portals are not copied. If anything cannot be copied, the copy is removed again. Tab completion also lists unloaded folders, but those can't be copied. |
| `/pw import <world>` | `im` | `...import` | Adds an already loaded world to `data.yml`, so it becomes managed. |
| `/pw load <world folder>` | | `...load` | Loads a world folder that is not loaded yet. Tab completion lists the world folders it finds. |
| `/pw unload <world>` | `u` | `...unload` | Kicks every player in that world, then unloads and saves it. You can't unload the world you are in. A managed world is loaded again on the next start. |
| `/pw delete <world>` | `-`, `remove`, `del` | `...delete` | Saves and unloads the world, archives it as a zip (when `delete-archive` is on), then deletes its folder and its entry in `data.yml`. If the archive fails, the world is loaded again and kept. You can't delete the world you are in. |
| `/pw backup <world>` | `archive`, `bu` | `...backup` | Zips the world folder to `plugins/PhantomWorlds/backups/<world>/<world>-<timestamp>.zip`. |
| `/pw list` | `l` | `...list` | Lists loaded worlds, world folders that are not loaded, and worlds that only exist as backups. |
| `/pw reload` | `r` | `...reload` | Reloads all configuration files and runs the managed world loading again. |

Notes:

- `delete`: Bukkit refuses to unload a world that still has players in it, so move everyone out first. A world is not
  deleted either when another world is inside its folder, when its folder is a symbolic link, or when `data.yml` cannot
  be saved; the server log says which. Links inside the world are removed, what they point to stays.
- `load`: also loads a world whose `data.yml` entry has `skip-autoload: true`.
- `copy` on older servers (every 1.8, for example): these save in the background and don't tell plugins when they are done (Carbon 1.8
  needs up to half a minute), so the newest blocks may be missing from the copy. The command says so. To be sure, run
  `/save-all` and wait a minute before you copy.

### World names

- A name may contain subfolders (`maps/castle`) and dots (`my.world`), but not `..`, `:` or empty parts.
- Its folder must not exist yet, and must not be inside the folder of another world.
- A part after a dot can't be the name of a setting: `lobby.spawn` would overwrite the spawn of `lobby`.

## Teleporting and spawns

| Command | Aliases | Permission | What it does |
|---|---|---|---|
| `/pw teleport <world> [player]` | `tp` | `...teleport` | Teleports you, or another player, to a world. |
| `/pw spawn [world] [player]` | | `...spawn` | Teleports you, or another player, to the spawn of a world, or of the current one. |
| `/pw setspawn [x] [y] [z] [world] [yaw] [pitch]` | `ss` | `...setspawn` | Sets a world's spawn. Missing values come from your current position. |

- `teleport` sends the player to their last position in that world if the plugin remembers one (positions are kept in
  memory until the world is unloaded or the server restarts), otherwise to the world's spawn point. `spawn` always uses
  the spawn point.
- Sending **another** player needs `phantomworlds.command.phantomworlds.teleport.other`. Without it, the
  command is refused. The console can always target players.
- `setspawn` on a managed world stores the spawn in `data.yml`, with yaw and pitch. On other worlds it sets the
  world's own spawn point. The console has to give the coordinates and the world.
- World arguments also accept the aliases defined in `data.yml` (see [Configuration](Configuration#aliases)).

## Per-world settings

These write to the world's entry in `data.yml`. They only work on managed worlds; for other worlds the command says so,
and you can `/pw import` the world first.

| Command | Aliases | Permission | What it does |
|---|---|---|---|
| `/pw set gamemode <world> <mode>` | `set mode` | `...set.gamemode` | Game mode forced on players in that world. `survival`, `creative`, `adventure`, `spectator` or `0`-`3`. |
| `/pw set effects <world> <effect...>` | `set eff` | `...set.effects` | Potion effects given to players in that world. See [Effects](#effects). |
| `/pw set whitelist <world> <true\|false>` | | `...set.whitelist` | When `true`, only operators and players with `phantomworlds.world.access.<world>` can teleport into the world. |
| `/pw set portal <world> <nether\|end> <target world>` | | `...set.portal` | Nether or end portals used in `<world>` lead to `<target world>`. |
| `/pw set transfer <world> <nether\|end> <host[:port]>` | | `...set.transfer` | Nether or end portals used in `<world>` transfer the player to another server (port defaults to 25565). |
| `/pw set backup <world> <true\|false>` | `set bu` | `...set.backup` | Whether the backup scheduler includes this world. |

- The game mode and effects are applied when a player changes worlds. On join, the settings of the
  `spawning.default-world` world are applied (or of the player's current world if that world doesn't exist). Players
  with `phantomworlds.world.bypass.gamemode` / `phantomworlds.world.bypass.effects` are skipped.
- **Every managed world has a game mode stored**: `create` stores the `gamemode:` option (default `SURVIVAL`), and
  `import` and auto-import store `SURVIVAL`, and `copy` keeps the source's. So players without the bypass permission are put into that
  game mode whenever they enter a managed world.
- `set whitelist` is checked when a player teleports into the world or goes there through a portal.
- `set transfer` uses the server transfer feature added in Minecraft 1.20.5. On older servers the player gets an
  error message instead. The target server must accept transfers.

### Effects

Each effect is written as `effect,duration,amplifier`, for example `/pw set effects spawn minecraft:speed,-1,0`.
Tab completion lists the effect names your server accepts.

- `duration` is in ticks; it defaults to `-1`, which means endless.
- `amplifier` defaults to `1`, which is level II (`0` is level I).
- The command adds or overwrites the listed effects. To remove an effect, delete it from the world's `effects`
  section in `data.yml` and run `/pw reload`.

## Other

| Command | Aliases | Permission | What it does |
|---|---|---|---|
| `/pw info` | `i` | `...info` | Plugin version, authors and supported versions. |
| `/pw compatibility` | | `...compatibility` | Runs the compatibility checker. No checks are implemented in this version, so it always reports no problems. |
| `/pw debug [method]` | | `...debug` | Developer tool. The only method, `dump`, is not finished. |

## Creating worlds

```
/pw create <name> <environment> <option:value> [option:value...]
```

- `<name>` must not be a loaded world or an existing world folder.
- `<environment>`: `NORMAL`, `NETHER` or `THE_END`. `CUSTOM` is also accepted but creates a `NORMAL` world.
- Options are `key:value` pairs. Keys are not case sensitive. Give at least one option (for example
  `type:NORMAL`); running it with none was not tested. True/false values also accept `t`/`f`, `yes`/`no`
  and `y`/`n`.

| Option | Also accepted as | Value | Default |
|---|---|---|---|
| `generateStructures` | `genStructures`, `structures` | true / false | `true` |
| `generator` | `gen` | generator plugin name, e.g. `MyGenerator` or `MyGenerator:id` | none |
| `generatorSettings` | `genSettings` | generator settings string | none |
| `seed` | | a number | random |
| `type` | `worldType` | a world type of your server version, e.g. `NORMAL`, `FLAT`, `LARGE_BIOMES`, `AMPLIFIED` | `NORMAL` |
| `hardcore` | | true / false | `false` |
| `spawnMobs` | `mobs` | true / false | `true` |
| `spawnAnimals` | `animals` | true / false | `true` |
| `keepSpawnInMemory` | `spawnInMemory` | true / false | `false` |
| `allowPvP` | `pvp` | true / false | `true` |
| `difficulty` | `diff` | `PEACEFUL`, `EASY`, `NORMAL`, `HARD` | `NORMAL` |
| `gamemode` | | `SURVIVAL`, `CREATIVE`, `ADVENTURE`, `SPECTATOR` | `SURVIVAL` |

Tab completion also suggests some values that are rejected (such as `gamemode:HARDCORE` or `difficulty:true`); use
the values in the table.

Example:

```
/pw create skyblock NORMAL type:FLAT structures:false mobs:false pvp:false
```

## Permissions

`...` stands for `phantomworlds.command.phantomworlds`. "In `*`" means the node is a child of
`phantomworlds.command.phantomworlds.*` and therefore also of `phantomworlds.*`.

| Permission | Default | In `*` | Gives |
|---|---|---|---|
| `phantomworlds.*` | op | | Everything in `phantomworlds.command.phantomworlds.*` plus `phantomworlds.knows-vanished-users` |
| `phantomworlds.command.phantomworlds.*` | op | | All nodes marked "yes" below |
| `phantomworlds.command.phantomworlds` | op | yes | Declared for `/pw` itself; not checked by any subcommand |
| `...backup` | op | yes | `/pw backup` |
| `...compatibility` | op | yes | `/pw compatibility` |
| `...create` | op | yes | `/pw create` |
| `...debug` | op | yes | `/pw debug` |
| `...import` | op | yes | `/pw import` |
| `...info` | **everyone** | yes | `/pw info` |
| `...list` | op | yes | `/pw list` |
| `...load` | op | yes | `/pw load` |
| `...reload` | op | yes | `/pw reload` |
| `...setspawn` | op | yes | `/pw setspawn` |
| `...set.backup` | op | yes | `/pw set backup` |
| `...set.effects` | op | yes | `/pw set effects` |
| `...set.gamemode` | op | yes | `/pw set gamemode` |
| `...set.portal` | op | yes | `/pw set portal` |
| `...set.whitelist` | op | yes | `/pw set whitelist` |
| `...spawn` | op | yes | `/pw spawn` |
| `...teleport` | **everyone** | yes | `/pw teleport` (yourself) |
| `...unload` | op | yes | `/pw unload` |
| `...teleport.other` | op | yes | Use `teleport` and `spawn` on other players |
| `...copy` | op | yes | `/pw copy` |
| `...delete` | op | yes | `/pw delete` |
| `...set.transfer` | op | yes | `/pw set transfer` |
| `phantomworlds.world.access.<world>` | not declared | no | Teleport into `<world>` when its whitelist is on |
| `phantomworlds.world.bypass.gamemode` | op | no | Not forced into a world's game mode |
| `phantomworlds.world.bypass.effects` | op | no | Not given a world's potion effects |
| `phantomworlds.knows-vanished-users` | op | no (only in `phantomworlds.*`) | Target and tab-complete players you can't see (vanished) |

Things to watch:

- **`/pw teleport` is open to every player by default**, so anyone can teleport to any loaded world. Negate
  `phantomworlds.command.phantomworlds.teleport` in your permission plugin, or use world whitelists, if you don't
  want that.
- The `bypass` nodes are not children of the `*` nodes. Operators have them by default.
