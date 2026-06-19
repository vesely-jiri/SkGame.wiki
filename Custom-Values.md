# Custom Values

SkGame has three distinct value storage systems for different scopes and lifetimes.

---

## 1. Gamemap Values

Admin-configured per-map values. Declared in the minigame registration block; admins fill them via `/game admin` → map → gamemap values GUI.

### Declaration (inside `register minigame:`)

```skript
register minigame with id "mygame":
    ...
    values:
        gamemap value "spawn":
            name: "Spawn location"
            type: a location
            description: "Where players teleport on game start"
        gamemap value "lives":
            name: "Lives per player"
            type: a number
            default: 3
            min: 1
            max: 10
        gamemap value "spawnpoints":
            name: "Spawn points"
            type: a location
            plurality: plural
```

### Supported types

| Type string | Skript type |
|-------------|------------|
| `a text` / `a string` | String |
| `a number` | Number |
| `a location` | Location |
| `an arena` | SkGame Arena (cuboid region) |
| `a zone` | SkGame Arena (alias for `an arena` — used semantically for sub-regions) |
| `a timespan` | Timespan |
| `a boolean` | Boolean |
| `an item` / `an itemstack` | ItemStack |

### Bounds (`min:` / `max:`)

Only for numeric types. Clamped automatically on save.

```skript
gamemap value "lives":
    type: a number
    default: 3
    min: 1
    max: 10
```

### Reading at runtime

```skript
on "mygame" game start:
    set {_spawn} to gamemap value "spawn" of event-session
    set {_lives} to gamemap value "lives" of event-session
    set {_spawns::*} to gamemap values "spawnpoints" of event-session

# Long form (explicit map + minigame)
set {_v} to gamemap value "spawn" of event-map for event-minigame
```

**Scope:** Set once by admin, read-only at runtime. Does not reset between rounds. Persisted in `maps.yml`.

---

## 2. Session Values

Per-session runtime values. No schema needed — just set and get. Survive across rounds within one session lifetime.

```skript
on "mygame" game start:
    set temporary session value "round_start_time" of event-session to now

on "mygame" game stop:
    set {_t} to temporary session value "round_start_time" of event-session
    broadcast "Round lasted: %difference between now and {_t}%"
```

### Patterns

```skript
set [temporary] session value "key" of %session% to %object%
set {_v} to [temporary] session value "key" of %session%
delete [temporary] session value "key" of %session%

# Get all values
set {_vals::*} to all session values of %session%
```

**Scope:** Lives for the duration of the session. **Does not auto-reset between rounds** — scripter is responsible for resetting if needed (typically in `on game stop`). Destroyed when the session is disbanded.

The `temporary` keyword is optional — both forms are equivalent.

---

## 3. Temporary Player Values

Transient per-player state attached to the player inside a session. No schema required.

```skript
on "mygame" game start:
    loop session players of event-session:
        set temporary player value "kills" of loop-player to 0

on player death:
    set {_s} to session of event-player
    if {_s} is set:
        add 1 to temporary player value "kills" of event-player
```

### Patterns

```skript
set [temporary] [player] value "key" of %player% to %object%
set {_v} to [temporary] [player] value "key" of %player%
delete [temporary] [player] value "key" of %player%

# Get all values
set {_vals::*} to all [temporary] [player] values of %player%
```

**Scope:** Lives as long as the player is in a session. Destroyed when the player leaves. **Does not auto-reset between rounds** — reset manually in `on game start`.

---

## 4. Plurality

A gamemap value can be `single` (default) or `plural` (stores a list).

| Plurality | Declaration | Access |
|-----------|-------------|--------|
| `singular` | `plurality: singular` | `gamemap value "key" of session` → single object |
| `plural` | `plurality: plural` | `gamemap values "key" of session` → list |

### Example — plural spawn points

```skript
register minigame with id "ffa":
    values:
        gamemap value "spawnpoints":
            name: "Spawn locations"
            type: a location
            plurality: plural

on "ffa" game start:
    set {_spawns::*} to gamemap values "spawnpoints" of event-session
    set {_i} to 1
    loop session players of event-session:
        reset loop-player for game
        teleport loop-player to {_spawns::%{_i}%}
        add 1 to {_i}
```

---

## Summary

| System | Scope | Auto-reset | Schema required |
|--------|-------|-----------|-----------------|
| Gamemap value | Per-map, per-minigame | Never | Yes (declared in `values:`) |
| Session value | Per-session | No | No |
| Temporary player value | Per-player-in-session | No | No |
