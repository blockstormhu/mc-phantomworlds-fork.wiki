# PhantomWorlds

PhantomWorlds is a world manager plugin for Bukkit-based Minecraft servers (Spigot, Paper and their forks). It lets
administrators create, load, unload, import, copy, delete and back up worlds, and teleport players between them,
all through one command: `/pw` (aliases `/phantomworlds` and `/worlds`).

Worlds that are created or imported through PhantomWorlds are "managed": they are stored in `data.yml` and loaded
again on every server start, together with their per-world settings (spawn point, game mode, potion effects,
access whitelist, portal targets, backups).

This is BlockStorm's fork of [TheNewEconomy/PhantomWorlds](https://github.com/TheNewEconomy/PhantomWorlds), the
project started by lokka30 and maintained by creatorfromhell. BlockStorm uses it on the BlockStorm network.

## What this fork changes

- **`master`**: no plugin code changes. It adds GitHub Actions builds for every commit, a release workflow, and
  Dependabot, and it fixes dependency resolution so the project builds again (PlaceholderAPI moved to 2.11.7 from
  its current repository, and a repository that no longer works was removed).
- **Branch `fix/carbon-1.8`** ([PR #2](https://github.com/BlockStormHU/mc-phantomworlds-fork/pull/2)), **not in `master`
  yet**: on 1.8 servers, creating a world (and loading managed worlds at startup) fails with a `NoSuchFieldError`
  because `World.Environment.CUSTOM` does not exist there. The fix compares the environment by name instead.

Apart from that, the plugin behaves like upstream version 2.2.0, and these pages describe that code.

## Pages

- [Installation](Installation): requirements, where to get the jar, building from source
- [Commands and Permissions](Commands-and-Permissions): every `/pw` subcommand and its permission
- [Configuration](Configuration): `settings.yml`, per-world settings in `data.yml`, `messages.yml`
- [Placeholders](Placeholders): PlaceholderAPI placeholders
- [Original README](Original-README): the upstream README, unchanged

Upstream also has its own wiki at <https://github.com/TheNewEconomy/PhantomWorlds/wiki>. Some of it is older than
the current code (for example it does not list `/pw copy` or `/pw set transfer`), so the pages here were checked
against this repository's source.
