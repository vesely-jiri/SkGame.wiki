# Events Reference

All SkGame events for use in Skript. Event-values are accessible as `event-<type>` inside the handler.

---

## Event Lifecycle Diagram

```
server start
    │
    ▼
[on load] register minigame / map
    │
    ▼
player creates session ──► [session create]
    │
    ▼
player joins lobby ──────► [lobby enter]  ◄── (cancellable)
    │
    ├── other players join ──► [lobby enter] (repeats)
    │
    ├── spectator joins ──────► [spectator join]  ◄── (cancellable)
    │
    ▼
[session settings changed]  (on minigame/map/visibility change)
    │
    ▼
host starts game ────────► [game start]
    │
    ├── players are active ──► [score change] (during game)
    │
    ├── roles change ─────────► [player demoted] / [player promoted]
    │
    ▼
game ends ───────────────► [game stop]
    │
    ├── session loops back to LOBBY for multi-round
    │
    ▼
session disbanded ───────► [session disband]
    │
    ▼
player leaves any time ──► [player session leave]
```

---

## Session Lifecycle Events

### `on session create`
Fires when a new session is created (host opens `/game` and creates one).

**Event-values:** `event-session`
**Cancellable:** No

```skript
on session create:
    broadcast "Session %session id of event-session% was created by %host of event-session%"
```

---

### `on session (disband|delete)`
Fires when a session is disbanded (host disbands, all players leave, or server shuts down).

**Event-values:** `event-session`, `event-string` (disband reason)
**Cancellable:** No

```skript
on session disband:
    broadcast "Session ended. Reason: %event-string%"
```

---

### `on session [(config|settings)] changed`
Fires whenever a session setting is changed (minigame, map, visibility, shuffle, etc.).

**Event-values:** `event-session`, `event-string` (setting key that changed)
**Cancellable:** No

```skript
on session settings changed:
    if event-string is "minigame":
        broadcast "Minigame changed to %minigame name of minigame of event-session%"
```

---

## Game Lifecycle Events

### `on [%string%] [mini]game start`
Fires when a game transitions from STARTING → STARTED. The optional `%string%` filters by minigame id.

**Event-values:** `event-session`, `event-minigame`, `event-gamemap`
**Cancellable:** No

```skript
on "koth" game start:
    set {_spawn} to gamemap value "hill" of event-session
    loop session players of event-session:
        reset loop-player for game
        teleport loop-player to {_spawn}
```

---

### `on [%string%] [mini]game stop`
Fires when a game ends. `event-string` contains the stop reason.

**Event-values:** `event-session`, `event-minigame`, `event-string` (stop reason)
**Cancellable:** No

Stop reasons: `"admin"`, `"vote"`, `"no-players"`, `"unknown"`, or a custom string passed to `stop game of %session% with reason "..."`.

```skript
on "koth" game stop:
    set {_winners::*} to winners of event-session
    if size of {_winners::*} > 0:
        send "&6Winner: &e%{_winners::1}%" to session members of event-session
    teleport players of event-session to lobby
```

---

## Player Events

### `on [%string%] lobby enter [(in|of) %-session%]`
Fires when a player joins the LOBBY role in a session. Cancel to deny entry.

**Event-values:** `event-player`, `event-session`
**Cancellable:** Yes — cancel to prevent the player from joining

```skript
on lobby enter:
    send "&eWelcome! Players: %size of session members of event-session%" to event-player

on "mygame" lobby enter:
    if session members of event-session contains {banned::*}:
        cancel event
```

---

### `on player session join`
Fires when any player joins a session (any role — lobby, spectator, etc.).

**Event-values:** `event-player`, `event-session`
**Cancellable:** No

---

### `on player session leave`
Fires when a player leaves a session for any reason (voluntary leave, kick, ban, server quit).

**Event-values:** `event-player`, `event-session`
**Cancellable:** No

```skript
on player session leave:
    broadcast "%event-player% left session %session id of event-session%"
```

---

## Spectator & Role Events

### `on [%string%] spectator join [(in|of) %-session%]`
Fires when a player joins (or tries to join) a session as a spectator. Cancel to deny.

