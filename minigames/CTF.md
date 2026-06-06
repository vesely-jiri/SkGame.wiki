# Capture the Flag

> **Difficulty:** Intermediate | **Players:** 4+ (2v2 min) | **Teams:** Yes (Red vs Blue) | **Tags:** `team`, `pvp`

Two teams compete to steal the enemy's flag and return it to their own base. First team to reach the score limit wins. Friendly fire is blocked.

---

## How It Works

1. Teams are assigned automatically on game start (`team assignment: auto`).
2. Players are teleported to their team's spawnpoint.
3. A background loop checks every 5 ticks:
   - If a player walks near the **enemy** flag location → they pick it up (stored as `"carries_flag"` temp player value).
   - If a flag-carrier walks near their **own** base → the team scores. If they reach `score_limit`, game ends.
4. Action bar shows current score to all players. Carriers see "Carrying [color] flag! Go to your base!".
5. Friendly fire is cancelled; only enemy team members can damage each other.

---

## Skript Source (annotated)

```skript
options:
    var_prefix: game::ctf
    capture_radius: 3    # proximity distance (blocks) to pick up or score a flag
    score_limit: 3       # default captures to win; overridden by gamemap value if set

register minigame with id "ctf":
    name: "&cCapture &fthe &9Flag"
    description: "&7- Steal the enemy flag and return it to your base"
    author: "SkGame"
    icon: white banner
    min players: 4
    tags: team, pvp
    teams:
        red:
            name: "Red Team"
            icon: red wool
        blue:
            name: "Blue Team"
            icon: blue wool
    team assignment: auto   # SkGame assigns players evenly at game start; no player choice needed
    cancel events: hunger, item-drop, item-pickup
    values:
        gamemap value "red_spawnpoint":
            name: "Red team spawnpoint"
            type: a location
        gamemap value "blue_spawnpoint":
            name: "Blue team spawnpoint"
            type: a location
        gamemap value "red_flag":
            name: "Red flag location"
            type: a location
            description: "Location players walk through to pick up red flag"
        gamemap value "blue_flag":
            name: "Blue flag location"
            type: a location
        gamemap value "red_base":
            name: "Red capture base"
            type: a location
            description: "Walk here with enemy flag to score a point"
        gamemap value "blue_base":
            name: "Blue capture base"
            type: a location
        gamemap value "score_limit":
            name: "Score limit"
            type: a number
            default: 3

on "ctf" game start:
    set {_red_chestplate} to leather chestplate
    set {_blue_chestplate} to leather chestplate
    dye {_red_chestplate} red
    dye {_blue_chestplate} blue
    loop session players of event-session:
        set {_team} to skgame team of loop-player  # "skgame" prefix avoids conflict with other team addons
        if {_team} is "red":
            teleport loop-player to (gamemap value "red_spawnpoint" of event-session)
            set chestplate of loop-player to {_red_chestplate}
        else if {_team} is "blue":
            teleport loop-player to (gamemap value "blue_spawnpoint" of event-session)
            set chestplate of loop-player to {_blue_chestplate}
        set gamemode of loop-player to survival

    # Cache gamemap values into session values once — avoids YAML reads on every flag-check tick
    set temporary session value "red_flag" of event-session to (gamemap value "red_flag" of event-session)
    set temporary session value "blue_flag" of event-session to (gamemap value "blue_flag" of event-session)
    set temporary session value "red_base" of event-session to (gamemap value "red_base" of event-session)
    set temporary session value "blue_base" of event-session to (gamemap value "blue_base" of event-session)
    set temporary session value "score_limit" of event-session to (gamemap value "score_limit" of event-session) ? {@score_limit}
    Ctf_StartFlagCheck(event-session)  # flag proximity loop
    Ctf_StartScoreBar(event-session)   # HUD loop

on "ctf" game stop:
    if event-string is "WIN":
        set {_winner} to temporary session value "winning_team" of event-session
        # Filter session players to only the winning team
        set {_winners::*} to (session players of event-session) where [skgame team of input is {_winner}]
        set winners of event-session to {_winners::*}
        send "&e&lTeam %{_winner}% wins the match!" to (session players of event-session) and (session spectators of event-session)
    loop (session players of event-session) and (session spectators of event-session):
        set gamemode of loop-player to adventure
        clear loop-player's inventory

# Friendly fire prevention — same-team hits are cancelled
on damage of player:
    victim is playing (minigame with id "ctf")
    attacker is a player
    set {_v_team} to skgame team of victim
    set {_a_team} to skgame team of attacker
    if {_v_team} is {_a_team}:
        cancel event

# -----------------------------------------------------------------------

local function Ctf_StartFlagCheck(session: session):
    while (session state of {_session}) is STARTED:
        # Read cached session values — much faster than reading gamemap YAML every 5 ticks
        set {_red_flag} to temporary session value "red_flag" of {_session}
        set {_blue_flag} to temporary session value "blue_flag" of {_session}
        set {_red_base} to temporary session value "red_base" of {_session}
        set {_blue_base} to temporary session value "blue_base" of {_session}
        set {_limit} to (temporary session value "score_limit" of {_session}) ? {@score_limit}
        loop session players of {_session}:
            set {_p} to loop-player
            set {_team} to skgame team of {_p}
            set {_carrying} to temporary player value "carries_flag" of {_p}
            if {_carrying} is not set:
                # Player not carrying flag — check if they're near the enemy flag
                if {_team} is "red":
                    if {_blue_flag} is set:
                        if distance between location of {_p} and {_blue_flag} < {@capture_radius}:
                            set temporary player value "carries_flag" of {_p} to "blue"
                            send "&e%{_p}% &7picked up &9blue flag&7!" to session players of {_session}
                else if {_team} is "blue":
                    if {_red_flag} is set:
                        if distance between location of {_p} and {_red_flag} < {@capture_radius}:
                            set temporary player value "carries_flag" of {_p} to "red"
                            send "&e%{_p}% &7picked up &cred flag&7!" to session players of {_session}
            else:
                # Player IS carrying a flag — check if they're near their own base
                if {_team} is "red":
                    if {_red_base} is set:
                        if distance between location of {_p} and {_red_base} < {@capture_radius}:
                            delete temporary player value "carries_flag" of {_p}
                            # team score is the built-in SkGame team score expression
                            add 1 to team score of "red" in {_session}
                            set {_score} to team score of "red" in {_session}
                            send "&c&lRed scored! (%{_score}%/%{_limit}%)" to session players of {_session}
                            if {_score} >= {_limit}:
                                set temporary session value "winning_team" of {_session} to "red"
                                stop game of {_session} with reason "WIN"
                else if {_team} is "blue":
                    if {_blue_base} is set:
                        if distance between location of {_p} and {_blue_base} < {@capture_radius}:
                            delete temporary player value "carries_flag" of {_p}
                            add 1 to team score of "blue" in {_session}
                            set {_score} to team score of "blue" in {_session}
                            send "&9&lBlue scored! (%{_score}%/%{_limit}%)" to session players of {_session}
                            if {_score} >= {_limit}:
                                set temporary session value "winning_team" of {_session} to "blue"
                                stop game of {_session} with reason "WIN"
        wait 5 ticks

# Displays score HUD and flag-carrier reminder on action bar
local function Ctf_StartScoreBar(session: session):
    while (session state of {_session}) is STARTED:
        set {_red} to team score of "red" in {_session}
        set {_blue} to team score of "blue" in {_session}
        loop session players of {_session}:
            set {_carrying} to temporary player value "carries_flag" of loop-player
            if {_carrying} is set:
                send action bar "&eCarrying &c%{_carrying}% flag&e! Go to your base!" to loop-player
            else:
                send action bar "&cRed: %{_red}% &f| &9Blue: %{_blue}%" to loop-player
        wait 1 second
```

