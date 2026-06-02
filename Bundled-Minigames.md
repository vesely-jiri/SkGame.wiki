# Bundled Minigames

SkGame ships three minigames as reference implementations. This page annotates each one to explain the SkGame API patterns they demonstrate.

---

## King of the Hill (`koth.sk`)

**Concept:** One-team push on a region. Player standing alone on the hill scores 1 point per second. First to the point limit wins.

**Patterns demonstrated:** single-type spawn points, region-based player detection, action bar feedback, temp values for score, direct `stop game` call.

```skript
options:
    var_prefix: game::koth   # unique prefix for Skript variables — avoids collision across minigames

on load:
    register minigame with id "koth":
        set minigame name of event-minigame to "King of the Hill"
        set minigame icon of event-minigame to red banner
        set minigame author of event-minigame to "JuraJ_Player"
        set min players of event-minigame to 2

        # Gamemap value schema — declared here, FILLED by the admin via /game admin GUI.
        # Each `set gamemap value "key"` call defines ONE entry the admin must configure per map.
        set gamemap value "spawnpoints" of event-minigame to a custom value:
            set value name to "Spawn points"
            set plurality to plural            # plural = list; admin can add multiple spawn locations
            set value type to a location
            set description to "Spawn locations for players at game start"

        set gamemap value "hill_region" of event-minigame to a custom value:
            set value name to "Hill region"
            set value type to a region         # admin selects pos1/pos2 with wand in admin GUI
            set description to "The region that counts as the hill"

        set gamemap value "points_limit" of event-minigame to a custom value:
            set value name to "Points limit"
            set value type to a number
            set default value to 30            # used if admin hasn't filled this in
            set description to "Score a player needs to reach to win"

# on game start fires when session transitions LOBBY → STARTED.
# event-session is the running session. Players are in PLAYER role at this point.
on "koth" game start:
    # Read admin-configured values for this session's map.
    # `gamemap values "spawnpoints" of session` returns the plural list.
    set {_spawnpoints::*} to gamemap values "spawnpoints" of event-session
    set {_region} to gamemap value "hill_region" of event-session
    set {_limit} to (gamemap value "points_limit" of event-session) ? 30  # fallback to 30 if unset

    # Teleport and arm players. Uses `shuffled session players` to randomize spawn order.
    loop shuffled session players of event-session:
        add 1 to {_n}
        teleport loop-player to {_spawnpoints::%{_n}%}
        set slot 0 of loop-player to stick
        reset {_n} if {_n} is size of {_spawnpoints::*}  # wrap around spawn list

    # Start background game loops. These are local functions defined later in the file.
    Koth_StartHillTicking(event-session, {_region}, {_limit})
    Koth_StartShowPoints(event-session)

# on game stop fires when the game ends for any reason.
# event-string is the reason passed to `stop game with reason`.
on "koth" game stop:
    if event-string is "WIN":
        # Read the winner stored as a temp session value during game play,
        # then assign it to winners — SkGame broadcasts this to the session.
        set {_winner} to temporary session value "winner" of event-session
        set winners of event-session to {_winner}

#----------------------------------------------------------------------
# Background loops — run `while session state is STARTED` so they
# stop automatically when the game ends (state changes to ENDED/LOBBY).

local function Koth_StartShowPoints(session: session):
    while (session state of {_session}) is STARTED:
        loop session players of {_session}:
            # Temp session values with player-keyed paths are a common pattern
            # for per-player data within a session.
            set {_s} to (temporary session value "players::%loop-value%::score" of {_session}) ? 0
            send action bar "&7Points: %{_s}%" to loop-player
        wait 1 second

local function Koth_StartHillTicking(session: session, region: region, limit: number):
    while (session state of {_session}) is STARTED:
        # Find players on the hill who are not spectators.
        set {_p::*} to (players in {_region}) where [(gamemode of input) is not spectator]
        if size of {_p::*} is 1:
            # Increment score for the solo hill holder.
            set {_s} to (temporary session value "players::%{_p::1}%::score" of {_session}) ? 0
            set {_new} to {_s} + 1
            set temporary session value "players::%{_p::1}%::score" of {_session} to {_new}
            if {_new} >= {_limit}:
                # Store winner before stopping — read in `on game stop` above.
                set temporary session value "winner" of {_session} to {_p::1}
                stop game of {_session} with reason "WIN"
        wait 1 second

#----------------------------------------------------------------------
# Event handlers — player is playing (minigame with id "koth") checks
# that the victim/actor is in a STARTED koth session (not lobby, not
# other minigames). This prevents the handler firing for unrelated players.

on damage of player:
    victim is playing (minigame with id "koth")
    cancel event    # cancel vanilla damage first
    attacker is a player
    set {_sp} to 1
    if tool of attacker is stick:
        add 0.5 to {_sp}
    if attacker is sprinting:
        add 0.5 to {_sp}
    push victim (vector from attacker to victim) with speed {_sp}
    push victim up with speed 0.5

on drop:
    player is playing (minigame with id "koth")
    cancel event    # prevent dropping the stick
```

