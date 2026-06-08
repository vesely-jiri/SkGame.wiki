# Admin Setup Guide

This page is for **server administrators** who want to configure SkGame maps, lobby, and server settings. No Skript knowledge required — all admin tasks are done in-game via GUI or commands.

---

## 1. Installation

1. Download `SkGame.jar` from the [releases page](https://github.com/vesely-jiri/SkGame/releases).
2. Drop it into `plugins/`.
3. Ensure **Skript 2.13+** is also installed.
4. Restart the server.

Bundled minigames (Bomberman, KOTH, Spleef, CTF, Volleyball, Parkour) are automatically copied to `plugins/Skript/scripts/skgame/minigames/` on first start.

---

## 2. Set the Lobby Spawn

The lobby spawn is where players are teleported after a game ends.

1. Stand at the location you want as the lobby.
2. Open `/game admin` → click the **Settings** button (compass icon).
3. Click **Set lobby spawn** — your current location is saved.

The lobby spawn is stored in `plugins/SkGame/config.yml` under `lobby:`.

---

## 3. Create a Map

A **map** is a named arena that minigames are played on.

1. `/game admin` → click **Create Map**
2. Type a map id (lowercase, no spaces — e.g. `arena1`) in chat
3. The map appears in the list

### Set the map region

The region defines the play area used for entity cleanup and area checks.

1. Click the map → **Edit region**
2. You receive a **wand item** (red concrete block)
3. Left-click a block to set **position 1**, right-click to set **position 2**
4. Type `save` in chat to confirm, or `cancel` to abort
5. Drop the wand to exit edit mode without saving

### Assign a minigame to the map

One map can support multiple minigames.

1. Click the map → **Map Minigames**
2. Click a minigame to assign/unassign it
3. A map needs at least one minigame assigned before sessions can use it

### Fill gamemap values

Each minigame declares config keys that you must fill per-map (e.g. spawn points, regions, limits).

1. Click the map → **Map Minigames** → click the assigned minigame → **Gamemap Values**
2. Each key shows its name, type, and description
3. Click a key to set its value:
   - **Location** — you enter wand mode; set pos1/pos2 or stand at the point and type `save`
   - **Region** — wand mode for two corners
   - **Number / Text** — type the value in chat
   - **Plural values** — a list GUI appears; use `[+]` to add entries

Values are saved to `plugins/SkGame/storage/maps.yml`.

---

## 4. Permissions

Grant these permissions to the appropriate groups:

| Permission | Default | What it allows |
|-----------|---------|---------------|
| `skgame.admin` | op | Admin GUI (`/game admin`), admin wand, admin subcommands |
| `skgame.admin.reload` | op | `/skgame reload` |
| `skgame.spectate` | op | `/game spectate <session>` |
| `skgame.profile` | true | `/game profile` (own profile) |
| `skgame.profile.others` | op | `/game profile <other>` |
| `skgame.report` | true | `/game report` |
| `skgame.report.notify` | op | Receive report alerts in chat |
| `skgame.info` | true | `/skgame info` |
| `skgame.info.extended` | op | Uptime, DB stats, update check in `/skgame info` |

---

## 5. Maintenance Mode

Maintenance mode prevents new sessions from starting. Existing sessions continue until they finish naturally.

```
/skgame maintenance on      # enable
/skgame maintenance off     # disable
/skgame maintenance status  # check current state
```

When all sessions end while maintenance is on, all online admins receive a notification.

---

## 6. Reload Subsystems

After editing config or message files, reload without restarting:

```
/skgame reload all        # everything
/skgame reload config     # config.yml
/skgame reload messages   # messages_*.yml files
/skgame reload storage    # minigames.yml + maps.yml
/skgame reload scripts    # Skript reload (reloads minigame .sk files)
```

---

## 7. Admin Panel

`/skgame panel` (or `/game admin` → **Admin Panel**) shows all active sessions with force-start, force-end, and disband buttons for each.

---

## 8. key config.yml Options

Located at `plugins/SkGame/config.yml`:

| Key | Default | Description |
|-----|---------|-------------|
| `session.idle-disband-timeout` | `600` | Seconds before an idle LOBBY session is disbanded |
| `session.post-game.window-seconds` | `0` | Pause between rounds (multi-round games) |
| `arena.cleanup.entities` | `true` | Remove mobs from arena on game end |
| `arena.cleanup.dropped-items` | `true` | Remove dropped items from arena on game end |
| `report.cooldown-seconds` | `60` | Cooldown between reports per player |
| `messages.hot-reload` | `true` | Allow `/skgame reload messages` |
| `messages.forced-locale` | _(none)_ | Force all players to this locale (e.g. `cs_CZ`) |

---

## 9. Troubleshooting

**Players can't create sessions:**
- Check `maintenance mode` isn't on (`/skgame maintenance status`)
- Ensure at least one minigame is registered (`/skgame info`)
- Ensure at least one map is configured with a minigame assigned and gamemap values filled

**Teleport to lobby doesn't work after game:**
- Make sure lobby spawn is set (step 2 above)
- Bundled minigames teleport automatically; custom scripts must call `teleport players of event-session to lobby` in their `on game stop:` handler

**Map region not working:**
- Region must have both corners set via the admin wand
- Check that the world loaded correctly (`/skgame info` shows lobby spawn world)

**Minigame doesn't appear in session GUI:**
- The minigame script must be loaded by Skript (`/sk reload all`)
- `/skgame info` lists all registered minigames — if missing, check the script for errors
