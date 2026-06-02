# API Reference

This page documents all Skript syntax SkGame provides.

**How to read patterns:**
- `[optional]` — optional word or group
- `%type%` — expression of that Skript type
- `(a|b)` — one of the alternatives
- `[%type%]` — optional expression (nullable)

---

## Pattern syntax notes

| Construct | Meaning |
|---|---|
| `%session%` | a Session object |
| `%minigame%` | a MiniGame object |
| `%gamemap%` | a GameMap object |
| `%skgameregion%` | a SkGame Region object |
| `%customvalue%` | a CustomValue schema object |
| `%gameresult%` | a GameResult (stats) object |

---

## Sessions

### Creating & joining

| Effect / Expression | Pattern | Notes |
|---|---|---|
| Create session | `create [new] [game] session [(with\|from) [uu]id %string%]:` | Section body receives `event-session`. UUID auto-generated if omitted. |
| Start game | `start game [of] %session%` | LOBBY → STARTING → STARTED |
| Stop game | `stop game [of] %session% [with reason %string%]` | Fires `on game stop`. Reason available as `event-string`. |
| Disband session | `disband [session] %session%` | Removes all members, fires SessionDisbandEvent. |
| Join session | `join session %session%` | Player joins as LOBBY member. |
| Leave session | `leave [current] session [of %player%]` | Player leaves current session. |
| Session of player | `session of %player%` | Returns null if not in any session. |
| Session by id | `[:new] session[s] (with\|from) [[uu]id[s]] %strings%` | `:new` creates if absent. |
| All sessions | `all sessions` | Returns all active sessions. |

### Session properties (GET/SET unless noted)

| Expression | Pattern | Type |
|---|---|---|
| Session id | `session id of %session%` | String (GET only) |
| Session state | `session state of %session%` | SessionState (GET only) |
| Session minigame | `session [mini]game of %session%` | MiniGame |
| Session map | `session [game]map of %session%` | GameMap |
| Session host | `session host of %session%` | Player |
| Session rounds | `session [total] rounds of %session%` | Number |
| Current round | `[session] current round of %session%` | Number (GET only) |
| Session shuffle | `[session] shuffle of %session%` | Boolean |
| Allow spectate | `[session] allow spectate of %session%` | Boolean |
| Session persistent | `session persistent of %session%` | Boolean |
| Session visibility | `session visibility of %session%` | SessionVisibility |
| Session arena | `[the] [session] arena of %session%` | Region (GET only) |
| Winners | `[the] [session] winners of %session%` | Players (GET/SET/RESET) |
| Party | `[the] [session] party of %session%` | Players (GET only — LOBBY members) |

### Session players

| Expression | Pattern | Notes |
|---|---|---|
| Session players | `session players of %session%` | PLAYER-role members only |
| Session spectators | `session spectators of %session%` | SPECTATOR-role members only |
| Session members | `[all] members of %session%` | All roles combined |
| Shuffled players | `shuffled session players of %session%` | PLAYER-role, randomly ordered |
| Player team | `skgame team of %player%` | String team id (GET/SET) |
| Player score | `[skgame] score of %player% in %session%` | Number (GET/SET/ADD/REMOVE/DELETE) — reset each round |
| Team score | `[skgame] team score of %string% in %session%` | Number (GET/SET/ADD/REMOVE/DELETE) — reset each round |

### Temporary values

| Expression | Pattern | Notes |
|---|---|---|
| Temp player value | `[temp[orary]] [player] value[s] %string% of %object%` | Per-player in session, cleared at game end |
| Temp session value | `[temp[orary]] [session] value[s] %string% of %object%` | Per-session, cleared at game end |

### Roles & spectating

| Effect | Pattern |
|---|---|
| Make spectator | `make %players% (a\|the) spectator [(in\|of) %-session%]` |
| Make player | `make %players% (a\|the) player [(in\|of) %-session%]` |
| Join as spectator | `join %session% as spectator` |

---

## Events

### Game lifecycle

```skript
on session create:          # new session created
on session disband:         # session disbanded
on lobby enter:             # player enters lobby (cancellable)
on [mini]game start:        # STARTED state entered
on ["<id>"] [mini]game start:   # filtered by minigame id
on [mini]game stop:         # game stopping (fires before cleanup)
on ["<id>"] [mini]game stop:
on round end:               # end of a round (post-game window end)
on ["<id>"] round end:
```

### Event values

| Event | Available event-values |
|---|---|
| `session create` | `event-session` |
| `session disband` | `event-session` |
| `lobby enter` | `event-player`, `event-session` |
| `game start` | `event-session`, `event-minigame`, `event-gamemap` |
| `game stop` | `event-session`, `event-minigame`, `event-string` (reason) |
| `round end` | `event-session`, `event-minigame`, `event-number` (round) |
| `spectator join` | `event-player`, `event-session` (cancellable) |
| `player role change` | `event-player`, `event-session`, `event-sessionrole` |
| `score change` | `event-player`, `event-session`, `event-number` (new score), `past event-number` (old score) |

---

## MiniGames

### Registering

