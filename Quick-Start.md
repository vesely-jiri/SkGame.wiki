# Quick Start — Your First Minigame in 10 Minutes

This guide builds a minimal working minigame from scratch. You need SkGame installed, a lobby spawn set (`/skgame setlobby`), and at least one map created via `/game admin`.

---

## Step 1 — Register a minigame

Create a new `.sk` file in `plugins/Skript/scripts/` (e.g. `mygame.sk`). Add a registration block that runs on script load:

```skript
on load:
    register minigame with id "mygame":
        set minigame value "name" of event-minigame to "My Game"
        set minigame value "icon" of event-minigame to a diamond sword
        set minigame value "min_players" of event-minigame to 2
        set gamemap value "spawn" of event-minigame to a custom value:
            set value name to "Spawn location"
            set value type to a location
            set value plurality to singular
```

- The `id` is the internal key used in event patterns — lowercase, no spaces.
- `gamemap value` declares a per-map config key that admins must fill in the GUI.

---

## Step 2 — Register a map and fill gamemap values

In-game as an admin:

1. `/game admin` → **Create Map** → type a map id (e.g. `arena1`)
2. Click the map → **Assign minigame** → select `My Game`
3. Click **Gamemap values** → click `spawn` → use the wand to set a location or type a position
4. The map is now ready.

The map can serve multiple minigames and be shared between sessions (one session per map at a time).

---

## Step 3 — Handle game start

```skript
on "mygame" game start:
    # event-session: the Session that just started
    # event-minigame: the MiniGame
    # event-map: the GameMap

    set {_spawn} to gamemap value "spawn" of event-session
    loop session players of event-session:
        reset loop-player for game
        teleport loop-player to {_spawn}
        send "&aGame started! Good luck." to loop-player
```

`reset %player% for game` clears inventory, potion effects, flight, food, health, and gamemode.

---

## Step 4 — Handle game stop

```skript
on "mygame" game stop:
    # event-string: the stop reason ("admin", "vote", "no-players", etc.)
    loop session players of event-session:
        send "&cGame over!" to loop-player
    teleport players of event-session to lobby
```

`teleport players of %session% to lobby` sends everyone to the configured lobby spawn.

---

## Step 5 — Test it

1. `/game` → **Create session**
2. Select **My Game** and **arena1**
3. Click **Start** (or wait for other players to join and start)
4. You should be teleported to the spawn location and receive the start message.

To stop: `/game` → your session → **Stop game** (or `stop game of {_session}` from Skript).

---

## Full example

```skript
on load:
    register minigame with id "mygame":
        set minigame value "name" of event-minigame to "My Game"
        set minigame value "min_players" of event-minigame to 2
        set gamemap value "spawn" of event-minigame to a custom value:
            set value name to "Spawn location"
            set value type to a location
            set value plurality to singular

on "mygame" game start:
    set {_spawn} to gamemap value "spawn" of event-session
    loop session players of event-session:
        reset loop-player for game
        teleport loop-player to {_spawn}

on "mygame" game stop:
    teleport players of event-session to lobby
```

---

## Next steps

- **[[Core-Concepts]]** — understand Session state, roles, and the full domain model
- **[[API-Reference]]** — every expression, effect, condition, and event
- **[[Bundled-Minigames]]** — study Bomberman or KOTH for real-world patterns
