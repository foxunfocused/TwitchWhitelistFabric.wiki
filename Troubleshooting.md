# Troubleshooting

Common issues and solutions for the Twitch Whitelist mod.

## Connection Issues

### "Failed to authenticate with Twitch"

**Causes:**
- Incorrect Client ID or Client Secret
- Network/firewall issues
- Twitch API temporarily down

**Solutions:**
1. **Verify credentials** in `config.json`:
   ```json
   {
     "clientId": "your_actual_client_id",
     "clientSecret": "your_actual_client_secret"
   }
   ```

2. **Check Twitch Developer Console:**
   - Visit https://dev.twitch.tv/console/apps
   - Verify Client ID matches
   - Regenerate Client Secret if needed

3. **Test network connectivity:**
   ```bash
   curl https://id.twitch.tv/oauth2/token
   ```

4. **Check Twitch API status:**
   - Visit https://devstatus.twitch.tv/

### "EventSub WebSocket disconnected"

**Causes:**
- Network interruption
- Firewall blocking outbound connections
- Twitch WebSocket service issues

**Solutions:**
1. **Check firewall settings:**
   - Allow outbound connections to `eventsub.wss.twitch.tv`
   - Port 443 (HTTPS/WSS)

2. **Wait for automatic reconnect:**
   - Mod reconnects every 5 seconds automatically
   - Watch logs for reconnection attempts

3. **Manual reconnect:**
   ```
   /twitchwhitelist reload
   ```

### "WebSocket error" in logs

**Usually resolves automatically.** The mod will:
- Reconnect automatically
- Log reconnection attempts
- Continue once connection is restored

If persistent:
```
/twl reload
```

## Configuration Issues

### "Reward not found"

**Causes:**
- `rewardTitle` doesn't match exactly (case-sensitive!)
- Reward doesn't exist on Twitch
- Wrong broadcaster account

**Solutions:**
1. **Check exact title** on Twitch:
   - Creator Dashboard → Channel Points → Manage Rewards
   - Copy title **exactly** (case-sensitive, spaces matter)

2. **Update config.json:**
   ```json
   {
     "rewardTitle": "Join the Whitelist"
   }
   ```

3. **Check logs** for available rewards:
   ```
   [twitchwhitelist] Found 5 channel point rewards:
   [twitchwhitelist]   [1] "Join the Whitelist" (ID: abc123, Cost: 50000)
   [twitchwhitelist]   [2] "VIP Request" (ID: def456, Cost: 100000)
   ```

4. **Reload after fixing:**
   ```
   /twl reload
   ```

### "Missing scope" errors

**Error messages:**
```
[twitchwhitelist] Missing scope: channel:moderate
[twitchwhitelist] Missing scope: moderator:manage:banned_users
```

**Causes:**
- Broadcaster token doesn't have required scopes
- Using old token before ban sync features

**Solutions:**
1. **For ban sync features**, regenerate token with all scopes:
   ```
   https://id.twitch.tv/oauth2/authorize?client_id=YOUR_CLIENT_ID&redirect_uri=http://localhost&response_type=token&scope=channel:read:redemptions+channel:manage:redemptions+channel:moderate+moderator:manage:banned_users
   ```

2. **Update config.json:**
   ```json
   {
     "broadcasterAccessToken": "NEW_TOKEN_HERE"
   }
   ```

3. **Reload:**
   ```
   /twl reload
   ```

## Redemption Issues

### "Player profile not found" / "Invalid username"

**Causes:**
- Minecraft username doesn't exist
- Typo in username
- Bedrock Edition username (not supported)

**Solutions:**
- **Verify username** at https://namemc.com/
- Only **Java Edition** usernames are supported
- Username must exist on Mojang's servers
- Points are automatically refunded

### "You already have X active whitelist(s)"

**Causes:**
- Twitch user has reached `maxActiveWhitelistsPerUser` limit
- Previous redemption still active

**Solutions:**
1. **Remove old whitelist:**
   ```bash
   /whitelist remove OldUsername
   ```

2. **Check database:**
   ```sql
   SELECT minecraft_username, twitch_username, active 
   FROM redemptions 
   WHERE twitch_username = 'streamer123';
   ```

3. **Increase limit** (in config.json):
   ```json
   {
     "maxActiveWhitelistsPerUser": 3
   }
   ```

4. **Or set unlimited:**
   ```json
   {
     "maxActiveWhitelistsPerUser": 0
   }
   ```

### "Already whitelisted"

**Causes:**
- Player already in whitelist
- Duplicate redemption attempt

**Behavior:**
- Points are automatically refunded
- Chat message sent explaining issue
- This is **expected behavior**, not an error

## Ban Sync Issues

### Ban sync not working

**Check configuration:**
```json
{
  "banTwitchOnMinecraftBan": true,
  "banMinecraftOnTwitchBan": true
}
```

**Check broadcaster token scopes:**
- Must include `channel:moderate`
- Must include `moderator:manage:banned_users`

