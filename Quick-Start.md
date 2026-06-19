# Quick Start — Your First Minigame in 10 Minutes

This guide builds a minimal working minigame from scratch. You need SkGame installed, a lobby spawn set (see **[[Admin-Setup]]**), and at least one map created via `/game admin`.

---

## Step 1 — Register a minigame

Create a new `.sk` file in `plugins/Skript/scripts/` (e.g. `mygame.sk`). Add a top-level registration block:

```skript
locale "mygame":
    start:
        en: "&aGame started! Good luck."

register minigame with id "mygame":
    name: "My Game"
    icon: diamond sword
    min players: 2
    time: 6000
    weather: "clear"
    values:
        gamemap value "spawnpoints":
            name: "Spawn locations"
            type: a location
            plurality: plural
            description: "Where players teleport on game start"
```

- The `id` is the internal key used in event patterns — lowercase, no spaces.
- `locale "mygame":` defines player-visible strings in multiple languages at the top level (no `on load:` wrapper).
- `values:` declares per-map config keys that admins fill in the GUI.
- `time:` and `weather:` are optional — applied automatically when the game starts.
- The registration block is a top-level structure — no `on load:` wrapper needed.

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

    set {_spawns::*} to gamemap values "spawnpoints" of event-session
    spread shuffled (session players of event-session) across shuffled {_spawns::*}
    loop session players of event-session:
        reset loop-player for game
    send locale "mygame:start" to session players of event-session
```

`reset %player% for game` clears inventory, potion effects, flight, food, health, and gamemode.

`spread %players% across %locations%` teleports each player to a spawn point. Distributes in order and wraps around if there are more players than spawns.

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
locale "mygame":
    start:
        en: "&aGame started! Good luck."
    over:
        en: "&cGame over!"

register minigame with id "mygame":
    name: "My Game"
    min players: 2
    time: 6000
    weather: "clear"
    cancel events: hunger, item-drop
    values:
        gamemap value "spawnpoints":
            name: "Spawn locations"
            type: a location
            plurality: plural

on "mygame" game start:
    set {_spawns::*} to gamemap values "spawnpoints" of event-session
    spread shuffled (session players of event-session) across shuffled {_spawns::*}
    loop session players of event-session:
        reset loop-player for game
    send locale "mygame:start" to session players of event-session

on "mygame" game stop:
    send locale "mygame:over" to session members of event-session
    teleport players of event-session to lobby
```

---

## Next steps

- **[[Core-Concepts]]** — understand Session state, roles, and the full domain model
- **[[API-Reference]]** — every expression, effect, condition, and event
- **[[Bundled-Minigames]]** — study Bomberman or KOTH for real-world patterns
- **[[Admin-Setup]]** — full admin guide for map setup and server configuration
