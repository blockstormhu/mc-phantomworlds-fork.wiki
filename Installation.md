# Installation

## Requirements

| | |
|---|---|
| **Server** | A Bukkit-based server: Spigot, Paper or a fork of them. The plugin reports "1.7.x and newer" as its supported range. |
| **Java** | Java 8 or newer: the plugin and its bundled libraries are Java 8 bytecode (only the Folia-specific classes need Java 17, as Folia itself does). Use the Java version your server software needs; our CI builds with JDK 21. |
| **PlaceholderAPI** | Optional. Only needed for the [placeholders](Placeholders). |

Known limits:

- **1.8 servers:** upstream 2.2.0 fails there on `/pw create` and on the startup load of managed worlds
  (`NoSuchFieldError ... World$Environment ... CUSTOM`). This fork fixes it on `master` and in its releases
  ([PR #2](https://github.com/BlockStormHU/mc-phantomworlds-fork/pull/2)), so use this fork's jar on 1.8.
- **Folia:** `plugin.yml` marks the plugin as Folia-supported and it enables there, but creating or loading a world
  throws `UnsupportedOperationException`, because Folia does not support loading worlds at runtime. See upstream
  issue [#15](https://github.com/TheNewEconomy/PhantomWorlds/issues/15).

World folders: on servers whose version is 26.1 or newer, PhantomWorlds also finds worlds stored as dimensions inside
a level folder (`<level>/dimensions/<namespace>/<name>`), not only top-level world folders. New worlds and copies are
stored there too, with a lower-case folder name.

## Getting the jar

Your options:

1. **This fork's release.** [Releases](https://github.com/BlockStormHU/mc-phantomworlds-fork/releases) have the jar
   (for example `PhantomWorlds-2.2.0-bs.2.jar`: the upstream version plus our build number) and a `SHA256SUMS` file
   next to it. This is the one to use on 1.8 servers.
2. **Build it from source** (below).
3. **CI build artifact.** Every push that changes code runs the
   [Build workflow](https://github.com/BlockStormHU/mc-phantomworlds-fork/actions/workflows/build.yml), which uploads the jar
   as an artifact named `PhantomWorlds-<commit sha>`. Artifacts are kept for 14 days, and downloading them requires a
   GitHub login.
4. **Upstream's jar.** The original project publishes builds on its
   [GitHub releases](https://github.com/TheNewEconomy/PhantomWorlds/releases) (2.2.0 has `PhantomWorlds-2.2.0.jar`)
   and on [SpigotMC](https://www.spigotmc.org/resources/phantomworlds.84099/). These are upstream's builds, without
   this fork's fixes, so on 1.8 servers they cannot create or load worlds.

## Building from source

You need a JDK (the CI uses Temurin 21) and Maven, plus internet access for the dependency repositories.

```bash
git clone https://github.com/BlockStormHU/mc-phantomworlds-fork.git
cd mc-phantomworlds-fork
mvn -B -ntp verify
```

This is the same command the CI runs. The plugin jar is `target/PhantomWorlds-2.2.0.jar`; it already contains the
shaded libraries. Ignore `target/original-PhantomWorlds-2.2.0.jar`, which does not.

## Installing

1. Stop the server.
2. Put the jar into the server's `plugins/` folder. Add PlaceholderAPI too if you want the placeholders.
3. Start the server. PhantomWorlds creates `plugins/PhantomWorlds/` with `settings.yml`, `advancedSettings.yml`,
   `messages.yml`, `data.yml` and a `backups/` folder.
4. Check [Configuration](Configuration) before letting players in. With the shipped `settings.yml`, every player is
   sent to the spawn of the default world (`world`) each time they join (`spawning.respawn-always: true`).
5. Give your staff the permissions they need: see [Commands and Permissions](Commands-and-Permissions).

After editing the configuration files, run `/pw reload` or restart the server.

If your `server.properties` is not in the server's root folder, start the server with
`-DserverProperties=<path>` (for example `-DserverProperties=config/server.properties`). PhantomWorlds reads
`level-name` from it to know which world is the server's main world.

## Data the plugin sends

- **bStats:** the plugin always starts [bStats](https://bstats.org) metrics (plugin id 8916). It follows the global
  bStats setting in `plugins/bStats/config.yml`.
- **Update check:** with `run-update-checker: true` (the default) it makes one request to SpigotMC's version API on
  startup, and gives up after 5 seconds. The request uses resource id 84017, which is MicroLib rather than
  PhantomWorlds, and the shipped `messages.yml` has no `update-checker` text, so in practice nothing is reported. Set it
  to `false` to skip the request.