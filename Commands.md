# Commands

Complete reference for all Twitch Whitelist mod commands.

## Command Aliases

All commands support the `/twl` alias as a shortcut for `/twitchwhitelist`:

- `/twitchwhitelist reload` = `/twl reload`
- `/twitchwhitelist updatereward` = `/twl updatereward`
- `/twitchwhitelist lookup` = `/twl lookup`

## Help Command

### `/twitchwhitelist` or `/twl`

Display help information with all available commands.

**Usage:**
```
/twitchwhitelist
/twl
```

**Permission:** None (available to all players)

**Output:**
```
[Twitch Whitelist] Available Commands:
────────────────────────────────────────
/twitchwhitelist reload (or /twl reload)
  Reload config and reconnect to Twitch

/twitchwhitelist updatereward <title>
  Update reward title only
...
```

## Management Commands

### `/twitchwhitelist reload`

Reload configuration and reconnect to Twitch without restarting the server.

**Usage:**
```
/twitchwhitelist reload
/twl reload
```

**Permission:** `twitchwhitelist.reload` (OP level 3)

**Use Cases:**
- After editing `config.json`
- After updating Twitch tokens
- After network issues
- After creating/modifying Channel Point rewards

**Example:**
```
/twl reload
> [Twitch Whitelist] Reloading configuration and reconnecting...
> [Twitch Whitelist] Successfully reloaded and reconnected!
```

### `/twitchwhitelist updatereward`

Update Channel Point reward title and/or cost in real-time.

**Usage:**
```
# Update only title
/twitchwhitelist updatereward <new title>
/twl updatereward <new title>

# Update only cost
/twitchwhitelist updatereward cost <cost>
/twl updatereward cost <cost>

# Update both
/twitchwhitelist updatereward cost <cost> <new title>
/twl updatereward cost <cost> <new title>
```

**Permission:** `twitchwhitelist.updatereward` (OP level 3)

**Parameters:**
- `<cost>` - Positive integer (minimum: 1)
- `<new title>` - Any text, can include spaces

**Examples:**
```
/twl updatereward Get Whitelisted
> [Twitch Whitelist] Successfully updated reward!

/twl updatereward cost 50000
> [Twitch Whitelist] Successfully updated reward!

/twl updatereward cost 25000 Join the Server
> [Twitch Whitelist] Successfully updated reward!
```

**Notes:**
- Changes are saved to `config.json` automatically
- Reward updates immediately on Twitch
- Title can contain spaces and special characters

## Lookup Commands

### `/twitchwhitelist lookup`

Look up linked accounts (auto-detects Minecraft or Twitch username).

**Usage:**
```
/twitchwhitelist lookup <username>
/twl lookup <username>
```

**Permission:** `twitchwhitelist.lookup` (OP level 2)

**Examples:**
```
/twl lookup Steve
> [Twitch Whitelist] Minecraft username 'Steve' is linked to Twitch user 'streamer123'

/twl lookup streamer123
> [Twitch Whitelist] Twitch user 'streamer123' is linked to Minecraft username 'Steve'
```

### `/twitchwhitelist lookuptwitch` or `/twl lt`

Find Twitch username from Minecraft username.

**Usage:**
```
/twitchwhitelist lookuptwitch <minecraft_username>
/twl lookuptwitch <minecraft_username>
/twl lt <minecraft_username>
```

**Permission:** `twitchwhitelist.lookup` (OP level 2)

**Examples:**
```
/twl lt Steve
> [Twitch Whitelist] Minecraft username 'Steve' is linked to Twitch user 'streamer123'

/twl lt UnknownPlayer
> [Twitch Whitelist] No Twitch account found for Minecraft username 'UnknownPlayer'
```

### `/twitchwhitelist lookupminecraft` or `/twl lm`

Find Minecraft username(s) from Twitch username.

**Usage:**
```
/twitchwhitelist lookupminecraft <twitch_username>
/twl lookupminecraft <twitch_username>
/twl lm <twitch_username>
```

**Permission:** `twitchwhitelist.lookup` (OP level 2)

**Examples:**
```
/twl lm streamer123
> [Twitch Whitelist] Twitch user 'streamer123' is linked to Minecraft username 'Steve'

# Multiple accounts
/twl lm streamer123
> [Twitch Whitelist] Twitch user 'streamer123' is linked to 3 Minecraft accounts: Steve, Alex, Notch

/twl lm unknown_user
> [Twitch Whitelist] No Minecraft accounts found for Twitch user 'unknown_user'
```

**Notes:**
- Supports multiple Minecraft accounts per Twitch user
- Shows only successful, active redemptions
- Usernames are case-insensitive
- Color-coded output (Minecraft in blue, Twitch in purple)

## Command Summary Table

| Command | Alias | Permission | OP Level | Description |
|---------|-------|------------|----------|-------------|
| `/twitchwhitelist` | `/twl` | None | None | Show help |
| `/twitchwhitelist reload` | `/twl reload` | `twitchwhitelist.reload` | 3 | Reload config |
| `/twitchwhitelist updatereward` | `/twl updatereward` | `twitchwhitelist.updatereward` | 3 | Update reward |
| `/twitchwhitelist lookup` | `/twl lookup` | `twitchwhitelist.lookup` | 2 | Auto-detect lookup |
| `/twitchwhitelist lookuptwitch` | `/twl lt` | `twitchwhitelist.lookup` | 2 | MC → Twitch |
| `/twitchwhitelist lookupminecraft` | `/twl lm` | `twitchwhitelist.lookup` | 2 | Twitch → MC |

## Common Usage Patterns

### After Editing Config
```bash
# Edit config
nano config/twitchwhitelist/config.json

# Reload in-game
/twl reload
```

### Changing Reward Price
```bash
# Update cost to 100k
/twl updatereward cost 100000
```

### Finding Linked Accounts
```bash
# Quick lookup
/twl lookup Steve

# Specific direction
/twl lt Steve        # Find Twitch username
/twl lm streamer123  # Find Minecraft username(s)
```

---

**See Also:**
- [Permissions](Permissions) - Permission system integration
- [Configuration](Configuration) - Config file options
