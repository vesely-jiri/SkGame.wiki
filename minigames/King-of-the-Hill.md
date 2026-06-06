# King of the Hill

> **Difficulty:** Beginner | **Players:** 2+ | **Teams:** No (FFA)

Players compete to stand inside a hill region and accumulate score. The first player to reach the points limit wins. No lethal damage — all hits apply knockback only.

---

## How It Works

1. Players spawn at their assigned spawnpoints.
2. A background loop ticks every second: if exactly one player (non-spectator) is inside the `hill_region`, they gain 1 point.
3. Score is tracked per-player in session values. When a player hits `points_limit`, the game stops with reason `"WIN"`.
4. Combat is knockback-only — the stick increases knockback speed, and sprinting adds further.

---

## Skript Source (annotated)

```skript
options:
    var_prefix: game::koth   # prefix for all persistent vars used by this script

#------------------------------------------------------------------------------

register minigame with id "koth":
    name: "King of the Hill"
    icon: red banner
    author: "JuraJ_Player"
    min players: 2
    cancel events: hunger, item-drop, item-pickup  # suppress irrelevant Minecraft events inside this game
    values:
        gamemap value "spawnpoints":
            name: "Spawn points"
            type: a location
            plurality: plural                        # plural = list; read with `gamemap values "..."` (note the "s")
            description: "Spawn locations for players at game start"
        gamemap value "hill_region":
            name: "Hill region"
            type: a region                           # SkGame region — admin draws with wand in /game admin
            description: "The region that counts as the hill"
        gamemap value "points_limit":
            name: "Points limit"
            type: a number
            default: 30
            description: "Score a player needs to reach to win"

on "koth" game start:
    # Read admin-configured values for this session's map
    set {_spawnpoints::*} to gamemap values "spawnpoints" of event-session
    set {_region} to gamemap value "hill_region" of event-session
    set {_limit} to (gamemap value "points_limit" of event-session) ? 30  # ? = default if value not set

    # shuffled = randomise spawn order so same players don't get same spots every round
    loop shuffled session players of event-session:
        add 1 to {_n}
        teleport loop-player to {_spawnpoints::%{_n}%}
        set slot 0 of loop-player to stick                   # combat tool — handled in the damage event below
        reset {_n} if {_n} is size of {_spawnpoints::*}     # wrap around if more players than spawnpoints

    # Launch both background loops as concurrent "threads" (Skript while-loops)
    Koth_StartHillTicking(event-session, {_region}, {_limit})
    Koth_StartShowPoints(event-session)

on "koth" game stop:
    if event-string is "WIN":
        # Retrieve winner stored by Koth_StartHillTicking and declare them
        set {_winner} to temporary session value "winner" of event-session
        set winners of event-session to {_winner}

#------------------------------------------------------------------------------

# Shows each player their own score as an action bar every second
local function Koth_StartShowPoints(session: session):
    while (session state of {_session}) is STARTED:
        loop session players of {_session}:
            set {_s} to (temporary session value "players::%loop-value%::score" of {_session}) ? 0
            send action bar "&7Points: %{_s}%" to loop-player
        wait 1 second

# Core game logic — runs every second while game is active
local function Koth_StartHillTicking(session: session, region: region, limit: number):
    while (session state of {_session}) is STARTED:
        # Only players in non-spectator gamemode count; spectators watching from the hill are excluded
        set {_p::*} to (players in {_region}) where [(gamemode of input) is not spectator]
        if size of {_p::*} is 1:   # contested hill (2+ players) gives nobody points
            set {_s} to (temporary session value "players::%{_p::1}%::score" of {_session}) ? 0
            set {_new} to {_s} + 1
            set temporary session value "players::%{_p::1}%::score" of {_session} to {_new}
            if {_new} >= {_limit}:
                # Stash winner before stopping so game stop handler can read it
                set temporary session value "winner" of {_session} to {_p::1}
                stop game of {_session} with reason "WIN"
        wait 1 second

#------------------------------------------------------------------------------

# Combat is purely knockback — no hearts lost
on damage of player:
    victim is playing (minigame with id "koth")
    cancel event                          # suppress all actual damage
    attacker is a player
    set {_sp} to 1
    if tool of attacker is stick:
        add 0.5 to {_sp}                  # stick bonus
    if attacker is sprinting:
        add 0.5 to {_sp}                  # sprint bonus
    push victim (vector from attacker to victim) with speed {_sp}
    push victim up with speed 0.5        # add vertical component so victim can't just ground-hug

on drop:
    player is playing (minigame with id "koth")
    cancel event                         # stick must stay in inventory
```

---

## Key Concepts Used

- **Plural gamemap values** — `gamemap values "spawnpoints"` (with `s`) returns a list; needed for round-robin spawning.
- **Temporary session values** — per-session, per-player score stored as `"players::<player>::score"`. Not auto-reset between rounds — would need manual reset in `on game stop` for multi-round play.
- **While-loop background tasks** — two concurrent loops (`Koth_StartHillTicking` + `Koth_StartShowPoints`) both check `session state … is STARTED` as their exit condition. When `stop game` fires, state changes and both loops terminate naturally.
- **`(players in {_region})`** — SkGame region expression returns players inside the region.
- **`? default`** — Skript's null-coalescing operator used to fall back to hardcoded values if the admin left a gamemap value unset.

---

## Customization Tips

- **Change points to win:** Increase `points_limit` default in the gamemap value declaration, or let admin set it per-map via `/game admin`.
- **Add teams:** Declare `teams: red: / blue:` in `register minigame:`, check `skgame team of loop-player` in game start to use team-specific spawnpoints. Use `team score of "red" in session` instead of player score.
- **Contested hill gives partial points:** Change the `if size of {_p::*} is 1` condition to award fractional points to both players.
- **Add a timer:** Create another while-loop function similar to `Bomberman_StartTimer` that calls `stop game … with reason "TIMEOUT"` after a configured duration.
