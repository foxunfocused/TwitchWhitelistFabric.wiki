# Permissions

The Twitch Whitelist mod integrates with permission plugins via the Fabric Permissions API.

## Supported Permission Plugins

- **LuckPerms** (recommended)
- **PlayerRoles**
- Any Fabric Permissions API compatible plugin

## Permission Nodes

| Permission Node | Default Level | Description |
|----------------|---------------|-------------|
| `twitchwhitelist.reload` | OP 3 | Reload config and reconnect |
| `twitchwhitelist.updatereward` | OP 3 | Update reward title/cost |
| `twitchwhitelist.lookup` | OP 2 | Lookup linked accounts |
| `twitchwhitelist.*` | OP 3 | Wildcard for all permissions |

## Using with LuckPerms

### Grant Individual Permissions

```bash
# Grant reload permission to a player
/lp user PlayerName permission set twitchwhitelist.reload true

# Grant updatereward permission to a player
/lp user PlayerName permission set twitchwhitelist.updatereward true

# Grant lookup permission to a player
/lp user PlayerName permission set twitchwhitelist.lookup true
```

### Grant All Permissions (Wildcard)

```bash
# Grant all permissions to a player
/lp user PlayerName permission set twitchwhitelist.* true
```

### Grant to Groups

```bash
# Grant reload permission to moderator group
/lp group moderator permission set twitchwhitelist.reload true

# Grant all permissions to admin group
/lp group admin permission set twitchwhitelist.* true

# Grant lookup to helper group
/lp group helper permission set twitchwhitelist.lookup true
```

### Example Group Setup

```bash
# Helper role - can lookup accounts
/lp group helper permission set twitchwhitelist.lookup true

# Moderator role - can lookup and reload
/lp group moderator permission set twitchwhitelist.lookup true
/lp group moderator permission set twitchwhitelist.reload true

# Admin role - full access
/lp group admin permission set twitchwhitelist.* true
```

## Using with PlayerRoles

```bash
# Grant permission to a role
/roles grant <role> twitchwhitelist.reload

# Grant all permissions
/roles grant <role> twitchwhitelist.*
```

## Fallback Behavior (No Permission Plugin)

If no permission plugin is installed, commands fall back to **Minecraft OP levels**:

- **OP Level 2+** - Can use lookup commands
- **OP Level 3+** - Can use reload and updatereward commands
- **OP Level 4** - Full access

To grant OP access:
```bash
/op PlayerName
```

## Permission Breakdown by Command

### Help Command
- **Command:** `/twitchwhitelist` or `/twl`
- **Permission:** None required
- **Available to:** All players

### Reload Command
- **Command:** `/twitchwhitelist reload`
- **Permission:** `twitchwhitelist.reload`
- **Fallback:** OP level 3
- **Reason:** Can restart connections and reload sensitive config

### Update Reward Command
- **Command:** `/twitchwhitelist updatereward`
- **Permission:** `twitchwhitelist.updatereward`
- **Fallback:** OP level 3
- **Reason:** Can modify Twitch channel point rewards

### Lookup Commands
- **Commands:** `/twitchwhitelist lookup`, `lookuptwitch`, `lookupminecraft`
- **Permission:** `twitchwhitelist.lookup`
- **Fallback:** OP level 2
- **Reason:** Read-only database queries

## Best Practices

### Recommended Permission Structure

**Public Server:**
```
Helper Role    → twitchwhitelist.lookup
Moderator Role → twitchwhitelist.lookup + twitchwhitelist.reload
Admin Role     → twitchwhitelist.*
```

**Private/Community Server:**
```
Trusted Role   → twitchwhitelist.lookup
Admin Role     → twitchwhitelist.*
```

### Security Considerations

1. **Reload Permission** - Sensitive because:
   - Can reconnect to Twitch (may expose connection issues)
   - Reloads config (may reveal misconfigurations)

2. **Update Reward Permission** - Sensitive because:
   - Modifies channel point costs
   - Changes reward visibility on Twitch

3. **Lookup Permission** - Generally safe:
   - Read-only access
   - Shows only successful redemptions
   - Useful for support staff

### Auditing Permission Usage

Monitor command usage in server logs:

```
[twitchwhitelist] PlayerName executed reload command
[twitchwhitelist] PlayerName looked up account for Steve
```

## Checking Permissions In-Game

Players can test if they have permission:

```bash
# Try the command
/twl reload

# With permissions:
> [Twitch Whitelist] Reloading configuration...

# Without permissions:
> You do not have permission to use this command
```

## Troubleshooting Permissions

### "You do not have permission" error

**Check if permission plugin is installed:**
```bash
/plugins  # Bukkit/Spigot
/lp info  # LuckPerms
```

**Verify permission is granted:**
```bash
/lp user PlayerName permission check twitchwhitelist.reload
```

**Grant the permission:**
```bash
/lp user PlayerName permission set twitchwhitelist.reload true
```

### Commands work without permission plugin

This is expected behavior! Commands fall back to OP levels when no permission plugin is installed.

### Permission denied despite being OP

Ensure OP level is sufficient:
- Lookup commands need OP level 2+
- Other commands need OP level 3+

Check OP level:
```bash
/op PlayerName     # Grants OP level 4 (full access)
```

---

**See Also:**
- [Commands](Commands) - Full command reference
- [LuckPerms Documentation](https://luckperms.net/)
