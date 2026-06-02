# SkGame Wiki

**SkGame** is a Skript addon for building multi-instance minigame frameworks on Paper 1.21+ servers.  
Game logic lives entirely in `.sk` scripts — SkGame handles sessions, GUIs, player management, and region cleanup.

---

## Where to start

| Goal | Page |
|---|---|
| Learn the API — all Skript syntax SkGame provides | [[API Reference]] |
| See real minigame examples with explanations | [[Bundled Minigames]] |
| Install and configure the plugin | [README](https://github.com/vesely-jiri/SkGame#readme) |
| Report a bug or request a feature | [Issues](https://github.com/vesely-jiri/SkGame/issues) |

---

## Core concepts in 60 seconds

**MiniGame** — a game type definition. Registered once on script load with a unique id and custom gamemap value schema.

**GameMap** — a map that supports one or more minigames. Admins configure it in-game via `/game admin` and fill in the gamemap values (spawn locations, regions, limits).

**Session** — a running game instance. Created by a player, holds lobby members, transitions through states (`LOBBY → STARTING → STARTED → ENDED → LOBBY`). Multiple sessions of the same minigame can run simultaneously.

**GamePlayer** — per-player state inside a session (custom values, score, team).

---

## Quickstart

```skript
on load:
    register minigame with id "my-game":
        set minigame name of event-minigame to "My Game"
        set min players of event-minigame to 2
        set gamemap value "spawnpoints" of event-minigame to a custom value:
            set value name to "Spawn points"
            set value type to a location
            set plurality to plural

on "my-game" game start:
    set {_spawns::*} to gamemap values "spawnpoints" of event-session
    loop session players of event-session:
        teleport loop-player to {_spawns::1}

on "my-game" game stop:
    send "Game over! Reason: %event-string%" to session players of event-session
```

---

## Getting help

- [Skript Discord](https://discord.gg/skript) — `#third-party-addons`
- [GitHub Issues](https://github.com/vesely-jiri/SkGame/issues)
