# Skript API Reference

All Skript syntax SkGame provides. Patterns are extracted directly from Java source.

**Pattern notation:**
- `[optional]` — optional word
- `%type%` — expression of that type
- `(a|b)` — one of the alternatives
- `%-type%` — optional expression (nullable, default `none`)

---

## Registration Sections

Sections that run at script load time to define game types and maps.

### `(register|create) [new] minigame (with|from) id %string%:`
Registers a new MiniGame. Use as a top-level structure (recommended) — no `on load:` wrapper needed.

Supported property keys inside the block:

| Key | Type | Notes |
|-----|------|-------|
| `name:` | text | Display name |
| `icon:` | item | GUI icon |
| `description:` | text | Short description |
| `author:` | text | Author credit |
| `min players:` | number | Minimum players to start |
| `tags:` | tag list | e.g. `pvp, ffa, team` |
| `cancel events:` | event list | e.g. `hunger, item-drop, block-break` |
| `time:` | number | World time in ticks set on game start (0=midnight, 6000=noon) |
| `weather:` | text | `"clear"`, `"rain"`, or `"storm"` set on game start |
| `teams:` | block | Team definitions (see [[Team-API]]) |
| `team assignment:` | mode | `auto`, `manual`, or `vote` |
| `values:` | block | Gamemap value schema (see below) |

```skript
register minigame with id "koth":
    name: "King of the Hill"
    icon: red banner
    min players: 2
    tags: pvp, ffa
    cancel events: hunger, item-drop
    values:
        gamemap value "spawnpoints":
            name: "Spawn points"
            type: a location
            plurality: plural
        gamemap value "hill_region":
            name: "Hill region"
            type: an arena
```

### `(register|create) [new] [game[ ]]map (with|from) id %string%:`
Registers a new GameMap. Normally done via `/game admin` GUI; usable from scripts for automation.
```skript
create new game map with id "arena1":
    set arena of event-map to cuboid region from {_pos1} to {_pos2}
```

### `set gamemap value %string% of %minigame% to [a] custom value:`
Imperative form for declaring a per-map config key. **Prefer the declarative `values:` block inside `register minigame` instead.** This form works but requires `event-minigame` context (i.e. inside the registration block body).

```skript
# Declarative form (preferred):
register minigame with id "mygame":
    values:
        gamemap value "spawn":
            name: "Spawn location"
            type: a location
            plurality: singular

# Imperative form (legacy, still works):
register minigame with id "mygame":
    set gamemap value "spawn" of event-minigame to a custom value:
        set value name to "Spawn location"
        set value type to a location
        set value plurality to singular
```

### `locale %string%:`
Defines a script-local locale namespace. The section body is a tree of `key: locale-code: "text"` entries. Each player receives the text for their own locale; falls back to `en` if theirs is missing.

```skript
locale "koth":
    game.start:
        cs: "&aKing of the Hill začal!"
        en: "&aKing of the Hill started!"
    game.over:
        en: "&7Game over."
```

Key path is `namespace:dotted.key` (e.g. `"koth:game.start"`). Used with `send locale`, `locale %string% for %player%`, and the title/actionbar variants.

---

### `[a] custom [[mini]game] value`
Inline section that constructs a CustomValue. Used inside the imperative `set gamemap value … to a custom value:`.
```skript
set gamemap value "lives" of event-minigame to a custom value:
    set value name to "Lives"
    set value type to a number
    set default value to 3
```

---

## Effects

### Session Lifecycle

#### `create [new] [game] session [(with|from) [uu]id %string%]`
Creates a new session. Optionally supply a custom UUID.
```skript
create new game session:
    set {_s} to event-session
```

#### `configure [the] session [of] %session%:`
Configures an existing session inside a block of property setters.
```skript
configure session of {_s}:
    set minigame of event-session to minigame with id "koth"
    set map of event-session to map with id "arena1"
```

#### `start game of %session% [in %-timespan%]`
Starts the game. Optional delay triggers a countdown first.
```skript
start game of event-session in 10 seconds
```

#### `stop game of %session% [with reason %-string%]`
Stops the running game in a session.
```skript
stop game of event-session with reason "time-up"
```

#### `disband [session] %session%`
Disbands a session entirely. Fires `SessionDisbandEvent`.
```skript
disband session {_s}
```

#### `cancel countdown of %session%`
Cancels an in-progress countdown started by `start game … in %timespan%`.
```skript
cancel countdown of event-session
```

---

### Player Management