**Event-values:** `event-player`, `event-session`, `event-minigame`, `event-gamemap`
**Cancellable:** Yes — cancel to prevent spectator entry

```skript
on spectator join:
    if spectators-disabled is true:
        cancel event
        send "&cSpectating is disabled for this game." to event-player
```

---

### `on [%string%] [player] promoted [to player] [(in|of) %-session%]`
Fires when a member is promoted from SPECTATOR → PLAYER role.

**Event-values:** `event-player`, `event-session`, `event-minigame`, `event-gamemap`
**Cancellable:** No

```skript
on player promoted:
    send "&aYou joined the game!" to event-player
```

---

### `on [%string%] [player] demoted [to spectator] [(in|of) %-session%]`
Fires when a member is demoted from PLAYER → SPECTATOR role.

**Event-values:** `event-player`, `event-session`, `event-minigame`, `event-gamemap`
**Cancellable:** No

---

## GUI Events

All GUI open events are **cancellable** — cancel to prevent the GUI from opening.

### `on main gui open[ing]`
Fires when a player opens the main game menu (`/game`).

**Event-values:** `event-player`
**Cancellable:** Yes

```skript
on main gui opening:
    if player is in maintenance:
        cancel event
        send "&cGUI unavailable during maintenance." to event-player
```

---

### `on session gui open[ing]`
Fires when a player opens the session lobby GUI.

**Event-values:** `event-player`, `event-session`
**Cancellable:** Yes

---

### `on minigames gui open[ing]`
Fires when a player opens the minigame picker GUI.

**Event-values:** `event-player`, `event-session`
**Cancellable:** Yes

---

### `on maps gui open[ing]`
Fires when a player opens the map picker GUI.

**Event-values:** `event-player`, `event-session`, `event-minigame`
**Cancellable:** Yes

---

### `on admin gui open[ing]`
Fires when a player opens the admin panel GUI.

**Event-values:** `event-player`
**Cancellable:** Yes

---

### `on [player] profile [gui] open[ing]`
Fires when a player opens a player profile GUI.

**Event-values:** `event-player` (viewer), `event-offlineplayer` (subject)
**Cancellable:** Yes

---

## Score Events

### `on [%string%] [mini]game score change[d]`
Fires when a player's score changes via the `score of %player% in %session%` expression.

**Event-values:** `event-player`, `event-session`, `event-minigame`, `event-number` (new score), `event-number` (old score — second number value)
**Cancellable:** No

```skript
on game score changed:
    if score of event-player in event-session >= 10:
        set winners of event-session to event-player
        stop game of event-session with reason "score-limit"
```

---

## Server Event Session Events

### `on ([server] event [session] open[ed])`
Fires when an admin unlocks a server event session (visibility set to PUBLIC).

**Event-values:** `event-session`, `event-minigame`
**Cancellable:** No

```skript
on server event session opened:
    broadcast "&6[Event] &eServer event is now open! Join with /game"
```

---

## Summary Table

| Event pattern | Cancellable | Key event-values |
|--------------|-------------|-----------------|
| `session create` | No | session |
| `session disband` | No | session, string (reason) |
| `session settings changed` | No | session, string (key) |
| `[mg] game start` | No | session, minigame, gamemap |
| `[mg] game stop` | No | session, minigame, string (reason) |
| `[mg] lobby enter` | **Yes** | player, session |
| `player session join` | No | player, session |
| `player session leave` | No | player, session |
| `[mg] spectator join` | **Yes** | player, session, minigame, gamemap |
| `[mg] player promoted` | No | player, session, minigame, gamemap |
| `[mg] player demoted` | No | player, session, minigame, gamemap |
| `main gui opening` | **Yes** | player |
| `session gui opening` | **Yes** | player, session |
| `minigames gui opening` | **Yes** | player, session |
| `maps gui opening` | **Yes** | player, session, minigame |
| `admin gui opening` | **Yes** | player |
| `profile gui opening` | **Yes** | player, offlineplayer |
| `[mg] game score changed` | No | player, session, minigame, number (new), number (old) |
| `server event session opened` | No | session, minigame |
