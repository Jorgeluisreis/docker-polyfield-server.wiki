# Environment Variables

This document describes all environment variables you can use to configure your Polyfield server container.

## Quick Reference

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `TZ` | No | Container default | Timezone for logs and scheduling |
| `region` | Yes | — | Server description in server list |
| `starting_port` | Yes | — | UDP port for game traffic |
| `username` | Yes | — | Host player name in scoreboard |
| `LOG_MONITOR_ENABLED` | No | `false` | Enable real-time log monitoring |
| `LOG_TO_STDOUT` | No | `false` | Mirror filtered logs to container stdout |
| `LOG_SERVER_ERRORS` | No | `false` | Append detected Unity/.NET server errors to `server_errors.log` |
| `LOG_EVENTS` | No | `DEFAULT` | Which events to persist in per-map logs |
| `RAW_LOG_RETENTION` | No | `0` | Number of previous raw server logs to retain after each relaunch |
| `RESTART_ENABLED` | No | `false` | Enable scheduled restarts |
| `RESTART_AT_HOUR` | No | — | Daily restart time (HH or HH:MM) |
| `RESTART_INTERVAL_HOURS` | No | — | Restart interval in hours (1-24) |
| `PRESERVE_DATA_ON_UPDATE` | No | `true` | Preserve banned-users.txt, editor/ and logs/ during updates |
| `anti_cheat` | No | `enabled` | Enable server-side anti-cheat |
| `weather_override` | No | `none` | Force specific weather type |
| `optimize_network` | No | `true` | Enable network optimizations |

---

## General Configuration

### `TZ`

**Type:** String  
**Required:** No  
**Default:** Container timezone (server timezone)  
**Example:** `America/Sao_Paulo`, `UTC`, `Europe/London`

Sets the timezone for the container. This affects log timestamps and restart scheduling. When `RESTART_ENABLED=true`, the timezone defined here is used for `RESTART_AT_HOUR`. If not defined, the server timezone is used. Use standard IANA timezone names.

```yaml
environment:
  - TZ=America/Sao_Paulo
```

### `anti_cheat`

**Type:** String  
**Required:** No  
**Default:** `enabled`  
**Options:** `enabled`, `disabled`

Enable or disable the built-in anti-cheat system.

```yaml
environment:
  - anti_cheat=enabled
```

### `weather_override`

**Type:** String  
**Required:** No  
**Default:** `none`  
**Options:** `none`, `random`, `clear`, `rain`, `snow`

Forces a specific weather type for the match.

```yaml
environment:
  - weather_override=clear
```

### `optimize_network`

**Type:** Boolean  
**Required:** No  
**Default:** `true`  
**Options:** `true`, `false`

Enables internal network optimizations for better performance.

```yaml
environment:
  - optimize_network=true
```

---

## Server Configuration

These variables control the game server behavior. **Required variables** must be set or the container will fail to start.

**Note:** If optional variables are not specified in your `docker-compose.yml`, the system will automatically use predefined default values.

### `region` *(required)*

**Type:** String  
**Required:** Yes  
**Example:** `USA - East`, `Europe - France`

The server description displayed in the server list. This is what players see when browsing for servers. Commonly used to indicate where the server is hosted.

```yaml
environment:
  - region=Brazil
```

### `starting_port` *(required)*

**Type:** Integer (1-65535)  
**Required:** Yes  
**Example:** `7777`

The UDP port the server listens on. Must match the port exposed in your `docker-compose.yml`. Make sure to verify the port is available, open, and can be used before starting the server.

```yaml
environment:
  - starting_port=7777
ports:
  - "7777:7777/udp"
```

### `username` *(required)*

**Type:** String  
**Required:** Yes  
**Example:** `Host`

The host player name that will appear in the scoreboard.

```yaml
environment:
  - username=Host
```

### `platforms`

**Type:** Comma-separated list  
**Required:** No  
**Default:** `Android,IPhonePlayer`  
**Options:** `Android`, `IPhonePlayer`, `StandaloneWindows`, `StandaloneLinux`

Client platforms allowed to connect. Most servers use the default.

```yaml
environment:
  - platforms=Android,IPhonePlayer
```

### `admin_code`

**Type:** Integer  
**Required:** No  
**Default:** *(empty)*  
**Example:** `123456`

The code players use to gain admin privileges. Leave empty to disable admin access.

```yaml
environment:
  - admin_code=123456
```

### `allow_votekick`

**Type:** Boolean  
**Required:** No  
**Default:** `true`  
**Options:** `true`, `false`

Allow players to vote to kick other players.

```yaml
environment:
  - allow_votekick=true
```

### `allow_flycam`

**Type:** Boolean  
**Required:** No  
**Default:** `false`  
**Options:** `true`, `false`

Allow admin fly camera mode.