---

## Volleyball (`volleyball.sk`)

**Concept:** Two teams hit a magma-cube ball. Land it on the opponent's side to score. First to max_points wins.

**Patterns demonstrated:** team-based spawning, per-team scores via temp values, custom entity as game object (metadata tagging), `on "X" spectator join` cancel, multi-event coordination.

```skript
options:
    var_prefix: game::volleyball
    teams: "yellow","green"          # team ids used throughout the script
    team_colors: "&e","&a"
    max_points: 5
    # ... item definitions ...

on script load:
    register minigame with id "volleyball":
        set minigame name of event-minigame to "&eVolleyball"
        set min players of event-minigame to 2

        # Per-team spawnpoints — one per team. Singular (not plural) since only one spawn per team.
        set gamemap value "team_1_spawnpoint" of event-minigame to a custom value:
            set value name to "Spawnpoint of team 1"
            set value type to a location

        set gamemap value "team_2_spawnpoint" of event-minigame to a custom value:
            set value name to "Spawnpoint of team 2"
            set value type to a location

        # Text-type values for block materials — admin can override via GUI.
        set gamemap value "net_block" of event-minigame to a custom value:
            set value name to "Net block"
            set value type to a text
            set default value to "light gray stained glass"

        # ... more gamemap values ...

on "volleyball" game start:
    set {_teams::*} to {@teams}
    set {_spawn::1} to gamemap value "team_1_spawnpoint" of event-session
    set {_spawn::2} to gamemap value "team_2_spawnpoint" of event-session

    # Cache gamemap values as temp session values for fast lookup during gameplay.
    # Prefer this over calling `gamemap value` repeatedly in tight loops.
    set temporary session value "net_block" of event-session to \
        (gamemap value "net_block" of event-session) ? "light gray stained glass"

    # Distribute players across teams: even players → team 1, odd → team 2.
    # `shuffled session players` randomizes assignment.
    loop shuffled session players of event-session:
        set {_t} to 1 if mod(loop-iteration,2) is 0 else 2
        teleport loop-value to {_spawn::%{_t}%}
        set temporary player value "team" of loop-value to {_teams::%{_t}%}
        set chestplate of loop-value to {_chestplates::%{_t}%}

    # Initialize team scores.
    set temporary session value "score::yellow" of event-session to 0
    set temporary session value "score::green" of event-session to 0

    wait 3 seconds    # brief delay before giving ball
    Volleyball_GiveBallToTeam(event-session, (random element out of {_teams::*}))
    Volleyball_ScoreActionBar(event-session)

on "volleyball" game stop:
    # event-string carries structured data — parse it with split.
    # Pattern: "VERB;param1;param2" is a common convention for multi-param stop reasons.
    set {_reason::*} to event-string split at ";"
    if {_reason::1} is "WIN":
        set {_team} to {_reason::2}
        # Announce winner, then set winners to the winning team's players.
        send "&eTeam %{_team}% won!" to \
            (session players of event-session) and (session spectators of event-session)
        set {_winners::*} to (session players of event-session) \
            where [temporary player value "team" of input is {_team}]
        set winners of event-session to {_winners::*}

# Prevent spectators from joining volleyball — it's a confined court.
on "volleyball" spectator join:
    cancel event
    send skgame message "spectator.join-denied" to event-player

#----------------------------------------------------------------------
# Scoring helper — called whenever a point is scored.
# This pattern (check score → stop game or give ball) is typical for
# win-condition logic in competitive minigames.

local function Volleyball_TeamPointAdd(team: string, p: player, reason: string = "ground"):
    set {_session} to session of {_p}
    set {_score} to (temporary session value "score::%{_team}%" of {_session}) ? 0
    set {_score} to {_score} + 1
    set temporary session value "score::%{_team}%" of {_session} to {_score}
    set {_max-points} to (temporary session value "max_points" of {_session}) ? {@max_points}
    if {_score} >= {_max-points}:
        # Structured reason string — game stop handler parses "WIN;teamId".
        stop game of {_session} with reason "WIN;%{_team}%"
    else:
        Volleyball_GiveBallToTeam({_session}, {_team})
```