**Regenerate token:**
```
https://id.twitch.tv/oauth2/authorize?client_id=YOUR_CLIENT_ID&redirect_uri=http://localhost&response_type=token&scope=channel:read:redemptions+channel:manage:redemptions+channel:moderate+moderator:manage:banned_users
```

**Check logs:**
```
[twitchwhitelist] Failed to ban user on Twitch: 403
[twitchwhitelist] Missing scope: moderator:manage:banned_users
```

### "Failed to ban user" (403 error)

**Causes:**
- Bot account not a moderator
- Missing token scopes
- Target user is broadcaster (can't ban yourself)

**Solutions:**
1. **Make bot a moderator:**
   - Go to Twitch → Chat → Moderators
   - Add bot account as moderator

2. **Check token scopes** (see above)

3. **Can't ban broadcaster** - this is a Twitch limitation

### Temp bans not syncing as timeouts

**Check both settings enabled:**
```json
{
  "banTwitchOnMinecraftBan": true,
  "syncTempBans": true
}
```

**Both must be true!**

**Check logs:**
```
[twitchwhitelist] Temp ban detected but syncTempBans is disabled
```

## Command Issues

### "You do not have permission to use this command"

**Causes:**
- Missing permission node
- Insufficient OP level

**Solutions:**

**With LuckPerms:**
```bash
/lp user YourName permission set twitchwhitelist.reload true
```

**Without permission plugin:**
```bash
/op YourName
```

**Check required OP levels:**
- Lookup commands: OP level 2
- Reload/Update: OP level 3

### Commands not responding

**Check if mod is loaded:**
```bash
/mods  # Fabric command
```

Look for "Twitch Whitelist" in the list.

**Check server logs:**
```
[twitchwhitelist] Twitch Whitelist Server Mod initialized!
```

**Try reloading:**
```
/twl reload
```

## Database Issues

### "Database locked" error

**Causes:**
- Another process accessing database
- Corrupted database file

**Solutions:**
1. **Stop server**
2. **Backup database:**
   ```bash
   cp config/twitchwhitelist/database.db config/twitchwhitelist/database.db.backup
   ```

3. **Check integrity:**
   ```bash
   sqlite3 config/twitchwhitelist/database.db "PRAGMA integrity_check;"
   ```

4. **Restart server**

### Redemptions not appearing in database

**Check if database exists:**
```bash
ls -la config/twitchwhitelist/database.db
```

**Query manually:**
```bash
sqlite3 config/twitchwhitelist/database.db
```

```sql
SELECT * FROM redemptions ORDER BY timestamp DESC LIMIT 10;
```

**If empty:**
- Wait for first redemption
- Database is created on first redemption
- Check server logs for errors

## Performance Issues

### High CPU usage

**Normal behavior:**
- Event-driven, minimal CPU usage
- Brief spikes during redemptions

**If persistent high CPU:**
1. **Check for connection issues** (constant reconnecting)
2. **Check logs for errors** (error loops)
3. **Restart server:**
   ```bash
   /stop
   ```

### High memory usage

**Normal usage:** 10-20 MB additional

**If higher:**
1. **Check database size:**
   ```bash
   ls -lh config/twitchwhitelist/database.db
   ```

2. **Clean old entries** (optional):
   ```sql
   -- Keep only last 1000 redemptions
   DELETE FROM redemptions 
   WHERE id NOT IN (
     SELECT id FROM redemptions 
     ORDER BY timestamp DESC 
     LIMIT 1000
   );
   ```

## Points Not Refunding

**Causes:**
- Missing `channel:manage:redemptions` scope
- API timing issues

**Expected behavior:**
- Some redemptions may fail to refund (Twitch API timing)
- Chat message still sent explaining the issue
- This is a known Twitch API limitation

**Check scope:**
```json
{
  "broadcasterAccessToken": "token_with_channel:manage:redemptions"
}
```

## Getting More Help

### Enable Debug Logging

Check server logs in detail:
```bash
tail -f logs/latest.log | grep twitchwhitelist
```

### Collect Information

Before opening an issue, collect:
1. **Server logs** (remove tokens!)
2. **Config file** (remove sensitive data!)
3. **Minecraft version**
4. **Mod version**
5. **Fabric API version**
6. **Steps to reproduce**

### Open an Issue

- **GitHub Issues:** https://github.com/foxunfocused/TwitchWhitelistFabric/issues
- Include collected information above
- Describe expected vs actual behavior

### Quick Diagnostic Checklist

- [ ] Mod appears in `/mods` list
- [ ] Config file exists and is valid JSON
- [ ] Client ID and Secret are correct
- [ ] Broadcaster token has required scopes
- [ ] Bot token has `user:write:chat` scope
- [ ] Bot is moderator in channel
- [ ] Reward title matches exactly
- [ ] Server logs show "Successfully authenticated"
- [ ] Server logs show "EventSub WebSocket connected"
- [ ] Firewall allows outbound to eventsub.wss.twitch.tv
- [ ] Tested with valid Minecraft username

---

**Still stuck?** Open an issue on GitHub with logs and configuration (remove tokens!).
