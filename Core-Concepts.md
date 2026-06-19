# Core Concepts

SkGame is built on four domain objects. Understanding them is enough to write any minigame.

---

## MiniGame

A **MiniGame** is a game type definition — it describes what kind of game exists, not a running instance of it. Think of it as a blueprint.

- Identified by a lowercase `id` (e.g. `"bomberman"`).
- Stores display metadata: `name`, `icon`, `description`, `author`, `min_players`, `tags`.
- Declares a **gamemap value schema** — the set of per-map config keys admins must fill (e.g. `"spawn"`, `"arena_radius"`).
- Persisted in `plugins/SkGame/storage/minigames.yml` across restarts.
- Registered at script load time.

```skript
register minigame with id "koth":
    name: "King of the Hill"
    min players: 2
    values:
        gamemap value "hill":
            name: "Hill location"
            type: a location
```

---

## GameMap

A **GameMap** is a physical arena configuration. One map can support multiple minigames.

- Identified by a lowercase `id` (e.g. `"arena1"`).
- Has a **region** (cuboid) defining the play area — used for cleanup, entity filtering, and block operations.
- Stores **gamemap values** — the actual locations/numbers filled by the admin for each assigned minigame.
- Registered and configured via `/game admin` → Create Map.
- **At most one session can claim a map at a time** (enforced by the session manager).
- Persisted in `plugins/SkGame/storage/maps.yml`.

```skript
# Read a gamemap value at runtime
set {_hill} to gamemap value "hill" of event-session

# Check if a map supports a minigame
if {_map} supports {_minigame}:
    broadcast "Map is compatible!"
```

---

## Session

A **Session** is a running game instance. It is created by a player and progresses through a state machine:

```
        create
          │
          ▼
┌─────────────────┐   start game    ┌─────────────────┐
│      LOBBY      │────────────────►│    STARTING     │
│  (stable state) │                 │  (countdown)    │
└─────────────────┘                 └────────┬────────┘
          ▲                                  │ countdown done
          │                                  ▼
          │  game ends             ┌─────────────────┐
          └────────────────────────│     STARTED     │
                                   │  (game running) │
                                   └─────────────────┘
```

- Every member has a **role**:
  - `LOBBY` — in the party, waiting for the game to start
  - `PLAYER` — actively playing (role assigned when game starts)
  - `SPECTATOR` — watching without playing
- Multiple sessions can run simultaneously on the same server.
- Sessions are not persisted — they are lost on server restart.

```skript
on "mygame" lobby enter:
    send "&eWelcome to the lobby! Players: %size of session players of event-session%" to event-player

on "mygame" game start:
    # All LOBBY members become PLAYER automatically
    loop session players of event-session:
        reset loop-player for game

on "mygame" game stop:
    # All PLAYER/SPECTATOR members return to LOBBY
    set {_winners::*} to winners of event-session
    send "&6Winner: %{_winners::1}%" to session members of event-session
    teleport players of event-session to lobby
```

### Key session expressions

| Expression | Returns | Notes |
|-----------|---------|-------|
| `session players of %session%` | Player list | PLAYER-role members only |
| `session members of %session%` | Player list | All roles combined |
| `session spectators of %session%` | Player list | SPECTATOR-role only |
| `state of %session%` | SessionState | LOBBY / STARTING / STARTED |
| `minigame of %session%` | MiniGame | |
| `map of %session%` | GameMap | |
| `host of %session%` | Player | |
| `winners of %session%` | Player list | Set via `session players` changer |

---

## Zone

A **Zone** is a named sub-region of a map's arena, stored as a gamemap value of type `an arena` (or `a zone`). Zones let you define smaller areas within the arena that have gameplay meaning — a hill in KOTH, flag zones in CTF, a safe room.

```skript
register minigame with id "koth":
    values:
        gamemap value "hill_region":
            name: "Hill region"
            type: an arena
            description: "The region that counts as the hill"
```

Check if a player is inside a zone at runtime:
```skript
if event-player is in zone "hill_region" of event-session:
    add 1 to score of event-player
```

The zone condition looks up the gamemap value by key and checks if the player's location is inside it. Logs a warning if the key is not set.

---

## Locale

The **Locale system** lets scripts define per-player messages in multiple languages. Define a `locale "ns":` block at the top level of any `.sk` file:

```skript
locale "koth":
    game.start:
        cs: "&aKing of the Hill začal!"
        en: "&aKing of the Hill started!"
    game.over:
        en: "&7Game over."
```

Send a localized message to players:
```skript
send locale "koth:game.start" to session players of event-session
send actionbar locale "koth:hill.info" to session players of event-session
```

Each player receives the text in their own language (from their Minecraft locale setting). Falls back to `en` if their language is not defined.

Use `locale "x:y" for player` as an expression in format strings:
```skript
loop session players of event-session:
    send "&e%{_winner}% &a%locale ""koth:winner.suffix"" for loop-player%" to loop-player
```

---

## GamePlayer

A **GamePlayer** wraps per-player state inside a session. It is created when a player joins and destroyed when they leave.

- Stores **temporary values** — arbitrary key/value data that lives only for the duration of the session.
- Tracks **score** — automatically reset to 0 at each game start.

```skript
on "mygame" game start:
    loop session players of event-session:
        set player value "kills" of loop-player to 0

on player death:
    set {_session} to session of event-player
    if {_session} is set:
        add 1 to player value "kills" of event-player
        send "&c%event-player% died! Kills: %player value ""kills"" of event-player%" to session members of {_session}
```

Score is a dedicated number tracked per-player. Use `score of %player% in %session%` for competitive scoring, because it auto-resets each round and can trigger `game score change` events.

---

## How they relate

```
MiniGame ──── defines schema for ──── GameMap values
    │                                      │
    │                                      │
    └──── referenced by ──── Session ◄─────┘
                                 │
                                 └──── owns ──── GamePlayer (one per member)
```

A Session holds a reference to both the MiniGame (game logic) and the GameMap (physical arena). GamePlayer is the per-player state inside that session.