```yaml
environment:
  - allow_flycam=false
```

### `match_map`

**Type:** Comma-separated list  
**Required:** No  
**Default:** `Normandy`  
**Example:** `Normandy`

Maps in the rotation. Server will cycle through these maps. If not specified, the default map `Normandy` is used. To add custom maps, place the map folders in `editor/` where the folder name matches the map name.

```yaml
environment:
  - match_map=Normandy
```

### `match_type`

**Type:** Comma-separated list  
**Required:** No  
**Default:** `conquest,team death-match`  
**Options:** `conquest`, `team death-match`, `capture the flag`

Game modes available on the server.

```yaml
environment:
  - match_type=conquest,team death-match
```

### `max_ping`

**Type:** Integer (1-300)  
**Required:** No  
**Default:** `300`

Maximum allowed ping in milliseconds. Players with higher ping will be kicked.

```yaml
environment:
  - max_ping=250
```

### `max_players`

**Type:** Integer (1-64)  
**Required:** No  
**Default:** `64`

Maximum number of players allowed on the server.

```yaml
environment:
  - max_players=64
```

### `max_bots`

**Type:** Integer (0-64)  
**Required:** No  
**Default:** `0`

Number of AI bots to add to the game.

```yaml
environment:
  - max_bots=0
```

### `max_score`

**Type:** Integer (1-2000)  
**Required:** No  
**Default:** `500`

Score limit to win the match.

```yaml
environment:
  - max_score=500
```

### `max_time`

**Type:** Integer (1-120)  
**Required:** No  
**Default:** `15`

Match time limit in minutes.

```yaml
environment:
  - max_time=20
```

### `wait_time`

**Type:** Integer (1-15)  
**Required:** No  
**Default:** `15`

Wait time in seconds before starting a match.

```yaml
environment:
  - wait_time=15
```

### `max_vehicle`

**Type:** Integer (0-10)  
**Required:** No  
**Default:** `4`

Maximum number of vehicles on the map.

```yaml
environment:
  - max_vehicle=4
```

### `damage_factor`

**Type:** Integer (1-3)  
**Required:** No  
**Default:** `1`

Damage multiplier. `1` = normal, `2` = double damage, `3` = triple damage.

```yaml
environment:
  - damage_factor=1
```

### `map_destruction`

**Type:** String  
**Required:** No  
**Default:** `enabled`  
**Options:** `enabled`, `disabled`, `true`, `false`

Allow players to destroy map elements.

```yaml
environment:
  - map_destruction=enabled
```

### `friendly_fire`

**Type:** String  
**Required:** No  
**Default:** `disabled`  
**Options:** `enabled`, `disabled`, `true`, `false`

Allow players to damage teammates.

```yaml
environment:
  - friendly_fire=disabled
```

### `npc_difficulty`

**Type:** Integer (1-3)  
**Required:** No  
**Default:** `1`

AI difficulty level. `1` = easy, `2` = medium, `3` = hard.

```yaml
environment:
  - npc_difficulty=1
```

### `transform_sync_rate`

**Type:** Integer (1-3)  
**Required:** No  
**Default:** `3`

Network synchronization rate for player positions. Higher = more frequent updates.

```yaml
environment:
  - transform_sync_rate=3
```

---

## Logging Configuration

### `LOG_MONITOR_ENABLED`

**Type:** Boolean  
**Required:** No  
**Default:** `false`  
**Options:** `true`, `false`

Enable the log monitoring system. When enabled, the container parses the server's raw output and creates human-readable, per-map log files with important events.

```yaml
environment:
  - LOG_MONITOR_ENABLED=true
```

**What this does:**
- Creates per-map log files in `logs/` directory
- Filenames: `{mapname}_YYYY-MM-DD_HH-MM.log`
- Each log contains events like player bans, XP awards, admin grants, team switches, etc.
- If **RESTART_ENABLED** is `TRUE`, it allows the server to be restarted safely.

The unfiltered server output is stored separately in the `raw_logs/` directory as `server_raw.log`.

### `LOG_SERVER_ERRORS`

**Type:** Boolean  
**Required:** No  
**Default:** `false`  
**Options:** `true`, `false`

When enabled, the monitor detects Unity/.NET exceptions and fatal server conditions, then appends the complete error and stack trace only to `logs/server_errors.log`. Ordinary Unity messages such as unsupported shader warnings are ignored. Each entry includes `map_context` and `phase`, but server errors are never written to the per-map logs.

This option requires `LOG_MONITOR_ENABLED=true`.

```yaml
environment:
  - LOG_MONITOR_ENABLED=true
  - LOG_SERVER_ERRORS=true
```

The file is incremental and is not rotated automatically. It can contain errors such as `NullReferenceException`, `ArgumentOutOfRangeException`, `IndexOutOfRangeException`, `InvalidOperationException`, `UnityException`, and other Unity/.NET exceptions or fatal conditions followed by their stack traces.

