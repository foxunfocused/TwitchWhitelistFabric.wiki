# Ban Sync

Bidirectional ban synchronization between Minecraft and Twitch.

## Overview

Ban Sync allows you to automatically:
- **Ban Twitch users** when their Minecraft player is banned
- **Ban Minecraft players** when their Twitch user is banned
- **Unban** works in both directions
- **Timeout Twitch users** when Minecraft player gets temp banned (optional)

## Requirements

### Required Scopes

Your broadcaster access token must include these scopes:
- `channel:read:redemptions` (required for basic features)
- `channel:manage:redemptions` (required for basic features)
- **`channel:moderate`** (required for ban sync)
- **`moderator:manage:banned_users`** (required for ban sync)

Generate with all scopes:
```
https://id.twitch.tv/oauth2/authorize?client_id=YOUR_CLIENT_ID&redirect_uri=http://localhost&response_type=token&scope=channel:read:redemptions+channel:manage:redemptions+channel:moderate+moderator:manage:banned_users
```

## Configuration

### Enable Ban Sync

Edit `config/twitchwhitelist/config.json`:

```json
{
  "banTwitchOnMinecraftBan": true,     // MC → Twitch
  "banMinecraftOnTwitchBan": true,     // Twitch → MC
  "syncTempBans": false                // Temp ban timeouts (optional)
}
```

**Options:**
- `banTwitchOnMinecraftBan` - Ban Twitch user when MC player is banned
- `banMinecraftOnTwitchBan` - Ban MC players when Twitch user is banned
- `syncTempBans` - Convert temp MC bans to Twitch timeouts (requires `banTwitchOnMinecraftBan`)

### Reload Configuration

After editing config:
```
/twitchwhitelist reload
```

## How It Works

### Minecraft → Twitch Ban

1. A Minecraft player gets banned (via `/ban username reason`)
2. Mod detects ban via file watcher (`banned-players.json`)
3. Looks up linked Twitch username from redemption history
4. **If permanent ban:** Permanently bans Twitch user
5. **If temp ban** (and `syncTempBans` enabled): Times out Twitch user for same duration
6. Records event in `database.db`

**Example:**
```bash
/ban Steve Breaking server rules
```
→ Twitch user `streamer123` is banned with reason "Banned on Minecraft server: Breaking server rules"

### Twitch → Minecraft Ban

1. A Twitch user gets banned from your channel
2. Mod receives ban event via EventSub
3. Looks up all linked Minecraft usernames from redemption history
4. Bans each Minecraft account
5. Records event in `database.db`

**Example:**
Ban `streamer123` on Twitch → Minecraft player `Steve` is banned with reason "Banned on Twitch channel"

### Unban Sync

Unbans work the same way in both directions:
- Unban MC player → Twitch user unbanned
- Unban Twitch user → MC player(s) unbanned

## Temp Ban Timeouts

### Configuration

Enable temp ban sync in config:
```json
{
  "banTwitchOnMinecraftBan": true,
  "syncTempBans": true
}
```

### How It Works

When a Minecraft player gets a **temporary ban**:

```bash
/ban Steve 7d Breaking rules
```

1. Mod detects the ban has an expiration date
2. Calculates duration in seconds
3. **If duration ≤ 14 days:** Times out Twitch user for same duration
4. **If duration > 14 days:** Applies permanent ban (Twitch limit)
5. Records timeout in database

**Twitch Timeout Limits:**
- Maximum: **14 days** (1,209,600 seconds)
- Bans longer than 14 days become permanent Twitch bans

### Protection Against Double-Banning

The mod checks if a Twitch user is already permanently banned before applying a timeout:
- If user is already banned on Twitch → Skip timeout (already punished)
- If user is not banned → Apply timeout

### Examples

```bash
# 1 hour temp ban
/ban Steve 1h Spamming
→ Twitch timeout: 1 hour

# 3 day temp ban
/ban Steve 3d Griefing
→ Twitch timeout: 3 days

# 30 day temp ban
/ban Steve 30d Major violation
→ Twitch permanent ban (exceeds 14 day limit)

# Permanent ban
/ban Steve Hacking
→ Twitch permanent ban
```

## Circular Loop Prevention

The mod prevents infinite ban loops by tracking ban origins:

### How It Works

1. **MC ban triggered by Twitch:** Marked as "ignore next ban sync"
2. **Twitch ban triggered by MC:** Marked as "ignore next ban sync"
3. Prevents the ban from syncing back to the originating platform

### Example Scenario

Without loop prevention:
1. Ban player on MC → Bans Twitch
2. Twitch ban event received → Tries to ban MC again
3. MC ban detected → Tries to ban Twitch again
4. **Infinite loop!**

