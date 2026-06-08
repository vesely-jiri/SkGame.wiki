# SkGame

SkGame is a Skript addon for Paper 1.21+ that provides a multi-instance minigame framework. It handles sessions, maps, regions, scoreboards, and player lifecycle — you write the game logic in `.sk` scripts. Multiple games can run simultaneously on the same server.

---

## Requirements

| Dependency | Version |
|------------|---------|
| Paper | 1.21+ |
| Skript | 2.13+ |
| Java | 21 |
| SkBee _(optional)_ | any — adds SkBee bound region support |
| WorldGuard _(optional)_ | 7.x — adds WorldGuard region support |

## Installation

1. Download `SkGame.jar` from the releases page.
2. Place it in `plugins/`.
3. Restart the server.
4. Bundled minigame scripts are installed automatically to `plugins/Skript/scripts/skgame/minigames/`.
5. Set a lobby spawn via `/game admin` → **Set lobby spawn**.

---

## Wiki Pages

| Page | Contents |
|------|----------|
| **[[Quick-Start]]** | Register your first minigame in 10 minutes |
| **[[Core-Concepts]]** | MiniGame, GameMap, Session, GamePlayer — how it all fits together |
| **[[API-Reference]]** | Complete Skript syntax reference — all effects, expressions, conditions, events, sections |
| **[[Events-Reference]]** | All events with event-values and cancellable flag |
| **[[Custom-Values]]** | Per-session and per-player custom values — declaration and use |
| **[[Team-API]]** | Team setup, assignment, and scoring |
| **[[Score-API]]** | Player and team score tracking |
| **[[Messages-and-Locale]]** | Localization system, message keys, and hot-reload |
| **[[Commands-Reference]]** | All `/game` and `/skgame` commands with permissions |
| **[[Bundled-Minigames]]** | Bomberman, KOTH, Spleef, CTF, Volleyball — usage and customization |
| **[[Admin-Setup]]** | Server admin guide — map setup, lobby, maintenance (no Skript knowledge needed) |

---

## Core concepts in 60 seconds

**MiniGame** — a game type definition. Registered once on script load with a unique id, display name, and optional custom value schema for per-map configuration.

**GameMap** — a physical arena. Admins configure it in-game via `/game admin`, assign a minigame to it, set its region via wand, and fill in gamemap values (spawn points, limits, etc.).

**Session** — a running game instance. Created by a player, holds lobby members, transitions through states (`LOBBY → STARTING → STARTED → LOBBY`). Multiple sessions can run simultaneously.

**GamePlayer** — per-player state inside a session: custom values, score, team.

---

## 30-second example

```skript
register minigame with id "mygame":
    name: "My Game"
    min players: 2

on "mygame" game start:
    loop session players of event-session:
        reset loop-player for game
        teleport loop-player to lobby spawn

on "mygame" game stop:
    teleport players of event-session to lobby
```

→ **[[Quick-Start|Full walkthrough]]**

---

## Getting help

- [GitHub Issues](https://github.com/vesely-jiri/SkGame/issues)
- [Skript Discord](https://discord.gg/skript) — `#third-party-addons`
