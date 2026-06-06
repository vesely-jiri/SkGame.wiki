# Spleef

> **Difficulty:** Beginner | **Players:** 2+ | **Teams:** No (FFA) | **Tags:** `ffa`, `pvp`

Players dig the floor out from under opponents. Fall below the arena's minimum Y → become a spectator. Last player standing wins.

---

## How It Works

1. Players spawn with a shovel and can only break the configured `floor_block` type.
2. A background loop checks every 5 ticks whether any player has fallen below the arena's minimum Y corner.
3. Players who fall are promoted to spectator (not ejected from session).
4. When one player remains, the game ends with reason `"WIN"`. If the last two fall simultaneously, `"TIE"`.

---

## Skript Source (annotated)

```skript
options:
    var_prefix: game::spleef

register minigame with id "spleef":
    name: "&bSpleef"
    description: "&7- Break blocks under opponents to eliminate them"
    author: "SkGame"
    icon: iron shovel
    min players: 2
    tags: ffa, pvp                         # tags are used by /game quickplay for matchmaking filtering
    cancel events: hunger, block-place, item-drop, item-pickup
    values:
        gamemap value "spawnpoints":
            name: "Spawn points"
            type: a location
            plurality: plural
        gamemap value "arena":
            name: "Arena region"
            type: a region
            description: "The arena — players below minimum Y are eliminated"
        gamemap value "floor_block":
            name: "Floor block"
            type: a text
            default: "snow block"
            description: "Block type that makes up the floor (players can only break this)"

on "spleef" game start:
    set {_spawns::*} to gamemap values "spawnpoints" of event-session
    set {_arena} to gamemap value "arena" of event-session
    # Cache arena in session values so Spleef_StartFallCheck doesn't re-read gamemap every tick
    set temporary session value "arena" of event-session to {_arena}
    loop shuffled session players of event-session:
        add 1 to {_n}
        teleport loop-player to {_spawns::%{_n}%}
        set gamemode of loop-player to survival
        give loop-player 1 of iron shovel named "&bSpleef Shovel"
        reset {_n} if {_n} is size of {_spawns::*}
    Spleef_StartFallCheck(event-session)

on "spleef" game stop:
    # Clean up gamemode and inventory for everyone — including spectators watching from above
    loop (session players of event-session) and (session spectators of event-session):
        set gamemode of loop-player to adventure
        clear loop-player's inventory

on break:
    player is playing (minigame with id "spleef")
    set {_floor} to gamemap value "floor_block" of (session of player) ? "snow block"
    # Only allow breaking the designated floor block; all other blocks are protected
    if "%type of event-block%" is not {_floor}:
        cancel event

on drop:
    player is playing (minigame with id "spleef")
    cancel event   # keep shovel in inventory; drop is in cancel events list but this is belt-and-suspenders

local function Spleef_StartFallCheck(session: session):
    set {_arena} to temporary session value "arena" of {_session}
    # minimum corner gives the lowest Y of the arena box — fall below this = eliminated
    set {_minY} to y-coordinate of (minimum corner of region {_arena})
    while (session state of {_session}) is STARTED:
        loop session players of {_session}:
            if (y-coordinate of loop-player) < {_minY}:
                # make spectator instead of kicking — they can watch the rest from above
                make loop-player a spectator in {_session}
                send "&cYou fell out!" to loop-player
                set {_alive::*} to session players of {_session}
                if size of {_alive::*} is 1:
                    set temporary session value "winner" of {_session} to {_alive::1}
                    stop game of {_session} with reason "WIN"
                else if size of {_alive::*} is 0:
                    # Both fell at the same 5-tick window — nobody wins
                    stop game of {_session} with reason "TIE"
        wait 5 ticks
```

---

## Key Concepts Used

- **`minimum corner of region`** — SkGame region expression returning the lower-bound location corner, used here to get the death Y threshold.
- **`make loop-player a spectator in {_session}`** — Skript shorthand for `EffMakeSpectator`; switches the player to spectator role without removing them from the session.
- **Caching gamemap values** — `temporary session value "arena"` is set once at game start rather than re-reading `gamemap value "arena"` on every tick. Avoid repeatedly reading gamemap values inside hot loops.
- **`session players of {_session}`** — returns only `PLAYER` role members; spectators are excluded, so `Spleef_StartFallCheck` naturally ignores already-eliminated players.
- **`tags: ffa, pvp`** — enables this minigame to show up for `/game quickplay ffa` and `/game quickplay pvp` requests.

---

## Customization Tips

- **Multi-layer arena:** Add a second floor block type and let players choose which to break.
- **Add knockback shovels:** Override the damage event and push victims like KOTH does, without cancelling the event to preserve shovel-speed knockback.
- **Respawn on fall:** Instead of `make loop-player a spectator`, teleport them back to a random spawnpoint with a short invulnerability period.
- **Timer:** Add a while-loop that counts down and ends with `"TIE"` if multiple players survive.
