# Bomberman

> **Difficulty:** Advanced | **Players:** 2–9 | **Teams:** No (FFA)

Players pick up TNT items from booster drops and throw or place them. Two gamemodes: **elimination** (one life, last alive wins) or **deathmatch** (respawn, most kills when timer ends wins). Chestplate acts as a shield — absorb one hit before being eliminated.

---

## How It Works

1. Players spawn at booster locations (which are also item drop points).
2. On game start, drops charge all locations with random items; a loop then spawns one random item somewhere every `spawn_rate`.
3. Players collect TNT types (common/uncommon/rare/legendary) and speed boots or mines.
4. When TNT explodes (primed or triggered mine), a type-specific explosion function runs — hitting players calls `Bomberman_EliminatePlayer`.
5. Elimination mode: switch eliminated players to spectator gamemode; last survivor in survival wins.
6. Deathmatch mode: dead players respawn after a cooldown; game ends by timer; highest kill count wins.

---

## Skript Source (annotated)

```skript
options:
    var_prefix: game::bomberman
    common_radius: 5
    rare_radius: 5
    legendary_radius: 7
    uncommon_range: 10
    legendary_range: 15
    startup_time: 5          # countdown before game goes "live"
    player_eliminated: "&cPlayer %{_victim}% has been eliminated by %{_attacker}%"
    shield_destroyed: "&cYour shield has been destroyed!"

register new minigame with id "bomberman":
    # "register new minigame" is an alias for "register minigame" — both work
    name: "&cBomberMan"
    icon: TNT
    min players: 2
    cancel events: hunger, item-drop     # hunger prevented; item-drop blocked (TNT can't be dropped manually)
    values:
        gamemap value "gamemode":
            name: "Gamemode"
            type: a text
            default: "elimination"
            description: "Gamemode: 'elimination' (one life, last alive wins) or 'deathmatch' (respawn, most kills when timer ends wins)"
        gamemap value "respawn_cooldown":
            name: "Respawn cooldown"
            type: a timespan
            default: 5 seconds
            description: "How long it takes a player to respawn after death in deathmatch mode"
        gamemap value "spawn_rate":
            name: "Item spawn rate"
            type: a timespan
            default: 5 ticks
        gamemap value "deathmatch_timer":
            name: "Deathmatch playtime"
            type: a timespan
            default: 1 minute
        gamemap value "booster_spawnpoints":
            name: "Booster spawnpoints"
            type: a location
            plurality: plural              # players start here AND items spawn here
        gamemap value "arena":
            name: "Arena region"
            type: a region
            description: "Playable area — used to clean up mines at game end"

on "bomberman" game start:
    set {_loc::*} to gamemap values "booster_spawnpoints" of event-session
    set {_mode} to (gamemap value "gamemode" of event-session) ? "elimination"
    # Validate mode string — fall back to elimination if admin set an invalid value
    if {_mode} is not "elimination":
        if {_mode} is not "deathmatch":
            send "[Bomberman] Invalid gamemode '%{_mode}%' on session %event-session%, falling back to elimination" to console
            set {_mode} to "elimination"
    set {_rate} to (gamemap value "spawn_rate" of event-session) ? 5 ticks
    set {_timer} to (gamemap value "deathmatch_timer" of event-session) ? 1 minute
    set {_cd} to (gamemap value "respawn_cooldown" of event-session) ? 5 seconds
    # Cache all runtime config in session values — avoids YAML reads during game
    set temporary session value "gamemode" of event-session to {_mode}
    set temporary session value "respawn_cooldown" of event-session to {_cd}
    set temporary session values "booster_locs" of event-session to {_loc::*}   # plural form for list
    # Round-robin teleport — shuffle prevents same player always getting slot 1
    loop shuffled session players of event-session:
        add 1 to {_n}
        teleport loop-value to {_loc::%{_n}%}
        set gamemode of loop-value to survival
        reset {_n} if {_n} is size of {_loc::*}
    # Visual countdown using XP bar (counts down from startup_time to 0)
    loop reversed {@startup_time} times:
        set level of (session players of event-session) to loop-value - 1
        if loop-value <= 3:
            play sound "minecraft:entity.experience_orb.pickup" to session players of event-session
        wait 1 second
    # Start continuous item spawning loop
    Bomberman_StartSpawningDrops(event-session, {_rate}, {_loc::*})
    if {_mode} is "deathmatch":
        Bomberman_StartTimer(event-session, {_timer})

on "bomberman" game stop:
    set {_arena} to gamemap value "arena" of event-session
    if {_arena} is set:
        # Remove mines (pressure plates) left on the arena floor
        loop (blocks in {_arena}) where [input is polished blackstone pressure plate]:
            set loop-block to air
    # SkGame auto-clears TNT entities via arena.cleanup config — no manual entity loop needed
    set {_p::*} to Bomberman_GetPlayingPlayers(event-session)
    if event-string is "WIN":
        set winners of event-session to {_p::1}   # last survivor
    else if event-string is "TIMEOUT":
        # Sort by kill count — highest kills wins
        loop {_p::*}:
            set {_v} to (temporary session value "players::%loop-value%::points" of event-session) ? 0
            add loop-value to {_player-list::*}
            set {_players::%loop-value%} to {_v}
        sort {_player-list::*} in descending order based on {_players::%input%}
        set {_kills} to {_players::%{_player-list::1}%}
        set winners of event-session to {_player-list::1}
        send "&e%{_player-list::1}% &7- &e%{_kills}% kills" to (session players of event-session) and (session spectators of event-session)

#----------------------------------------------------------------------
# Item probability table — built once on script load, reused every spawn

on script load:
    delete {{@var_prefix}::probabilities::*}
    # Each item gets a rarity (chance) weight
    set {{@var_prefix}::items::extra_life} to netherite chestplate named "&cExtra life"
    set {{@var_prefix}::items::extra_life::chance} to 5
    set {{@var_prefix}::items::mine} to polished blackstone pressure plate named "&cMine"
    set {{@var_prefix}::items::mine::chance} to 10
    set {{@var_prefix}::items::speed_boots} to 1 of netherite boots named "&5Speedos"
    set {{@var_prefix}::items::speed_boots::chance} to 10
    set {{@var_prefix}::items::common_tnt} to 1 of tnt named "&2Common TNT"
    set {{@var_prefix}::items::common_tnt::chance} to 30
    set {{@var_prefix}::items::common_tnt::fuse} to 60
    set {{@var_prefix}::items::uncommon_tnt} to 1 of tnt named "&aUncommon TNT"
    set {{@var_prefix}::items::uncommon_tnt::chance} to 25
    set {{@var_prefix}::items::uncommon_tnt::fuse} to 40
    set {{@var_prefix}::items::rare_tnt} to 1 of tnt named "&5Rare TNT"
    set {{@var_prefix}::items::rare_tnt::chance} to 15
    set {{@var_prefix}::items::rare_tnt::fuse} to 40
    set {{@var_prefix}::items::legendary_tnt} to 1 of tnt named "&cLegendary TNT"
    set {{@var_prefix}::items::legendary_tnt::chance} to 5
    set {{@var_prefix}::items::legendary_tnt::fuse} to 30
    # Build weighted probability table: find smallest chance → normalise all others
    loop {{@var_prefix}::items::*}:
        set {_v} to {{@var_prefix}::items::%loop-index%::chance}
        set {_s} to {_v} if ({_s} ? infinity value) > {_v}
    # Each item ID appears N times in the table proportional to its weight
    loop {{@var_prefix}::items::*}:
        loop ceil({{@var_prefix}::items::%loop-index%::chance}/{_s}) times:
            add loop-index to {{@var_prefix}::probabilities::*}

#----------------------------------------------------------------------

local function Bomberman_GetGamemode(session: session) :: string:
    return (temporary session value "gamemode" of {_session}) ? "elimination"

local function Bomberman_StartTimer(session: session, timer: timespan):
    while (session state of {_session}) is STARTED:
        if {_timer} <= (loop-iteration * 1 second):
            stop game of {_session} with reason "TIMEOUT"
        wait 1 second

# Only players in survival gamemode count as "playing" (spectators excluded)
local function Bomberman_GetPlayingPlayers(session: session) :: players:
    return (session players of {_session}) where [gamemode of input is survival]

local function Bomberman_GetFuseTime(type: string) :: integer:
    return {{@var_prefix}::items::%{_type}%::fuse}

local function Bomberman_GetRandomItemIndex() :: string:
    return random element of {{@var_prefix}::probabilities::*}

local function Bomberman_RespawnPlayer(session: session, p: player):
    set {_cd} to (temporary session value "respawn_cooldown" of {_session}) ? 5 seconds
    wait {_cd}
    if {_p} is playing (minigame with id "bomberman"):
        set {_l::*} to temporary session values "booster_locs" of {_session}
        teleport {_p} to (random element of {_l::*})
        set gamemode of {_p} to survival

local function Bomberman_AddPoint(session: session, p: player):
    play sound "minecraft:entity.experience_orb.pickup" to {_p}
    set {_v} to (temporary session value "players::%{_p}%::points" of {_session}) ? 0
    set temporary session value "players::%{_p}%::points" of {_session} to ({_v} + 1)
    set (level of {_p}) to ({_v} + 1)   # show kill count on XP bar

# "charge" mode: spawn at every location; "random" mode: spawn at one random location
local function Bomberman_SpawnDrops(mode: string, l: locations):
    if {_mode} is "charge":
        loop {_l::*}:
            set {_index} to Bomberman_GetRandomItemIndex()
            set {_i} to {{@var_prefix}::items::%{_index}%}
            if {_i} is a tnt:
                set string tag "{@var_prefix};type" of (custom nbt of {_i}) to {_index}   # encode type into NBT
            drop {_i} at loop-value without velocity
    else if {_mode} is "random":
        set {_l} to random element of {_l::*}
        set {_index} to Bomberman_GetRandomItemIndex()
        set {_i} to {{@var_prefix}::items::%{_index}%}
        if {_i} is a tnt:
            set string tag "{@var_prefix};type" of (custom nbt of {_i}) to {_index}
        drop {_i} at {_l} without velocity

local function Bomberman_StartSpawningDrops(session: session, rate: timespan, locs: locations):
    Bomberman_SpawnDrops("charge", {_locs::*})   # initial flood at game start
    while session state of {_session} is STARTED:
        set {_cur::*} to temporary session values "booster_locs" of {_session}
        Bomberman_SpawnDrops("random", {_cur::*})
        wait {_rate}

local function Bomberman_EliminatePlayer(victim: player, attacker: player):
    set {_session} to session of {_victim}
    if invulnerability time of {_victim} is not 0 ticks:
        stop   # iframes prevent double-kill from same explosion
    set invulnerability time of {_victim} to 2 ticks
    if chestplate of {_victim} is air:
        # No shield — player is out
        set (gamemode of {_victim}) to spectator
        set {_v} to (temporary session value "players::%{_victim}%::deaths" of {_session}) ? 0
        set temporary session value "players::%{_victim}%::deaths" of {_session} to {_v} + 1
        play sound "minecraft:entity.player.hurt" at {_victim}
        send {@player_eliminated} to (session players of {_session}) and (session spectators of {_session})
        if {_victim} is not {_attacker}:           # no self-kill points
            Bomberman_AddPoint({_session}, {_attacker})
        if Bomberman_GetGamemode({_session}) is "elimination":
            if size of Bomberman_GetPlayingPlayers({_session}) is 1:
                stop game of {_session} with reason "WIN"
            else if size of Bomberman_GetPlayingPlayers({_session}) is 0:
                stop game of {_session} with reason "NO_PLAYERS"
        else if Bomberman_GetGamemode({_session}) is "deathmatch":
            Bomberman_RespawnPlayer({_session}, {_victim})
    else:
        # Shield (chestplate) absorbs first hit
        send action bar {@shield_destroyed} to {_victim}
        play sound "minecraft:item.shield.break" with pitch 1 at {_victim}
        set chestplate of {_victim} to air

# Explosion functions — each implements a different blast shape

local function Bomberman_CommonExplode(l: location, attacker: player, radius: integer = {@common_radius}):
    loop (blocks in radius {_radius} of {_l}) where [input is not air]:
        add loop-block to {_blocks::*}
    draw 2 explosion particles at {_blocks::*}
    draw 2 poof particles at {_blocks::*}
    loop players in radius {_radius} of {_l}:
        gamemode of loop-player is not spectator
        Bomberman_EliminatePlayer(loop-player, {_attacker})

local function Bomberman_UncommonExplode(l: location, attacker: player, range: integer = {@uncommon_range}):
    # Cross-shaped blast: 4 cardinal directions in a line up to {range} blocks
    loop vector({_range},0,0) and vector(0,0,{_range}) and vector({_range}*-1,0,0) and vector(0,0,{_range}*-1):
        loop blocks from {_l} to ({_l} ~ loop-value):
            if loop-block is air:
                add loop-block to {_blocks::*}
                add (players in radius 1 of loop-block) to {_players::*}
            else:
                stop loop   # solid block stops the ray
    draw 2 explosion particles at {_blocks::*}
    draw 2 poof particles at {_blocks::*}
    loop {_players::*}:
        Bomberman_EliminatePlayer(loop-value, {_attacker})

local function Bomberman_RareExplode(l: location, attacker: player):
    Bomberman_CommonExplode({_l}, {_attacker}, {@rare_radius})

local function Bomberman_LegendaryExplode(l: location, attacker: player):
    # Legendary = spherical + cross combined
    Bomberman_CommonExplode({_l}, {_attacker}, {@legendary_radius})
    Bomberman_UncommonExplode({_l}, {_attacker}, {@legendary_range})

# Dispatch to the correct explosion function based on TNT type stored in metadata
local function Bomberman_ExecuteAbility(e: entity):
    set {_t} to metadata tag "{@var_prefix};type" of {_e}
    set {_a} to metadata tag "{@var_prefix};owner" of {_e}
    create fake explosion at {_e}
    play sound "minecraft:entity.generic.explode" at {_e}
    set {_l} to location of (block at {_e})
    if {_t} is "common_tnt":
        Bomberman_CommonExplode({_l}, {_a})
    else if {_t} is "uncommon_tnt":
        Bomberman_UncommonExplode({_l}, {_a})
    else if {_t} is "rare_tnt":
        Bomberman_RareExplode({_l}, {_a})
    else if {_t} is "legendary_tnt":
        Bomberman_LegendaryExplode({_l}, {_a})

# Intercept vanilla TNT explosion — run custom logic instead
on explode:
    event-entity is a tnt
    metadata tag "{@var_prefix};type" of event-entity is set   # only handle SkGame-tagged TNT
    cancel event
    Bomberman_ExecuteAbility(event-entity)

on rightclick with tnt:
    player is playing (minigame with id "bomberman")
    set {_t} to string tag "{@var_prefix};type" of (custom nbt of event-item)
    if {_t} is set:
        cancel event
        make player swing hand
        if {_t} is "rare_tnt" or "legendary_tnt":
            shoot (primed tnt) from player with speed 2   # throw rare/legendary
            set {_e} to last shot primed tnt
            remove 1 of (tool of player) from (tool of player)
        else:
            event-block is set
            block at (event-block ~ vector(0,1,0)) is air
            spawn (primed tnt) at event-block ~ vector(0,1,0)   # place common/uncommon on ground
            set {_e} to last spawned primed tnt
            remove 1 of (tool of player) from (tool of player)
        set short tag "fuse" of (nbt of {_e}) to Bomberman_GetFuseTime({_t})
        set metadata tag "{@var_prefix};type" of {_e} to {_t}
        set metadata tag "{@var_prefix};owner" of {_e} to player   # track who threw it

on damage of player:
    victim is playing (minigame with id "bomberman")
    cancel event   # all damage handled by Bomberman_EliminatePlayer instead

on pickup:
    player is playing (minigame with id "bomberman")
    event-item is {{@var_prefix}::items::speed_boots}
    if (items of inventory of player) contains event-item:
        cancel event   # prevent duplicating speed_boots
        delete event-dropped item

on armor change:
    player is playing (minigame with id "bomberman")
    new armor item is {{@var_prefix}::items::speed_boots}
    # Speed buff lasts as long as player wears the boots; re-applies each second
    while (boots of player) is netherite boots:
        player is playing (minigame with id "bomberman")
        apply speed 1 to player for 2 seconds
        wait 1 second

on place:
    player is playing (minigame with id "bomberman")
    1 of (tool of player) is {{@var_prefix}::items::mine}
    set metadata tag "{@var_prefix};attacker" of event-block to player   # remember who placed this mine

on pressure plate:
    player is playing (minigame with id "bomberman")
    set {_a} to metadata tag "{@var_prefix};attacker" of event-block
    if {_a} is set:
        create fake explosion at event-block
        play sound "minecraft:entity.generic.explode" at event-block
        cancel event
        set (block at event-location) to air
        push player (vector from event-block to player) at speed 1
        Bomberman_EliminatePlayer(player, {_a})
```