---

## Key Concepts Used

- **Teams** — `teams: red: / blue:` block inside `register minigame:`. `team assignment: auto` distributes players evenly without any code in `game start`.
- **`skgame team of player`** — reads the auto-assigned team string; the `skgame` prefix avoids name collision with other addon team systems.
- **`where [condition]`** — Skript's inline filter: `(session players …) where [skgame team of input is "red"]` returns only red-team members.
- **Team score** — `add 1 to team score of "red" in {_session}` / `team score of "red" in {_session}`. Not auto-reset between rounds — would need `delete team score of …` in `on game stop` for multi-round play.
- **Caching gamemap values** — `temporary session value` is a fast in-memory map. Reading it each tick is much cheaper than the `gamemap value` lookup which deserialises from YAML storage.
- **Stop reason + winner stash** — `stop game … with reason "WIN"` passes context to `on game stop` via `event-string`. The winning team is pre-stored in a session value so the stop handler can look it up.

---

## Customization Tips

- **Add flag item (visual):** Give a named banner to the player when they pick up the flag (`give {_p} 1 of red banner named "&c[Flag]"`), clear it when they score or die.
- **Flag drop on death:** Handle `on death of player` inside CTF — if `carries_flag` is set, respawn the flag at its original location.
- **More teams:** Add `green:` and `yellow:` to `teams:`, add matching gamemap values, and extend the flag check logic.
- **Score limit via session settings:** If you want the host to change score limit from the session GUI, set it via `temporary session value` in `on session settings changed`.