With loop prevention:
1. Ban player on MC → Bans Twitch (mark as "from MC")
2. Twitch ban event received → **Ignored** (marked as "from MC")
3. ✓ No loop

## Database Tracking

All ban events are logged in `database.db`:

### Ban Events Table

```sql
SELECT * FROM ban_events;
```

| Column | Type | Description |
|--------|------|-------------|
| `minecraft_username` | TEXT | Minecraft player name |
| `twitch_username` | TEXT | Twitch user name |
| `origin` | TEXT | `minecraft` or `twitch` |
| `reason` | TEXT | Ban reason |
| `timestamp` | INTEGER | Unix timestamp |

### Unban Events Table

```sql
SELECT * FROM unban_events;
```

| Column | Type | Description |
|--------|------|-------------|
| `minecraft_username` | TEXT | Minecraft player name |
| `twitch_username` | TEXT | Twitch user name |
| `origin` | TEXT | `minecraft` or `twitch` |
| `timestamp` | INTEGER | Unix timestamp |

## Monitoring Ban Sync

### Check Logs

Server console shows ban sync activity:

```
[twitchwhitelist] Detected new Minecraft ban: Steve
[twitchwhitelist] Attempting to ban streamer123 on Twitch
[twitchwhitelist] ✓ Successfully banned streamer123 on Twitch

[twitchwhitelist] Detected Twitch ban: streamer123
[twitchwhitelist] Banning Minecraft player Steve
[twitchwhitelist] ✓ Successfully banned Steve on Minecraft
```

### Query Database

View ban history:

```bash
sqlite3 config/twitchwhitelist/database.db
```

```sql
-- Recent bans
SELECT * FROM ban_events ORDER BY timestamp DESC LIMIT 10;

-- Recent unbans
SELECT * FROM unban_events ORDER BY timestamp DESC LIMIT 10;

-- Bans from Minecraft
SELECT * FROM ban_events WHERE origin = 'minecraft';

-- Bans from Twitch
SELECT * FROM ban_events WHERE origin = 'twitch';
```

## Use Cases

### Scenario 1: Streamer Server Protection

**Setup:**
- Enable both `banTwitchOnMinecraftBan` and `banMinecraftOnTwitchBan`
- Enable `syncTempBans` for temp bans

**Benefit:**
- Ban griefers on MC → Automatically banned from Twitch chat
- Ban toxic chatters → Automatically banned from MC server
- Temp bans for minor offenses sync as timeouts

### Scenario 2: Twitch-Only Moderation

**Setup:**
- Enable only `banMinecraftOnTwitchBan`
- Disable `banTwitchOnMinecraftBan`

**Benefit:**
- Moderators can ban from Twitch (familiar interface)
- MC bans don't affect Twitch (separate moderation)

### Scenario 3: MC-Only with Twitch Notifications

**Setup:**
- Enable only `banTwitchOnMinecraftBan`
- Disable `banMinecraftOnTwitchBan`

**Benefit:**
- Ban on MC → Notify/ban on Twitch
- Twitch bans don't affect MC access

## Troubleshooting

### Ban sync not working

**Check broadcaster token scopes:**
1. Go to https://twitchtokengenerator.com/
2. Input your token
3. Verify it includes `channel:moderate` and `moderator:manage:banned_users`

**Regenerate token if missing scopes:**
```
https://id.twitch.tv/oauth2/authorize?client_id=YOUR_CLIENT_ID&redirect_uri=http://localhost&response_type=token&scope=channel:read:redemptions+channel:manage:redemptions+channel:moderate+moderator:manage:banned_users
```

**Check configuration:**
```json
{
  "banTwitchOnMinecraftBan": true,
  "banMinecraftOnTwitchBan": true
}
```

**Check logs for errors:**
```
[twitchwhitelist] Missing scope: channel:moderate
[twitchwhitelist] Failed to ban user on Twitch: 403
```

### Temp bans not syncing as timeouts

**Check configuration:**
```json
{
  "banTwitchOnMinecraftBan": true,
  "syncTempBans": true
}
```

**Both settings must be enabled!**

**Check logs:**
```
[twitchwhitelist] Temp ban detected but syncTempBans is disabled
```

### "Failed to ban user" errors

- Ensure bot is a **moderator** in your channel
- Verify broadcaster token has correct scopes
- Check Twitch API status: https://devstatus.twitch.tv/

---

**See Also:**
- [Configuration](Configuration) - Config options
- [Database](Database) - Database structure
- [Troubleshooting](Troubleshooting) - Common issues
