# Configuration

PhantomWorlds keeps its files in `plugins/PhantomWorlds/`:

| File | Purpose |
|---|---|
| `settings.yml` | Main settings: spawns, auto-import, deletion, backups |
| `data.yml` | The managed worlds and their per-world settings. Mostly written by commands. |
| `messages.yml` | All chat messages |
| `advancedSettings.yml` | Holds only its file version; there is nothing to change |
| `backups/` | Zips made by `/pw backup` and the backup scheduler |
| `archives/` | Zips made by `/pw delete` before a world is removed |

After editing a file, run `/pw reload` (it reloads all files and runs the managed world loading again). The backup
scheduler is only started when the plugin enables, so changes to `backup-scheduler` and `backup-delay` need a
server restart.

Every file ends with an `advanced.file-version` key that the plugin uses for upgrades. Don't change it.

## settings.yml

The defaults below are the values in the shipped
[`settings.yml`](https://github.com/BlockStormHU/mc-phantomworlds-fork/blob/master/src/main/resources/settings.yml). The
descriptions follow what the code does, which in a few places differs from the comments in the file.

| Key | Default | What it does |
|---|---|---|
| `run-update-checker` | `true` | Makes a version request to SpigotMC on startup. See [Installation](Installation#data-the-plugin-sends). |
| `spawning.default-world` | `world` | The world used by the join and respawn options below. |
| `spawning.default-first` | `true` | Players joining for the first time are sent to the spawn of `default-world`. |
| `spawning.respawn-always` | `true` | **Every** player is sent to the spawn of `default-world` every time they join. Set it to `false` if players should log in where they left. |
| `spawning.respawn-world` | `true` | When a player respawns without a bed, they are placed at the PhantomWorlds spawn (set with `/pw setspawn`) of the world they respawn in. When `false`, PhantomWorlds does not touch respawns at all. |
| `spawning.respawn-default-world` | `false` | Only works together with `respawn-world: true`. When `true`, players always respawn at the spawn of `default-world`, **even if they have a bed**. |
| `spawning.change` | `false` | When `true`, a player who arrives in a world that has a PhantomWorlds spawn is moved to that spawn. |
| `import-auto` | `true` | When PhantomWorlds loads a world that is not in `data.yml` yet (for example with `/pw load`), it adds it, so the world becomes managed. |
| `delete-archive` | `true` | `/pw delete` first zips the world to `archives/<world>/<world>-<timestamp>.zip`. |
| `backup-scheduler` | `false` | Turns on automatic backups of managed worlds. |
| `backup-delay` | `600` | Seconds between automatic backups. The first one runs one interval after startup. |
| `regenerate-missing-worlds` | `false` | When a managed world's folder is missing at startup, generate a new world from its `data.yml` settings. When `false`, the world is removed from `data.yml` instead. |

The "spawn" of a world is the spawn stored by `/pw setspawn` for managed worlds, or the world's own spawn point
otherwise.

About backups:

- The scheduler backs up every loaded, managed world whose `backup` is not `false` (see `/pw set backup`). Unmanaged
  worlds are never included.
- Backups are zips in `backups/<world>/`. Old backups are not deleted automatically, so keep an eye on disk space.
- The world is not saved before it is zipped, so the last few minutes of changes may be missing from a backup.

## Per-world settings (data.yml)

Each managed world has an entry under `worlds-to-load`. On every start (and on `/pw reload`) PhantomWorlds loads
these worlds. The server's main world and its nether and end (from `level-name` in `server.properties`) are
skipped, because the server loads them itself.

Example of an entry after `/pw create skyblock NORMAL type:FLAT structures:false mobs:false pvp:false`, `/pw setspawn`
and a few `set` commands (keys without a value, such as `seed` when none was given, are left out):

```yaml
worlds-to-load:
  skyblock:
    environment: NORMAL
    generateStructures: false
    hardcore: false
    worldType: FLAT
    spawnMobs: false
    spawnAnimals: true
    keepSpawnInMemory: false
    allowPvP: false
    difficulty: NORMAL
    gameMode: SURVIVAL
    spawn:
      x: 0.5
      y: 65.0
      z: 0.5
      yaw: 0.0
      pitch: 0.0
    effects:
      'minecraft:night_vision':
        duration: -1
        amplifier: 0
    whitelist: true
    nether: skyblock_nether
    backup: true
```

| Key | Set by | Meaning |
|---|---|---|
| `environment`, `generateStructures`, `generator`, `generatorSettings`, `hardcore`, `seed`, `worldType` | `create`, `import`, `copy` | Used when the world is loaded or regenerated |
| `spawnMobs`, `spawnAnimals`, `keepSpawnInMemory`, `allowPvP`, `difficulty` | `create`, `import`, `copy` | Applied to the world each time PhantomWorlds loads it |
| `gameMode` | `create`, `copy` (`SURVIVAL` from `import`), `set gamemode` | Game mode forced on players in the world |
| `spawn.x/y/z/yaw/pitch` | `setspawn` | The world's PhantomWorlds spawn |
| `effects.<effect>.duration/amplifier` | `set effects` | Potion effects for players in the world |
| `whitelist` | `set whitelist` | Only ops and holders of `phantomworlds.world.access.<world>` can teleport in |
| `nether`, `end` | `set portal` | World that nether / end portals in this world lead to |
| `nethertransfer`, `endtransfer` | `set transfer` | `host:port` that nether / end portals in this world transfer players to |
| `backup` | `set backup` | `false` excludes the world from scheduled backups |
| `skip-autoload` | hand edit | `true` stops PhantomWorlds from loading the world at startup; `/pw load` still loads it |
| `alias` | hand edit | Alternative names for the world in commands, see below |

If `data.yml` has a mistake in it, PhantomWorlds loads no worlds from it at startup and never writes to it. The server log
names the line; fix it and run `/pw reload`.

To remove a world from PhantomWorlds without deleting it, stop the server and delete its entry from `data.yml`.

### Aliases

Aliases are the keys of an `alias` section. The values are not used:

```yaml
worlds-to-load:
  skyblock:
    alias:
      sb: true
      island: true
```

After that, `/pw tp sb` works like `/pw tp skyblock`. Aliases are registered when PhantomWorlds loads the world.

## messages.yml

Every message the plugin sends is in
[`messages.yml`](https://github.com/BlockStormHU/mc-phantomworlds-fork/blob/master/src/main/resources/messages.yml). Colour
codes use `&`.

- `common.prefix` is inserted wherever a message contains `%prefix%`.
- `common.list-delimiter` separates items in lists.
- `common.denied` is shown when a world whitelist blocks a teleport.
- `command.phantomworlds.subcommands.<subcommand>` holds the usage, success and error messages of each subcommand,
  with placeholders such as `%world%`, `%player%` and `%label%`.

Messages that are built into the code, such as the "Invalid usage of command!" lines, can't be changed here.