#### `spread %livingentities% across %locations%`
Teleports each entity to one of the given locations. Distributes in order; wraps around if there are more entities than locations.
```skript
on "koth" game start:
    set {_spawns::*} to gamemap values "spawnpoints" of event-session
    spread shuffled (session players of event-session) across shuffled {_spawns::*}
```

---

#### `send locale %string% to %players%`
Sends a localized chat message to one or more players using each player's own locale. Key format: `"namespace:key"`.
```skript
send locale "koth:game.start" to session players of event-session
send locale "koth:game.over" to session members of event-session
```

#### `send title locale %string% [with subtitle %-string%] to %players% [for %-timespan%] [with fade in %-timespan% and fade out %-timespan%]`
Sends a localized title (optionally with subtitle) to players. Players each receive the text in their own locale.
```skript
send title locale "spleef:win.title" to session members of event-session for 3 seconds
```

#### `send actionbar locale %string% to %players%`
Sends a localized action bar message to one or more players.
```skript
send actionbar locale "koth:hill.info" to session players of event-session
```

---

#### `reset %players% (for|in) game`
Fully resets a player: clears inventory, effects, flight, food, health, and gamemode to survival.
```skript
loop session players of event-session:
    reset loop-player for game
```

#### `teleport players of %session% to lobby`
Teleports all session members to the configured lobby spawn.
```skript
teleport players of event-session to lobby
```

#### `unregister %minigame%`
Unregisters a MiniGame from the server.

#### `unregister %gamemap%`
Unregisters a GameMap from the server.

---

### Region Operations

#### `clear [all] entit(ies|y) (in|from) [region] %skarena%`
Removes all non-player entities from a region.
```skript
clear all entities in arena of event-session
```

#### `clear [all] entit(ies|y) [from] arena of %session%`
Removes all non-player entities from the session's arena region.

#### `clear %entitytype% [entit(ies|y)] [from] arena of %session%`
Removes entities of a specific type from the session's arena.
```skript
clear dropped items from arena of event-session
```

---

### GUI

#### `open main gui to %players%`
Opens the main game menu (session browser).
```skript
open main gui to player
```

#### `open session gui to %players%`
Opens the session lobby GUI for a player already in a session.

#### `open minigames gui to %players%`
Opens the minigame picker GUI.

#### `open maps gui to %players%`
Opens the map picker GUI.

#### `open admin gui to %players%`
Opens the admin panel GUI. Requires `skgame.admin`.

#### `open [player] profile [gui] [of %-offlineplayer%] for %player%`
Opens the player stats/profile GUI. Subject defaults to the viewer.

---

### Spectator & Roles

#### `%player% join[s] %session% as [a] spectator`
Adds a non-member player to a session as a spectator.
```skript
event-player join event-session as a spectator
```

#### `make %players% (a|the) spectator [(in|of) %-session%]`
Changes a session member's role to SPECTATOR.
```skript
make event-player a spectator in event-session
```

#### `make %players% (a|the) player [(in|of) %-session%]`
Changes a session member's role back to PLAYER.

---

### Messages

#### `send skgame message %string% to %players% [with [arguments] %-objects%]`
Sends a localized message by key. Requires MessagesModule enabled.
```skript
send skgame message "session.created" to player
send skgame message "game.winners.single" to all players with arguments player's name
```

---

## Expressions

### Session Expressions

| Expression | Returns | Settable | Notes |
|-----------|---------|----------|-------|
| `[all] [game] sessions` | Session | RESET/DELETE | All active sessions |
| `[:new] session[s] (with\|from) [[uu]id[s]] %strings%` | Session | — | Look up or create by id |
| `[the] [session] party of %object%` | Player | — | All members of session |
| `[all] session members of %object%` | Player | — | All roles combined |
| `[all] session players of %object%` | Player | SET | PLAYER-role members |
| `[all] session spectators of %object%` | Player | SET | SPECTATOR-role members |
| `[all] (playing\|active) session players of %object%` | Player | — | Alias for players |
| `shuffled session players of %object%` | Player | — | Players in random order |
| `[the] [session] winners of %object%` | Player | — | Set via session players changer |
| `[all] [temp[orary]] [session] value[s] %string% of %object%` | Object | — | Per-session custom value |
| `[the] [session] arena of %object%` | Region | — | Arena region |

#### Session property expressions (settable)