Example global entry:

```
25/10/2026 14:32:10 | server_error | map_context=OpenField | phase=match
ArgumentOutOfRangeException: Index was out of range.
  at System.Collections.Generic.List`1[T].RemoveAt (System.Int32 index)
```

### `LOG_TO_STDOUT`

**Type:** Boolean  
**Required:** No  
**Default:** `false`  
**Options:** `true`, `false`

When `LOG_MONITOR_ENABLED=true`, this setting controls whether the filtered events (defined by `LOG_EVENTS`) are also printed to the container's standard output. Setting this to `true` will cause these events to appear in `docker logs` in real-time.

When `LOG_SERVER_ERRORS=true`, detected server errors are also printed to the container's standard output when this option is enabled.

```yaml
environment:
  - LOG_MONITOR_ENABLED=true
  - LOG_TO_STDOUT=true
```

### `LOG_EVENTS`

**Type:** String or comma-separated list  
**Required:** No  
**Default:** `DEFAULT` (includes: map_load, player_banned, player_kicked, player_votekicked, player_high_ping, xp_added, admin_granted, server_list_created, team_switched, match_end, server_restarting)  
**Options:**
- `ALL` or `*` or `DEFAULT` — use the default event set
- Comma-separated list of specific events

Specify which events you want to persist in per-map logs. Only applies when `LOG_MONITOR_ENABLED=true`.

**Default events included:**
- `map_load` — when a map loads
- `player_banned` — when a player is banned (includes manual bans and SEI anti-cheat bans)
- `player_kicked` — when a player is kicked from the server
- `player_votekicked` — when a player is kicked by vote (players vote)
- `player_high_ping` — when a player receives a warning for high ping
- `xp_added` — when the map ends (by time limit or max score) and a new match starts automatically
- `admin_granted` — when admin privileges are granted
- `server_list_created` — when the server list is created
- `team_switched` — when a player switches teams
- `match_end` — when a match ends
- `server_restarting` — when a scheduled restart occurs

**Examples:**

```yaml
# Log all default events
environment:
  - LOG_EVENTS=ALL
```

```yaml
# Log only bans and restarts
environment:
  - LOG_EVENTS=player_banned,server_restarting
```

```yaml
# Log team switches and match ends
environment:
  - LOG_EVENTS=team_switched,match_end
```

```yaml
# Log votekicks and high ping warnings
environment:
  - LOG_EVENTS=player_votekicked,player_high_ping
```

---

## Restart Scheduling

### `RESTART_ENABLED`

**Type:** Boolean  
**Required:** No  
**Default:** `false`  
**Options:** `true`, `false`

Enable scheduled automatic restarts. You must also set **either** `RESTART_AT_HOUR` or `RESTART_INTERVAL_HOURS`. If **LOG_MONITOR_ENABLED** is `TRUE`, it allows the server to be restarted safely, respecting the map being played at the scheduled time.

```yaml
environment:
  - RESTART_ENABLED=true
```

### `RESTART_AT_HOUR`

**Type:** String  
**Required:** No (if `RESTART_ENABLED=true`, set this OR `RESTART_INTERVAL_HOURS`)  
**Format:** `HH` or `HH:MM` (24-hour format)  
**Example:** `8`, `12:30`, `03:15`

Schedule a daily restart at a specific time. When `RESTART_ENABLED=true`, this uses the timezone defined in `TZ`. If `TZ` is not defined, it uses the server timezone.

```yaml
environment:
  - RESTART_ENABLED=true
  - RESTART_AT_HOUR=08:00
  - TZ=America/Sao_Paulo
```

**This will restart the server daily at 08:00 São Paulo time.**

### `RESTART_INTERVAL_HOURS`

**Type:** Integer (1-24)  
**Required:** No (if `RESTART_ENABLED=true`, set this OR `RESTART_AT_HOUR`)  
**Example:** `6`, `12`

Schedule restarts at regular intervals (in hours).

```yaml
environment:
  - RESTART_ENABLED=true
  - RESTART_INTERVAL_HOURS=6
```

**This will restart the server every 6 hours.**

**Important:**
- You **cannot** set both `RESTART_AT_HOUR` and `RESTART_INTERVAL_HOURS` at the same time. Choose one.
- When a restart occurs, the container emits a `server_restarting` event into the logs (if log monitoring is enabled).
- Raw log rotation is controlled by `RAW_LOG_RETENTION`.

---

## Advanced Configuration

### `RAW_LOG_RETENTION`

**Type:** Non-negative integer  
**Required:** No  
**Default:** `0`  
**Options:** `0` or any positive integer  
**Example:** `5`

Controls how many previous raw server logs are kept when the server is relaunched. The variable is read again for each automatic relaunch.

- Omitted or set to `0`: delete the previous raw log and create a new one.
- Greater than `0`: archive and keep that number of previous raw logs.

Archived files are stored in `raw_logs/` using the format `server_raw_YYYY-MM-DD_HH-mm-ss.log`. If more files exist than the configured retention value, the oldest ones are removed.

```yaml
environment:
  - RAW_LOG_RETENTION=5