---

## Key Concepts Used

- **Custom NBT on items** — `string tag "{@var_prefix};type" of (custom nbt of {_i})` marks items so they can be identified later when placed or exploded. Metadata on entities (`metadata tag … of entity`) serves the same purpose for primed TNT.
- **Weighted probability table** — built once in `on script load` and reused per spawn. The table contains item ID strings in proportion to their weight, so `random element of` gives correct odds.
- **`on script load`** — runs when the Skript loads/reloads. Good for initialising data that doesn't belong inside a session.
- **Invulnerability frames** — `invulnerability time of player` prevents double-hit from a single explosion.
- **SkGame arena cleanup** — the `arena` gamemap value's region is used by SkGame itself (`arena.cleanup.entities`, `arena.cleanup.primed-tnt`) to clear TNT entities when the game ends. The script only needs to clean up placed mines (pressure plates).
- **Dual gamemode via `temporary session value "gamemode"`** — the same registration block supports two modes. Mode is read once at game start and cached.

---

## Customization Tips

- **Add a new TNT type:** Add an entry to `{{@var_prefix}::items::new_type}` and `::chance` in `on script load`, write a `Bomberman_NewTypeExplode` function, and handle it in `Bomberman_ExecuteAbility`.
- **Change rarity weights:** Adjust the `::chance` values. Higher = more common; the probability table normalises them automatically.
- **Cap players per session:** Add `max players: 9` to the `register minigame:` block.
- **Team deathmatch:** Add `teams: red: / blue:`, assign team-colored chestplates in `game start`, and check `skgame team of {_victim} is skgame team of {_attacker}` before awarding points.
