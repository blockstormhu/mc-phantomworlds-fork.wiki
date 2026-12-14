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

This fork modifies the original project. Both changes are on `master` (2026-11-19) and in every release since
[`v2.2.0-bs.1`](https://github.com/BlockStormHU/mc-phantomworlds-fork/releases/tag/v2.2.0-bs.1):

- **Plugin code**: on 1.8 servers, creating a world (and loading managed worlds at startup) failed with a
  `NoSuchFieldError`, because `World.Environment.CUSTOM` does not exist there. The fork compares the environment by
  name instead ([PR #2](https://github.com/BlockStormHU/mc-phantomworlds-fork/pull/2)).
- **Build**: GitHub Actions builds for every commit, a release workflow, and Dependabot, plus a fix for dependency
  resolution so the project builds again (PlaceholderAPI moved to 2.11.7 from its current repository, and a
  repository that no longer works was removed) ([PR #1](https://github.com/BlockStormHU/mc-phantomworlds-fork/pull/1)).

The full difference from upstream:
[TheNewEconomy/PhantomWorlds `master` compared with this fork](https://github.com/TheNewEconomy/PhantomWorlds/compare/master...BlockStormHU:mc-phantomworlds-fork:master).

Apart from the 1.8 fix, the plugin behaves like upstream version 2.2.0, and these pages describe that code.

## Pages

- [Installation](Installation): requirements, where to get the jar, building from source
- [Commands and Permissions](Commands-and-Permissions): every `/pw` subcommand and its permission
- [Configuration](Configuration): `settings.yml`, per-world settings in `data.yml`, `messages.yml`
- [Placeholders](Placeholders): PlaceholderAPI placeholders
- [Original README](Original-README): the upstream README, unchanged

Upstream also has its own wiki at <https://github.com/TheNewEconomy/PhantomWorlds/wiki>. Some of it is older than
the current code (for example it does not list `/pw copy` or `/pw set transfer`), so the pages here were checked
against this repository's source.