```

Rotation occurs only when the server is relaunched. There is no size-based rotation or compression.

---

## Full Example

Here's a complete `docker-compose.yml` with all common variables:

```yaml
services:
  polyfield-server:
    image: ghcr.io/jorgeluisreis/docker-polyfield-server:latest
    container_name: polyfield
    environment:
      # Required
      - region=Brazil
      - starting_port=7777
      - username=Host
      
      # Logging
      - LOG_MONITOR_ENABLED=true
      - LOG_SERVER_ERRORS=true
      - LOG_EVENTS=ALL
      - LOG_TO_STDOUT=true
      - RAW_LOG_RETENTION=5
      
      # Restart scheduling
      - RESTART_ENABLED=true
      - RESTART_AT_HOUR=08:00
      
      # Timezone
      - TZ=America/Sao_Paulo
      
      # Server settings
      - anti_cheat=enabled
      - weather_override=none
      - optimize_network=true
      - platforms=Android,IPhonePlayer
      - admin_code=123456
      - allow_votekick=true
      - allow_flycam=false
      - match_map=Mortain France,Normandy
      - match_type=conquest, team death-match
      - max_ping=250
      - max_players=64
      - max_bots=0
      - max_score=500
      - max_time=20
      - wait_time=15
      - max_vehicle=4
      - damage_factor=1
      - map_destruction=enabled
      - friendly_fire=disabled
      - npc_difficulty=1
      - transform_sync_rate=3
    volumes:
      - ./data:/root/
    ports:
      - "7777:7777/udp"
    restart: unless-stopped
```

---

## Where Are My Logs?

When `LOG_MONITOR_ENABLED=true`, per-map log files are written to:

```
./data/logs/{mapname}_YYYY-MM-DD_HH-MM.log
```

Example:
```
./data/logs/mortain_france_2025-11-19_08-00.log
./data/logs/hurtgenwald_2025-11-19_09-15.log
```

Each log file contains events like:

```
2025-19-11 08:00:00 | map_log_created: Mortain France
2025-19-11 08:01:15 | map_load: [PlayerControl][Server] loading map: Mortain France
2025-19-11 08:05:30 | player_banned: Player123 banned for cheating
2025-19-11 08:06:00 | player_banned: [SEI] banning user [123]Player123 for Dead_Shooting-Latency_Spam(11), cheat-score (10)
2025-19-11 08:10:45 | player_kicked: [GameManager] Halks was in kicked list for: racism
2025-19-11 08:12:20 | player_votekicked: [GameManager] votekicked: Player24
2025-19-11 08:12:21 | player_votekicked: [PlayerControl] Player24 recived warn: Reason: players vote.
2025-19-11 08:15:00 | player_high_ping: [PlayerControl] Player100 recived warn: Reason: high ping.
2025-19-11 08:15:30 | team_switched: [Player2] Halks switched to Blue team
2025-19-11 08:30:00 | server_restarting: Restart requested (sentinel found)
```

The raw, unfiltered server output is written separately to:

```
./data/raw_logs/server_raw.log
```

When `LOG_SERVER_ERRORS=true`, detected Unity/.NET errors are appended to:

```
./data/logs/server_errors.log
```

This file is global and incremental. Server errors are kept exclusively in this file and are not written to the per-map logs. It is not rotated automatically.

When `RAW_LOG_RETENTION` is greater than `0`, previous raw logs are archived in the same directory:

```
./data/raw_logs/server_raw_2026-10-24_10-05-00.log
```

If `RAW_LOG_RETENTION` is omitted or set to `0`, the previous `server_raw.log` is deleted when the server is relaunched. Existing installations using the old path `./data/server_raw.log` are migrated automatically to `./data/raw_logs/server_raw.log`.

---

## Troubleshooting

**Container exits immediately**

Check that you set the required variables: `region`, `starting_port`, and `username`.

**Logs aren't being created**

Ensure `LOG_MONITOR_ENABLED=true` in your environment variables.

**Restart isn't working**

Make sure:
- `RESTART_ENABLED=true`
- Either `RESTART_AT_HOUR` or `RESTART_INTERVAL_HOURS` is set (not both)
- Your timezone (`TZ`) is correct

**Wrong timezone in logs**

Set the `TZ` environment variable to your desired timezone (e.g., `America/Sao_Paulo`).

---

For more information, see the [README](README.md) and [CONTRIBUTING](CONTRIBUTING.md) documentation.
