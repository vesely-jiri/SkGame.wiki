# Score API

SkGame provides two dedicated score systems: per-player score and per-team score.

---

## 1. Player Score

Per-player numeric score inside a session. **Auto-resets to 0 at every game start** (when session transitions STARTING → STARTED). You do not need to reset it manually.

### Expressions

```skript
# Read
set {_s} to score of event-player in event-session
set {_s} to skgame score of player in event-session

# Write
add 1 to score of event-player in event-session
remove 1 from score of event-player in event-session
set score of event-player in event-session to 10

# Reset
delete score of event-player in event-session
reset score of event-player in event-session
```

### Example — first to 10 wins

```skript
on "mygame" game start:
    loop session players of event-session:
        reset loop-player for game

# somewhere during game (e.g. on kill, on capture, etc.):
add 1 to score of attacker in (session of attacker)

on "mygame" game score changed:
    if score of event-player in event-session >= 10:
        set winners of event-session to event-player
        stop game of event-session with reason "score-limit"
```

---

## 2. Team Score

Per-team score keyed by team name string. **Not auto-reset** — scripter manages reset.

### Expressions

```skript
# Read
set {_r} to skgame team score of "red" in event-session

# Write
add 1 to skgame team score of "red" in event-session
set skgame team score of "blue" in event-session to 0

# Reset
delete skgame team score of "red" in event-session
```

### Example — CTF team scoring

```skript
# Player captures flag → team scores
add 1 to skgame team score of "red" in {_session}
set {_score} to skgame team score of "red" in {_session}
send "&c&lRed scored! (%{_score}%/%{_limit}%)" to session players of {_session}
if {_score} >= {_limit}:
    stop game of {_session} with reason "WIN"
```

---

## 3. Score Change Event

Fires whenever player score changes via the `score of %player% in %session%` expression.

```skript
on [%minigame-id%] game score changed:
    # event-player     — player whose score changed
    # event-session    — the session
    # event-minigame   — the minigame
    # event-number     — new score value (first number)
    # second event-number — old score value
```

```skript
on "koth" game score changed:
    set {_new} to event-number
    send action bar "&7Points: &e%{_new}%" to event-player
```

> **Note:** `event-number` gives the new score. There is no built-in `event-delta` — compute `new - old` yourself if needed.

---

## 4. Scoreboard Integration

Display scores on the sidebar with the scoreboard effects:

```skript
on "koth" game start:
    set session scoreboard content of event-session to "&6KOTH", "&eTop player:", "&f-"

# Update scoreboard each tick
local function Koth_UpdateBoard(s: session):
    while state of {_s} is STARTED:
        set {_leaders::*} to session players of {_s}
        # sort by score...
        set {_line} to "&f%{_leaders::1}%: %score of {_leaders::1} in {_s}%"
        set session scoreboard content of {_s} to "&6KOTH", "&eTop:", {_line}
        wait 1 second

on "koth" game stop:
    clear session scoreboard of event-session
```

---

## 5. Leaderboard Expressions (DatabaseModule)

These require `modules.database.enabled: true` in `config.yml`.

```skript
# Top N players by wins
set {_top::*} to top 10 players in minigame "koth"
set {_top::*} to top 10 players in minigame "koth" by wins
set {_top::*} to top 10 players in minigame "koth" by win rate with at least 5 plays

# Win/play counts
set {_w} to wins count of player in minigame "koth"
set {_p} to plays count of player in minigame "koth"

# Recent results
set {_results::*} to last 5 game results of player
set {_id} to game id of {_results::1}
set {_won} to winner of {_results::1}
```

See the admin GUI's Leaderboards button for an in-game view of these stats.
