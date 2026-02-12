# Database

The Twitch Whitelist mod uses SQLite to store all data in `config/twitchwhitelist/database.db`.

## Overview

The database tracks:
- **Redemptions** - All channel point redemptions (successful and failed)
- **Ban Events** - Bans synced between platforms
- **Unban Events** - Unbans synced between platforms

## Database Location

```
server/config/twitchwhitelist/database.db
```

Created automatically on first redemption.

## Accessing the Database

### Using SQLite CLI

```bash
# Open database
sqlite3 config/twitchwhitelist/database.db

# List tables
.tables

# View schema
.schema

# Exit
.quit
```

### Using DB Browser

Download [DB Browser for SQLite](https://sqlitebrowser.org/) for a GUI interface.

## Table Schemas

### Redemptions Table

Stores all channel point redemptions.

```sql
CREATE TABLE redemptions (
    id TEXT PRIMARY KEY,
    twitch_user_id TEXT NOT NULL,
    twitch_username TEXT NOT NULL,
    minecraft_username TEXT NOT NULL,
    timestamp INTEGER NOT NULL,
    status TEXT NOT NULL,
    active INTEGER DEFAULT 1
);
```

**Columns:**
- `id` - Unique redemption ID from Twitch
- `twitch_user_id` - Twitch user ID (numeric)
- `twitch_username` - Twitch username (display name)
- `minecraft_username` - Minecraft username entered
- `timestamp` - Unix timestamp (seconds since epoch)
- `status` - `success`, `failed`, `already_whitelisted`, `invalid_username`, `limit_reached`
- `active` - `1` if currently whitelisted, `0` if removed

**Indexes:**
- `idx_minecraft_username` - Fast lookup by Minecraft username
- `idx_twitch_username` - Fast lookup by Twitch username

### Ban Events Table

Tracks ban synchronization events.

```sql
CREATE TABLE ban_events (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    minecraft_username TEXT NOT NULL,
    twitch_username TEXT NOT NULL,
    origin TEXT NOT NULL,
    reason TEXT,
    timestamp INTEGER NOT NULL
);
```

**Columns:**
- `id` - Auto-incrementing primary key
- `minecraft_username` - Minecraft player banned
- `twitch_username` - Twitch user banned
- `origin` - `minecraft` or `twitch` (where ban originated)
- `reason` - Ban reason text
- `timestamp` - Unix timestamp

### Unban Events Table

Tracks unban synchronization events.

```sql
CREATE TABLE unban_events (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    minecraft_username TEXT NOT NULL,
    twitch_username TEXT NOT NULL,
    origin TEXT NOT NULL,
    timestamp INTEGER NOT NULL
);
```

**Columns:**
- `id` - Auto-incrementing primary key
- `minecraft_username` - Minecraft player unbanned
- `twitch_username` - Twitch user unbanned
- `origin` - `minecraft` or `twitch` (where unban originated)
- `timestamp` - Unix timestamp

## Common Queries

### View Recent Redemptions

```sql
-- Last 10 redemptions
SELECT 
    datetime(timestamp, 'unixepoch') as time,
    twitch_username,
    minecraft_username,
    status,
    active
FROM redemptions 
ORDER BY timestamp DESC 
LIMIT 10;
```

### View Active Whitelists

```sql
-- Currently active whitelisted players
SELECT 
    twitch_username,
    minecraft_username,
    datetime(timestamp, 'unixepoch') as redeemed_at
FROM redemptions 
WHERE active = 1 AND status = 'success'
ORDER BY timestamp DESC;
```

### Count Redemptions by User

```sql
-- How many accounts per Twitch user
SELECT 
    twitch_username,
    COUNT(*) as total_redemptions,
    SUM(CASE WHEN active = 1 THEN 1 ELSE 0 END) as active_count
FROM redemptions
GROUP BY twitch_username
ORDER BY total_redemptions DESC;
```

### View Failed Redemptions

```sql
-- Failed redemptions with reasons
SELECT 
    datetime(timestamp, 'unixepoch') as time,
    twitch_username,
    minecraft_username,
    status
FROM redemptions 
WHERE status != 'success'
ORDER BY timestamp DESC
LIMIT 20;
```

### View Ban History

```sql
-- Recent ban events
SELECT 
    datetime(timestamp, 'unixepoch') as time,
    minecraft_username,
    twitch_username,
    origin,
    reason
FROM ban_events 
ORDER BY timestamp DESC 
LIMIT 10;
```

### View Unban History

```sql
-- Recent unban events
SELECT 
    datetime(timestamp, 'unixepoch') as time,
    minecraft_username,
    twitch_username,
    origin
FROM unban_events 
ORDER BY timestamp DESC 
LIMIT 10;
```

### Find Linked Accounts

```sql
-- Find Twitch username from Minecraft
SELECT DISTINCT twitch_username 
FROM redemptions 
WHERE LOWER(minecraft_username) = LOWER('Steve')
AND status = 'success';

-- Find Minecraft usernames from Twitch
SELECT DISTINCT minecraft_username 
FROM redemptions 
WHERE LOWER(twitch_username) = LOWER('streamer123')
AND status = 'success';
```

## Redemption Status Values

| Status | Description |
|--------|-------------|
| `success` | Successfully whitelisted |
| `failed` | General failure |
| `already_whitelisted` | Player already in whitelist |
| `invalid_username` | Username doesn't exist/invalid |
| `limit_reached` | User hit max active whitelists |

## Database Maintenance

### Backup Database

```bash
# Create backup
cp config/twitchwhitelist/database.db config/twitchwhitelist/database.db.backup

# With timestamp
cp config/twitchwhitelist/database.db \
   config/twitchwhitelist/database.db.$(date +%Y%m%d_%H%M%S)
```

### Check Database Integrity

```sql
PRAGMA integrity_check;
```

Should return: `ok`

### Optimize Database

```sql
-- Rebuild database to reduce size
VACUUM;

-- Update statistics for better query performance
ANALYZE;
```

### Clean Old Entries (Optional)

```sql
-- Delete old failed redemptions (keep last 1000)
DELETE FROM redemptions 
WHERE status != 'success' 
AND id NOT IN (
    SELECT id FROM redemptions 
    WHERE status != 'success'
    ORDER BY timestamp DESC 
    LIMIT 1000
);

-- Delete old ban events (keep last 1000)
DELETE FROM ban_events 
WHERE id NOT IN (
    SELECT id FROM ban_events 
    ORDER BY timestamp DESC 
    LIMIT 1000
);
```

## Database Size

Typical sizes:
- **New database:** ~100 KB
- **1,000 redemptions:** ~500 KB
- **10,000 redemptions:** ~5 MB
- **100,000 redemptions:** ~50 MB

## Exporting Data

### Export to CSV

```bash
sqlite3 -header -csv config/twitchwhitelist/database.db \
  "SELECT * FROM redemptions;" > redemptions.csv
```

### Export to JSON

```bash
sqlite3 config/twitchwhitelist/database.db \
  "SELECT json_group_array(json_object(
    'twitch_username', twitch_username,
    'minecraft_username', minecraft_username,
    'status', status,
    'timestamp', timestamp
  )) FROM redemptions;" > redemptions.json
```

## Troubleshooting

### "Database is locked"

**Causes:**
- Server is running
- Another process accessing database

**Solutions:**
1. Stop server before manual database access
2. Close other SQLite connections

### Corrupted Database

**Check integrity:**
```sql
PRAGMA integrity_check;
```

**If corrupted:**
1. Stop server
2. Restore from backup
3. If no backup, try recovery:
   ```bash
   sqlite3 database.db ".recover" | sqlite3 database_recovered.db
   ```

### Missing Tables

**Recreate tables:**
```sql
-- Redemptions table
CREATE TABLE IF NOT EXISTS redemptions (
    id TEXT PRIMARY KEY,
    twitch_user_id TEXT NOT NULL,
    twitch_username TEXT NOT NULL,
    minecraft_username TEXT NOT NULL,
    timestamp INTEGER NOT NULL,
    status TEXT NOT NULL,
    active INTEGER DEFAULT 1
);

-- Ban events table
CREATE TABLE IF NOT EXISTS ban_events (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    minecraft_username TEXT NOT NULL,
    twitch_username TEXT NOT NULL,
    origin TEXT NOT NULL,
    reason TEXT,
    timestamp INTEGER NOT NULL
);

-- Unban events table
CREATE TABLE IF NOT EXISTS unban_events (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    minecraft_username TEXT NOT NULL,
    twitch_username TEXT NOT NULL,
    origin TEXT NOT NULL,
    timestamp INTEGER NOT NULL
);
```

## Statistics Queries

### Redemption Statistics

```sql
-- Overall statistics
SELECT 
    COUNT(*) as total_redemptions,
    SUM(CASE WHEN status = 'success' THEN 1 ELSE 0 END) as successful,
    SUM(CASE WHEN active = 1 THEN 1 ELSE 0 END) as currently_active,
    COUNT(DISTINCT twitch_username) as unique_users
FROM redemptions;
```

### Ban Statistics

```sql
-- Ban sync statistics
SELECT 
    origin,
    COUNT(*) as total_bans
FROM ban_events
GROUP BY origin;

SELECT 
    origin,
    COUNT(*) as total_unbans
FROM unban_events
GROUP BY origin;
```

### Peak Redemption Times

```sql
-- Redemptions by hour (UTC)
SELECT 
    strftime('%H', datetime(timestamp, 'unixepoch')) as hour,
    COUNT(*) as redemptions
FROM redemptions
GROUP BY hour
ORDER BY hour;
```

---

**See Also:**
- [Commands](Commands) - Lookup commands use database
- [Ban Sync](Ban-Sync) - Ban event tracking
- [Troubleshooting](Troubleshooting) - Database issues