---

## Bomberman (`bomberman.sk`)

**Concept:** Pickup TNT and blow up opponents. Two modes: elimination (one life, last standing wins) and deathmatch (respawn, most kills when timer runs out).

**Patterns demonstrated:** multiple gamemap values with `allowed values` validation, timespan values, region block iteration for cleanup, metadata on entities, dynamic probability table via global variables.

```skript
options:
    var_prefix: game::bomberman   # prefix for all Skript variables
    startup_time: 5               # countdown seconds at game start

on load:
    register new minigame with id "bomberman":
        set min players of event-minigame to 2

        # Text value with allowed values constraint — admin GUI enforces this.
        set gamemap value "gamemode" of event-minigame to a custom value:
            set value type to a text
            set default value to "elimination"
            set allowed values to "elimination", "deathmatch"

        # Timespan values — admin inputs "5 seconds", "30 seconds", etc.
        set gamemap value "respawn_cooldown" of event-minigame to a custom value:
            set value type to a timespan
            set default value to 5 seconds

        # Plural location value — multiple booster spots where items spawn.
        # Players also start at these locations.
        set gamemap value "booster_spawnpoints" of event-minigame to a custom value:
            set plurality to plural
            set value type to a location

        # Region value — wand sub-flow in admin GUI captures two corners.
        set gamemap value "arena" of event-minigame to a custom value:
            set value type to a region
            set description to "Playable area — used to clean up mines at game end"

on "bomberman" game start:
    set {_loc::*} to gamemap values "booster_spawnpoints" of event-session
    set {_mode} to (gamemap value "gamemode" of event-session) ? "elimination"

    # Cache admin values into temp session values for O(1) access during gameplay.
    set temporary session value "gamemode" of event-session to {_mode}
    set temporary session values "booster_locs" of event-session to {_loc::*}

    # Distribute players across spawn locations with wrap-around.
    loop shuffled session players of event-session:
        add 1 to {_n}
        teleport loop-value to {_loc::%{_n}%}
        set gamemode of loop-value to survival   # override SkGame's default ADVENTURE gamemode
        reset {_n} if {_n} is size of {_loc::*}

    # Countdown using reversed loop and level bar (XP level = visible countdown).
    loop reversed {@startup_time} times:
        set level of (session players of event-session) to loop-value - 1
        if loop-value <= 3:
            play sound "minecraft:entity.experience_orb.pickup" to session players of event-session
        wait 1 second

    Bomberman_StartSpawningDrops(event-session, {_rate}, {_loc::*})

on "bomberman" game stop:
    # Clean up placed mines (pressure plates) from the arena region.
    # This is manual cleanup for blocks — entity cleanup is automatic via arena.cleanup config.
    set {_arena} to gamemap value "arena" of event-session
    if {_arena} is set:
        loop (blocks in {_arena}) where [input is polished blackstone pressure plate]:
            set loop-block to air

    set {_p::*} to Bomberman_GetPlayingPlayers(event-session)  # survival-mode players only
    if event-string is "WIN":
        set winners of event-session to {_p::1}
    else if event-string is "TIMEOUT":
        # Sort players by kills to find the winner in deathmatch mode.
        loop {_p::*}:
            set {_v} to (temporary session value "players::%loop-value%::points" of event-session) ? 0
            add loop-value to {_player-list::*}
            set {_players::%loop-value%} to {_v}
        sort {_player-list::*} in descending order based on {_players::%input%}
        set winners of event-session to {_player-list::1}

#----------------------------------------------------------------------
# Entity metadata pattern:
# `set metadata tag "namespace;key" of entity to value` attaches arbitrary
# data to an entity. Used here to track TNT type and thrower.
# Always use a unique prefix (var_prefix) to avoid metadata collisions.

on rightclick with tnt:
    player is playing (minigame with id "bomberman")
    set {_t} to string tag "{@var_prefix};type" of (custom nbt of event-item)
    if {_t} is set:
        cancel event
        # Spawn primed TNT, copy metadata, set custom fuse from the type definition.
        spawn (primed tnt) at event-block ~ vector(0,1,0)
        set {_e} to last spawned primed tnt
        set short tag "fuse" of (nbt of {_e}) to Bomberman_GetFuseTime({_t})
        set metadata tag "{@var_prefix};type" of {_e} to {_t}
        set metadata tag "{@var_prefix};owner" of {_e} to player

on explode:
    event-entity is a tnt
    # Guard: only handle TNT that was spawned by this minigame.
    metadata tag "{@var_prefix};type" of event-entity is set
    cancel event   # prevent vanilla block destruction
    Bomberman_ExecuteAbility(event-entity)

# Elimination check: called after each death.
# Checks surviving player count to decide if the game should end.
local function Bomberman_EliminatePlayer(victim: player, attacker: player):
    set {_session} to session of {_victim}
    if chestplate of {_victim} is air:
        set (gamemode of {_victim}) to spectator  # spectator = out of game, but still watching
        if Bomberman_GetGamemode({_session}) is "elimination":
            if size of Bomberman_GetPlayingPlayers({_session}) is 1:
                stop game of {_session} with reason "WIN"
            else if size of Bomberman_GetPlayingPlayers({_session}) is 0:
                stop game of {_session} with reason "NO_PLAYERS"
        else if Bomberman_GetGamemode({_session}) is "deathmatch":
            # In deathmatch: respawn after cooldown instead of permanent elimination.
            Bomberman_RespawnPlayer({_session}, {_victim})
    else:
        # Shield absorbs first hit.
        set chestplate of {_victim} to air

local function Bomberman_RespawnPlayer(session: session, p: player):
    set {_cd} to (temporary session value "respawn_cooldown" of {_session}) ? 5 seconds
    wait {_cd}
    # Guard: check if still in the minigame before teleporting — player might have disconnected.
    if {_p} is playing (minigame with id "bomberman"):
        teleport {_p} to (random element of (temporary session values "booster_locs" of {_session}))
        set gamemode of {_p} to survival
```

---

## Common patterns across all three

| Pattern | Where used | Purpose |
|---|---|---|
| `(gamemap value "X" of session) ? default` | All three | Safe read with fallback if admin hasn't configured the value |
| `temporary session value "X" of session` | All three | Per-session runtime state, auto-cleared at game end |
| `while session state is STARTED` | koth, volleyball | Self-terminating background loop |
| `stop game with reason "KEYWORD"` | All three | Structured reasons parsed in `on game stop` |
| `set winners to ...` | All three | Declarative winner assignment, broadcast handled by SkGame |
| `player is playing (minigame with id "X")` | All three | Guard: fires only in active STARTED sessions of this minigame |
| Metadata on entities | bomberman | Per-entity custom data with namespace prefix |
| Sort + find max | bomberman (deathmatch) | Common leaderboard / winner-by-score pattern |
