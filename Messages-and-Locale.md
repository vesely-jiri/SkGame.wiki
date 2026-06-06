# Messages & Locale

SkGame ships a full locale system. All player-facing strings are stored in `messages_*.yml` files, hot-reloadable without restarting the server.

---

## 1. Message Files

Default location after first server start:

```
plugins/SkGame/messages/
├── messages_en_US.yml    # English — always-present fallback
└── messages_cs_CZ.yml    # Czech (bundled)
```

Add any locale by creating `messages_<locale>.yml` in that folder and running `/skgame reload messages`. SkGame normalises the Bukkit locale string (`"cs_cz"` → `"cs_CZ"`) before lookup.

---

## 2. Locale Resolution

For every message sent to a player:

1. Look up the player's client locale (`Player.getLocale()`, normalised).
2. If no file for that locale → fall back to `en_US`.
3. If the key is missing in the matched file → fall back to `en_US`.

Override for the whole server (useful for single-language servers):

```yaml
# config.yml
messages:
  forced-locale: "cs_CZ"   # all players use this locale regardless of client setting
```

Console always uses `en_US`.

---

## 3. Placeholder Syntax

Positional `{0}`, `{1}`, `{2}`, … placeholders. **Never use `%var%` style in YAML values.**

```yaml
# messages_en_US.yml
session:
  invite:
    received: "&e{0} &7invited you to their game. Click to join."
```

In Java:

```java
Messages.send(player, "session.invite.received", inviterName);
```

In Skript:

```skript
send skgame message "session.invite.received" to event-player with arguments player's name
```

---

## 4. Key Naming Convention

```
<namespace>.<sub>.<action>
```

| Namespace | Covers |
|-----------|--------|
| `session.*` | Session lifecycle (`session.created`, `session.invite.sent`, …) |
| `lobby.*` | Lobby management (`lobby.spawn-set`) |
| `gui.*` | GUI titles and labels (`gui.main.title`, `gui.session.host-label`, …) |
| `admin.*` | Admin tooling (`admin.wand.given`, `admin.map.created`, …) |
| `command.*` | Command error replies (`command.error.no-permission`, …) |
| `report.*` | Player report flow |

---

## 5. Java API

```java
// Get formatted string (legacy § color codes)
String text = Messages.get("key", player);
String text = Messages.get("key", player, arg0, arg1);

// Get Adventure Component
Component comp = Messages.getComponent("key", player, args...);

// Send directly
Messages.send(player, "key");
Messages.send(player, "key", arg0, arg1);
Messages.send(sender, "key");   // players get their locale, console gets en_US
```

---

## 6. Skript Syntax

Both syntax forms require `MessagesModule` enabled (default: on).

### Send effect

```skript
send skgame message "key" to %players%
send skgame message "key" to %players% with [arguments] %objects%
```

Examples:

```skript
on "mygame" game start:
    send skgame message "session.game-start" to session players of event-session

on "mygame" game stop:
    set {_winner} to first element of winners of event-session
    send skgame message "session.game-stop.winner" to session members of event-session with arguments {_winner}
```

### Expression form (get string)

```skript
skgame message "key"
skgame message "key" for %player%
skgame message "key" for %player% with [arguments] %objects%
```

Example:

```skript
set {_title} to skgame message "gui.main.title" for player
```

---

## 7. Hot Reload

Reload all message files without restarting:

```
/skgame reload messages
```

Requires permission: `skgame.admin.reload` (default: op).

Hot reload must be enabled in config (default: on):

```yaml
# config.yml
messages:
  hot-reload: true
```

Also reloaded as part of `/skgame reload all`.

---

## 8. Adding a New Message Key

1. Add the key under `messages_en_US.yml` in the project source: `SkGame/src/main/resources/messages/messages_en_US.yml`.
2. Optionally add translations to other locale files.
3. Build with `./gradlew shadowJar` — message files are bundled into the JAR and extracted on first run if the file doesn't already exist.
4. Keys added to existing installed files require manual edit **or** hot reload after placing updated files in `plugins/SkGame/messages/`.

> **Note:** SkGame does **not** auto-merge new keys into already-installed message files. Use `/skgame reload messages` after placing updated files; if you want auto-merge on server start, delete the message files — they will be re-extracted from the JAR.
