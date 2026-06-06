# Commands Reference

SkGame registers two root commands: `/game` (player-facing) and `/skgame` (admin).

---

## `/game` — Player Command

Opens the main GUI when run with no arguments. If the player is already in a session, opens their session GUI instead. Only players can run `/game` — console is rejected.

| Subcommand | Usage | Permission | Description |
|-----------|-------|-----------|-------------|
| _(none)_ | `/game` | — | Open main GUI / session GUI / event GUI |
| `join` | `/game join <session-id>` | — | Join a session's lobby |
| `quickplay` | `/game quickplay [tag\|cancel]` | — | Queue for any available session (optionally filter by tag) |
| `rejoin` | `/game rejoin <session-id>` | — | Rejoin a session you previously left |
| `spectate` | `/game spectate <session-id>` | `skgame.spectate` | Join a running session as spectator |
| `profile` | `/game profile [player]` | `skgame.profile` (self) / `skgame.profile.others` (others) | Open player profile GUI |
| `history` | `/game history [player]` | — (self) / `skgame.history.others` (others) | Open game history GUI |
| `invite` | `/game invite <player>` | host only | Invite a player (session must be INVITE_ONLY visibility) |
| `uninvite` | `/game uninvite <player>` | host only | Revoke an invite |
| `kick` | `/game kick <player>` | host only | Kick a member from your session |
| `ban` | `/game ban <player>` | host only | Ban a member from your session |
| `unban` | `/game unban <player>` | host only | Unban a player from your session |
| `report` | `/game report <player> <reason...>` | `skgame.report` | Submit a report; notifies players with `skgame.report.notify` |
| `admin` | `/game admin` | `skgame.admin` | Open the admin GUI |

### Notes

- `invite` / `uninvite` / `kick` / `ban` / `unban` are only shown in tab-complete when the sender **is the session host**.
- `unban` only appears in tab-complete when the session has at least one banned entry.
- `report` has a per-player cooldown (default 60 s, configurable via `report.cooldown-seconds` in `config.yml`).
- Lobby spawn is set via the Admin GUI (admin button → "Set lobby spawn") or via Skript: `set lobby spawn to location of player`. There is **no `/game setlobby` or `/skgame setlobby` command**.

---

## `/skgame` — Admin Command

Can be run by players and console.

| Subcommand | Usage | Permission | Description |
|-----------|-------|-----------|-------------|
| `info` | `/skgame info` | `skgame.info` | Show plugin version, Skript version, loaded modules, minigame count, session counts |
| `info` (extended) | `/skgame info` | `skgame.info.extended` | Adds uptime, maintenance state, lobby spawn, database stats, update availability |
| `reload` | `/skgame reload <target>` | `skgame.admin.reload` | Reload subsystems (see targets below) |
| `maintenance` | `/skgame maintenance <on\|off\|status>` | `skgame.admin` | Toggle maintenance mode; kicks non-admin players while on |
| `stats` | `/skgame stats reset <player> [minigame] [confirm]` | `skgame.admin` | Delete a player's stored game results from the database |
| `panel` | `/skgame panel` | `skgame.admin` | Open the admin panel GUI (player only) |
| `minigame` | `/skgame minigame <enable\|disable> <id>` | `skgame.admin` | Enable or disable a registered minigame at runtime |
| `debug` | `/skgame debug <minigame-id> <on\|off\|status>` | `skgame.admin` | Toggle per-minigame debug logging |
| `perf` | `/skgame perf` | `skgame.admin` | Print performance counters |

### Reload targets

```
/skgame reload all        # config + messages + storage
/skgame reload config     # config.yml only
/skgame reload messages   # all messages_*.yml files
/skgame reload storage    # minigames.yml + maps.yml
/skgame reload scripts    # dispatches: skript reload skgame
```

### Maintenance mode

While maintenance is on:
- New players joining the server are kicked (message from `command.maintenance.enabled-summary`).
- Already-online non-admin players receive a warning but are **not force-kicked** — sessions continue.
- `ExprMaintenanceMode` lets scripts check `maintenance mode is on/off`.

```skript
on main gui opening:
    if maintenance mode is on:
        cancel event
        send "&cServer is under maintenance." to event-player
```

### Stats reset

Two-step confirmation for safety:

```
/skgame stats reset Steve          # shows count + asks to add "confirm"
/skgame stats reset Steve confirm  # deletes all of Steve's results

/skgame stats reset Steve koth confirm   # delete only Steve's "koth" results
```

Requires `modules.database.enabled: true` in `config.yml`.

---

## Permissions Summary

| Permission | Default | Scope |
|-----------|---------|-------|
| `skgame.admin` | op | Admin GUI, `/skgame` admin subcommands, admin wand |
| `skgame.admin.reload` | op | `/skgame reload` |
| `skgame.spectate` | op | `/game spectate` |
| `skgame.profile` | true | `/game profile` (own profile) |
| `skgame.profile.others` | op | `/game profile <name>` |
| `skgame.history.others` | op | `/game history <name>` |
| `skgame.report` | true | `/game report` |
| `skgame.report.notify` | op | Receive report notifications in-game |
| `skgame.info` | true | `/skgame info` |
| `skgame.info.extended` | op | Extended `/skgame info` output |