| Expression | Returns | Settable |
|-----------|---------|----------|
| `[session] state of %session%` / `%session%'s state` | SessionState | — |
| `[session] host of %session%` / `%session%'s host` | Player | — |
| `[session] minigame of %session%` / `%session%'s minigame` | MiniGame | — |
| `[session] map of %session%` / `%session%'s map` | GameMap | — |
| `[session] id of %session%` / `%session%'s id` | String | — |
| `[session] rounds of %session%` / `%session%'s rounds` | Number | SET |
| `[session] current round of %session%` | Number | — |
| `[session] allow spectate of %session%` | Boolean | SET |
| `[session] shuffle of %session%` | Boolean | SET |
| `[session] persist[ent] of %session%` | Boolean | SET |
| `[session] visibility of %session%` | SessionVisibility | SET |

```skript
set rounds of event-session to 5
set visibility of event-session to invite only
send "%state of event-session%" to player
```

#### `skgame team of %player%` / `%player%'s skgame team`
Returns the player's current team name (string) in their session. Returns `none` if not in a team.

#### `[skgame] team score of %string% in %object%`
Returns the team score for a named team in a session. Settable (DELETE/RESET).

---

### MiniGame Expressions

| Expression | Returns | Notes |
|-----------|---------|-------|
| `[all] minigames` | MiniGame | All registered minigames |
| `minigame[s] (with\|from) [[uu]id[s]] %strings%` | MiniGame | Look up by id |
| `[[mini]game] value[s] %string% of %minigame%` | Object | Read/write minigame value |
| `[all] [[mini]game] values of %minigame%` | Object | All values |
| `minigame id of %minigame%` | String | |
| `minigame name of %minigame%` | String | |
| `minigame description of %minigame%` | String | |
| `minigame author of %minigame%` | String | |
| `min[imum] players of %minigame%` | Number | |
| `minigame icon of %minigame%` | ItemStack | |
| `[the] [minigame] tags of %minigame%` | MinigameTag | ADD/REMOVE/SET/RESET/DELETE |
| `[the] gamemap value def[inition] %string% of %minigame%` | CustomValue | The schema entry |

```skript
set {_name} to minigame name of event-minigame
loop all minigames:
    send "%minigame id of loop-value%" to player
```

---

### GameMap Expressions

