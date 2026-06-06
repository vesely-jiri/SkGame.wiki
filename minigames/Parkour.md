# Parkour

> **Difficulty:** Beginner | **Players:** 1+ (solo or race) | **Teams:** No | **Tags:** `ffa`, `race`

Players race through ordered checkpoints. First to clear all checkpoints wins. PvP and block manipulation are disabled — pure movement challenge.

---

## How It Works

1. All players start at a single `spawnpoint`.
2. Each player independently progresses through `checkpoints` (a plural location list).
3. A background loop checks every 5 ticks: when a player is within `checkpoint_radius` (3 blocks) of their next target checkpoint, they advance.
4. Reaching the final checkpoint triggers `stop game … with reason "WIN"` immediately.
5. Works as both solo (1 player, personal best time) and race (first to finish wins).

---

## Skript Source (annotated)

```skript
options:
    var_prefix: game::parkour
    checkpoint_radius: 3   # how close a player must be (in blocks) to count a checkpoint

register minigame with id "parkour":
    name: "&bParkour"
    description: "&7- Race through checkpoints to the finish line"
    author: "SkGame"
    icon: light blue stained glass pane
    min players: 1              # allows solo play — most minigames require 2+
    tags: ffa, race
    cancel events: hunger, pvp, item-drop, item-pickup, block-break, block-place
    # pvp in cancel events = all damage between players is cancelled
    # block-break/block-place = arena stays intact throughout the race
    values:
        gamemap value "spawnpoint":
            name: "Spawnpoint"
            type: a location
            description: "Starting location for all players"
        gamemap value "checkpoints":
            name: "Checkpoints"
            type: a location
            plurality: plural           # admin places each checkpoint in order using the wand
            description: "Ordered checkpoint locations players must pass through"

on "parkour" game start:
    set {_spawn} to gamemap value "spawnpoint" of event-session
    set {_checkpoints::*} to gamemap values "checkpoints" of event-session
    if size of {_checkpoints::*} is 0:
        # Graceful abort: game can't run without at least one checkpoint
        stop game of event-session with reason "NO_CHECKPOINTS"
        stop
    loop session players of event-session:
        teleport loop-player to {_spawn}
        set gamemode of loop-player to adventure   # adventure = can't break/place blocks
        # Each player tracks their own progress independently
        set temporary player value "checkpoint" of loop-player to 1
        send "&bParkour started! Reach all &e%size of {_checkpoints::*}%&b checkpoints!" to loop-player
    Parkour_CheckLoop(event-session)

on "parkour" game stop:
    loop (session players of event-session) and (session spectators of event-session):
        set gamemode of loop-player to adventure
    if event-string is "WIN":
        set {_winner} to temporary session value "winner" of event-session
        if {_winner} is set:
            set winners of event-session to {_winner}

local function Parkour_CheckLoop(session: session):
    # Re-read checkpoints from gamemap here — this function runs for the session lifetime
    set {_checkpoints::*} to gamemap values "checkpoints" of {_session}
    set {_total} to size of {_checkpoints::*}
    while (session state of {_session}) is STARTED:
        loop session players of {_session}:
            set {_cur} to (temporary player value "checkpoint" of loop-player) ? 1
            if {_cur} > {_total}:
                stop   # player already finished — skip them
            set {_target} to {_checkpoints::%{_cur}%}
            if {_target} is set:
                if distance between location of loop-player and {_target} < {@checkpoint_radius}:
                    if {_cur} >= {_total}:
                        # Player reached the final checkpoint — they win immediately
                        set temporary session value "winner" of {_session} to loop-player
                        stop game of {_session} with reason "WIN"
                    else:
                        send action bar "&aCheckpoint &e%{_cur}% &a/ &e%{_total}% &apassed!" to loop-player
                        add 1 to {_cur}
                        set temporary player value "checkpoint" of loop-player to {_cur}
        wait 5 ticks
```

---

## Key Concepts Used

- **`min players: 1`** — most minigames require 2. Parkour works solo so this is set to 1.
- **`cancel events: pvp`** — shorthand that cancels all player-vs-player damage events.
- **Per-player progress** — `temporary player value "checkpoint"` stores each player's current checkpoint index independently. This is why multiple players can race without interfering.
- **Graceful abort** — if admin forgot to set checkpoints, `stop game … with reason "NO_CHECKPOINTS"` terminates cleanly rather than running a broken game.
- **`stop` inside loop** — when `session state … is STARTED` evaluates false, the while loop exits naturally. The additional `stop` in the inner if-block breaks out of the player loop for players who already finished (so they don't cause false wins on subsequent ticks).

---

## Customization Tips

- **Time attack (fastest wins):** Instead of ending the game on the first finish, record each player's finish time using `difference between now and {start_time}`, and announce the ranking in `on game stop`.
- **Respawn at last checkpoint:** Handle a custom fall-below-Y or `on death` event — teleport the player back to `{_checkpoints::%{_cur}%}` instead of the starting spawn.
- **Checkpoint markers:** Use particles or beacon beams to visually indicate the next checkpoint. Start a per-player loop that draws particles at `{_checkpoints::%{_cur}%}` every second.
- **Multiple laps:** After reaching checkpoint `{_total}`, increment a `laps` counter instead of stopping, and stop after N laps.
