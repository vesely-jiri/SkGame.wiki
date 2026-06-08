# Bundled Minigames

SkGame ships six complete minigames as reference implementations. Each one demonstrates a different set of API patterns and can be used as a starting point for your own scripts.

Scripts are installed automatically to `plugins/Skript/scripts/skgame/minigames/` on first server start.

---

## Minigames

| Minigame | Players | Type | Key patterns |
|----------|---------|------|--------------|
| **[[minigames/King-of-the-Hill\|King of the Hill]]** | 2+ | FFA | Region scoring, action bar, knockback combat |
| **[[minigames/Spleef\|Spleef]]** | 2+ | FFA | Block destruction, fall elimination, spectator promotion |
| **[[minigames/Bomberman\|Bomberman]]** | 2+ | FFA | TNT pickups, elimination/deathmatch modes, entity metadata |
| **[[minigames/CTF\|Capture the Flag]]** | 4+ | Teams | Team assignment, flag mechanics, entity tracking |
| **[[minigames/Volleyball\|Volleyball]]** | 2+ | Teams | Custom entity as game ball, per-team scores |
| **[[minigames/Parkour\|Parkour]]** | 1+ | Race | Checkpoint tracking, per-player state, finish detection |

---

## Common patterns

All bundled minigames use the same core patterns:

```skript
# Declarative registration — no on load: wrapper needed
register minigame with id "mygame":
    name: "My Game"
    min players: 2
    values:
        gamemap value "spawn":
            type: a location

# Safe gamemap value read with fallback
set {_limit} to (gamemap value "points_limit" of event-session) ? 30

# Cache gamemap values as temp session values for fast in-game access
set temporary session value "spawn" of event-session to gamemap value "spawn" of event-session

# Self-terminating background loop
local function MyGame_Tick(session: session):
    while (session state of {_session}) is STARTED:
        # ... game logic ...
        wait 1 second

# Structured stop reasons parsed in on game stop
stop game of {_session} with reason "WIN;teamId"
```

See each individual page for the full annotated source.