```skript
register [new] minigame with id "<id>":
    set minigame name of event-minigame to "Display Name"
    set minigame icon of event-minigame to diamond sword
    set minigame author of event-minigame to "YourName"
    set min[imum] players of event-minigame to 2
    tags: pvp, team                        # or: set tags of event-minigame to "pvp"
    teams:                                 # optional — enables team mode
        red:
            name: "Red Team"
            icon: red wool
        blue:
    team assignment: auto                  # auto | self-select | both
    set gamemap value "key" of event-minigame to a custom value:
        set value name to "Key name"
        set value type to a location       # location | number | text | region | timespan
        set plurality to plural            # plural = list of values
        set description to "..."
```

Valid tags: `pvp`, `pve`, `ffa`, `team`, `building`, `puzzle`, `race`

### MiniGame expressions

| Expression | Pattern |
|---|---|
| By id | `minigame[s] (with\|from) [[uu]id[s]] %strings%` |
| All minigames | `all minigames` |
| Name | `[minigame] name of %minigame%` |
| Icon | `[minigame] icon of %minigame%` |
| Min players | `min[imum] [minigame] players of %minigame%` |
| Tags | `[the] [minigame] tags of %minigame%` |
| Custom value | `[[mini]game] value[s] %string% of %minigame%` |

---

## GameMaps

### Expressions

| Expression | Pattern | Notes |
|---|---|---|
| By id | `[game]map[s] (with\|from) [[uu]id[s]] %strings%` | |
| All maps | `all gamemaps` | |
| Map region | `arena of %gamemap%` | GET/SET/DELETE |
| Supported minigames | `[all] [supported] [mini]games of %gamemap%` | GET only |
| Gamemap value (per-session) | `gamemap value[s] %string% of %session%` | Reads admin-configured value |
| Gamemap values (plural) | `gamemap values %string% of %session%` | Returns list |
| Gamemap value def | `[the] gamemap value def[inition] %string% of %minigame%` | Returns CustomValue schema |

---

## Regions

| Expression / Effect | Pattern |
|---|---|
| Cuboid region | `[a] [new] cuboid [region] (from\|between) %location% (to\|and) %location%` |
| WorldGuard region | `worldguard region %string% (in\|of) [world] %world%` |
| Players in region | `[all] players (in\|inside\|of) [region] %skgameregion%` |
| Entities in region | `[all] entities (in\|inside\|of) [region] %skgameregion%` |
| Blocks in region | `[all] blocks (in\|inside\|of) [region] %skgameregion%` |
| Clear entities | `clear [all] entit(ies\|y) (in\|from) [region] %skgameregion%` |
| Clear arena | `clear arena [of] %session%` |
| Region center | `center of %skgameregion%` |
| Contains location | `%skgameregion% contains %location%` |

---

## GUI

### Open effects

| Effect | Pattern |
|---|---|
| Main GUI | `open main gui to %players%` |
| Session GUI | `open session gui [of %-session%] to %players%` |
| Minigames GUI | `open minigames gui to %players%` |
| Maps GUI | `open maps gui to %players%` |
| Admin GUI | `open admin [panel] gui to %players%` |
| Player profile | `open [player] profile [gui] [of %-offlineplayer%] for %player%` |
| Spectate GUI | `open spectate gui to %players%` |

### GUI events (all cancellable)

```skript
on main gui open:            # event-player
on session gui open:         # event-player, event-session
on minigames gui open:       # event-player
on maps gui open:            # event-player
on admin [panel] gui open:   # event-player
on [player] profile [gui] open[ing]:  # event-player (viewer), event-offlineplayer (subject)
```

---

## Messages / Locale

```skript
# Send a message key to players in their locale:
send skgame message "key" to %players% [with [arguments] %objects%]

# Get the resolved string:
skgame message "key" [for %-player%] [with [arguments] %objects%]
```

Message keys and locale files live in `plugins/SkGame/messages/`.  
Use `{0}`, `{1}` as positional placeholders in YAML values.

---

## Conditions

| Condition | Pattern |
|---|---|
| Is playing | `%players% (is\|are) playing [minigame] %minigame%` |
| Is spectator | `%players% (is\|are) (a\|the) spectator [in %-session%]` |
| Is playing in session | `%players% (is\|are) playing in %session%` |
| Is in quickplay queue | `%offlineplayers% (is\|are) in [the] quickplay queue` |
| Map supports minigame | `%gamemap% supports %minigame%` |

---

## Statistics

| Expression | Pattern |
|---|---|
| Win count | `win[s] count of %offlineplayer% in [minigame] %minigame%` |
| Play count | `play[s] count of %offlineplayer% in [minigame] %minigame%` |
| Top players | `top %number% players in [minigame] %minigame% [by wins\|plays\|win rate\|win rate with at least %number% plays]` |
| Game results | `[last] %number% game results of %offlineplayers% [in [minigame] %minigame%]` |

---

## Maintenance mode

```skript
if maintenance mode:
    send "Server under maintenance" to player
set maintenance mode to true   # blocks new game starts
set maintenance mode to false
```

---

## API notes

- `score of player in session` — stored as integer; fractional delta truncated. Auto-reset to 0 at start of each round.
- `gamemap value "X" of session` — reads the value the admin configured for the session's current map. Returns null if not set.
- `event-session` in `on game stop` — players are still in `PLAYER` role; use `session players of event-session` to iterate winners/cleanup.
- `on round end` — fires at the **end** of the post-game window (or immediately if `session.post-game.window-seconds: 0`). Safe to start next round here.
- Registration order: minigames and maps must be registered before `startGame` is called. `register minigame` is idempotent — re-registering the same id updates the definition.