| Expression | Returns | Notes |
|-----------|---------|-------|
| `[all] [(:available\|:(taken\|claimed))] [game]maps` | GameMap | Filter by availability |
| `[game]map[s] (with\|from) [[uu]id[s]] %strings%` | GameMap | Look up by id |
| `[all] [supported] [mini]games of %gamemap%` | MiniGame | Minigames assigned to map |
| `[the] map value[s] %string% of %object%` | Object | Map metadata value |
| `[game]map id of %object%` | String | |
| `arena of %gamemap%` | Region | Main region. SET/DELETE |
| `arena slot count of %gamemap%` | Number | Configured slot count |
| `gamemap value[s] %string% of %gamemap% for %minigame%` | Object | Per-map config value |
| `gamemap value[s] %string% of %object%` | Object | Short form (uses session's minigame) |

```skript
set {_spawn} to gamemap value "spawn" of event-session
set {_region} to arena of event-map
set {_maps::*} to all available gamemaps
```

---

### Player Expressions

#### `[temp[orary]] [player] value[s] %string% of %object%`
Gets or sets a temporary per-player value inside a session. Cleared when player leaves.
```skript
set player value "kills" of event-player to 0
add 1 to player value "kills" of event-player
```

#### `session[s] of %player%`
Returns the session the player is currently in, or `none`.

#### `[skgame] score of %player% in %object%`
Player's score in a session. Auto-resets each game start. Fires `game score change` on change. DELETE/RESET supported.
```skript
add 1 to score of event-player in event-session
set {_s} to score of event-player in event-session
```

---

### Region Expressions

#### `[a] [new] cuboid [region] (from|between) %location% (to|and) %location%`
Creates a cuboid Region from two corners.
```skript
set {_r} to cuboid region from {_pos1} to {_pos2}
```

#### `[all] blocks (in|inside|of) [region] %skarena%`
Returns all blocks in the arena.

#### `[all] %entitydatas% (in|inside|of) [region] %skarena%`
Returns entities of a type in the arena.

#### `[all] players (in|inside|of) [region] %skarena%`
Returns online players inside the arena.

#### `min[imum] [corner] of [region] %skarena%` / `max[imum] [corner] of …`
Returns the min or max corner location of the arena's bounding box.

---

### Score Expressions

| Expression | Returns | Settable |
|-----------|---------|----------|
| `[skgame] score of %player% in %object%` | Number | DELETE/RESET |
| `[skgame] team score of %string% in %object%` | Number | DELETE/RESET |

---

### Misc Expressions

#### `lobby (spawn|location)`
The configured lobby spawn location. SET to update it.
```skript
set lobby spawn to player's location
teleport player to lobby spawn
```

#### `[server] maintenance [mode]`
Boolean — whether the server is in maintenance mode (no new games start). SET.
```skript
set maintenance mode to true
```

#### `locale %string% for %player%`
Returns the localized string for the given player from a script-defined locale namespace. Key format: `"namespace:key"`. Useful for inline interpolation in format strings.
```skript
set {_msg} to locale "bomberman:game.start" for event-player

# Per-player locale inline in format string
loop session players of event-session:
    send "&a%locale ""koth:game.start"" for loop-player%" to loop-player
```

---

#### `session duration of %session%`
Returns a Timespan representing how long the current game has been running (since `game start`). Returns 0 if not STARTED.
```skript
on "parkour" game start:
    Parkour_TimeoutLoop(event-session)

local function Parkour_TimeoutLoop(session: session):
    while session state of {_session} is STARTED:
        if session duration of {_session} > 10 minutes:
            stop game of {_session} with reason "TIMEOUT"
        wait 5 seconds
```

---

#### `skgame message %string% [for %-player%] [with [arguments] %-objects%]`
Returns a localized message string. _(MessagesModule)_
```skript
send skgame message "session.created" for player to player
```

#### `[the] [main[ ]gui] [session] filter of %player%`
The minigame filter applied to a player's session list in the main GUI. SET.

---

## Conditions

### `%gamemap% supports %minigame%`
True if the map has the minigame assigned.
```skript
if {_map} supports {_minigame}:
    broadcast "Compatible!"
```

### `%object% is [a] custom [[mini]game] value`
True if the object is a CustomValue instance.

### `%players% (is|are) in [session] %session%`
True if the player(s) are members of the given session.

### `%sessions% exists`
True if the session variable is set and the session is active.

### `%gamemap% is (taken|claimed|being used)`
True if the map is currently claimed by a session.

### `%players% (is|are) playing %minigame%`
True if the player(s) are in an active (STARTED) session of that minigame.

### `%players% (is|are) [a] spectator (in|of) %session%`
True if the player(s) have the SPECTATOR role in the session.

### `%players% (is|are) [a] player (in|of) %session%`
True if the player(s) have the PLAYER role in the session.

### `%player% is in zone %string% of %session%`
True if the player is inside the named gamemap value region of the session's current map. The key must refer to a gamemap value of type `arena` or `zone`. Returns false (with a warning) if the key is not set or the value is not a region.
```skript
on "koth" game start:
    Koth_HillTick(event-session)

local function Koth_HillTick(session: session):
    while session state of {_session} is STARTED:
        set {_in_hill::*} to (session players of {_session}) where [input is in zone "hill_region" of {_session}]
        if size of {_in_hill::*} is 1:
            add 1 to score of {_in_hill::1}
        wait 1 second
```

---

### `%offlineplayers% (is|are) in [the] quickplay queue`
True if the player(s) are queued in quickplay.

---

## Types

Custom types SkGame registers with Skript for use in `%type%` expression slots:

| Type code | Java class | Values / notes |
|-----------|-----------|----------------|
| `session` | Session | Runtime game instance. Default event-value is `event-session`. |
| `minigame` | MiniGame | Game type definition. Default event-value is `event-minigame`. |
| `gamemap` | GameMap | Arena definition. Default event-value is `event-map`. |
| `skarena` | Region | Cuboid arena defined via admin wand. |
| `customvalue` | CustomValue | A typed key/value schema entry. |
| `sessionstate` | SessionState enum | `LOBBY`, `STARTING`, `STARTED`, `PREPARATION` |
| `sessionvisibility` | SessionVisibility enum | `PUBLIC`, `INVITE_ONLY`, `CODE` |
| `customvalueplurality` | CustomValuePlurality enum | `SINGLE`, `PLURAL` |
| `minigametag` | MinigameTag enum | `PVP`, `PVE`, `FFA`, `TEAM`, `BUILDING`, `PUZZLE`, `RACE` |
| `teamassignmentmode` | TeamAssignmentMode enum | `AUTO`, `MANUAL`, `VOTE` |
| `cancellableeventtype` | CancellableEventType enum | `BLOCK_BREAK`, `BLOCK_PLACE`, `ITEM_DROP`, `ITEM_PICKUP`, `HUNGER`, `DAMAGE`, `FALL_DAMAGE`, `ENTITY_DAMAGE`, `FIRE_DAMAGE` |
| `gameresult` | GameResult | Stored game result record (DatabaseModule). |
