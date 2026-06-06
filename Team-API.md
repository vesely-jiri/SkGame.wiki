# Team API

SkGame has a built-in team system that handles team assignment, team scoring, and optional PREPARATION-phase pickers.

---

## 1. Declaring Teams

Teams are declared inside the `register minigame:` block:

```skript
register minigame with id "ctf":
    ...
    teams:
        red:
            name: "Red Team"
            icon: red wool
        blue:
            name: "Blue Team"
            icon: blue wool
    team assignment: auto
```

Each team entry:
- Key (`red`, `blue`, etc.) — internal id, used in `skgame team of player` comparisons
- `name:` — display name shown in GUIs
- `icon:` — item shown in team picker and GUI

---

## 2. Team Assignment Modes

| Mode | Behavior |
|------|----------|
| `auto` | SkGame assigns players to teams evenly on game start |
| `self-select` | Players pick their own team during PREPARATION state |
| `vote` | _(future)_ Players vote for map/team |

```skript
team assignment: auto
```

With `auto`, teams are balanced at the moment `game start` fires. You do not need to assign teams manually.

---

## 3. PREPARATION State

When `team assignment: self-select` (or map voting is enabled), the session enters `PREPARATION` between `LOBBY` and `STARTED`.

During PREPARATION:
- The session GUI shows a team picker (slot 4) and map vote (slot 5)
- Players pick teams; SkGame waits until all have chosen or a timer expires
- After PREPARATION completes → game starts normally

The `PREPARATION` state is visible via `state of %session%` = `PREPARATION`. The event session GUI shows a yellow "Preparing…" indicator (no start button) while in this state.

---

## 4. Reading a Player's Team

```skript
set {_team} to skgame team of event-player
```

Returns a string (e.g. `"red"`, `"blue"`) or `none` if the player has no team.

The `skgame` prefix avoids conflicts with other team addons.

```skript
on "ctf" game start:
    loop session players of event-session:
        set {_team} to skgame team of loop-player
        if {_team} is "red":
            teleport loop-player to (gamemap value "red_spawnpoint" of event-session)
        else if {_team} is "blue":
            teleport loop-player to (gamemap value "blue_spawnpoint" of event-session)
```

---

## 5. Team Score

```skript
# Read
set {_score} to skgame team score of "red" in event-session

# Write
add 1 to skgame team score of "red" in event-session
set skgame team score of "red" in event-session to 0
delete skgame team score of "red" in event-session
```

Team score is **not** auto-reset between rounds — reset it manually in `on game start` or `on game stop`.

See **[[Score-API]]** for full score documentation.

---

## 6. Complete Example — CTF Registration

```skript
register minigame with id "ctf":
    set minigame value "name" of event-minigame to "Capture the Flag"
    set minigame value "min_players" of event-minigame to 4
    teams:
        red:
            name: "Red Team"
            icon: red wool
        blue:
            name: "Blue Team"
            icon: blue wool
    team assignment: auto
    cancel events: hunger, item-drop, item-pickup
    values:
        gamemap value "red_spawnpoint":
            name: "Red spawn"
            type: a location
        gamemap value "blue_spawnpoint":
            name: "Blue spawn"
            type: a location
        gamemap value "score_limit":
            name: "Score limit"
            type: a number
            default: 3

on "ctf" game start:
    loop session players of event-session:
        reset loop-player for game
        set {_team} to skgame team of loop-player
        teleport loop-player to (gamemap value "%{_team}%_spawnpoint" of event-session)

on "ctf" game stop:
    if event-string is "WIN":
        set {_winner} to temporary session value "winning_team" of event-session
        set {_wplayers::*} to (session players of event-session) where [skgame team of input is {_winner}]
        set winners of event-session to {_wplayers::*}
    teleport players of event-session to lobby
```
