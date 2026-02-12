# Configuration

Complete guide to configuring the Twitch Whitelist mod.

## Configuration File

The config file is located at `config/twitchwhitelist/config.json` and is created automatically on first server start.

### Default Configuration

```json
{
  "clientId": "YOUR_CLIENT_ID_HERE",
  "clientSecret": "YOUR_CLIENT_SECRET_HERE",
  "broadcasterAccessToken": "YOUR_BROADCASTER_TOKEN_HERE",
  "botAccessToken": "YOUR_BOT_TOKEN_HERE",
  "broadcasterUsername": "your_twitch_username",
  "rewardTitle": "Join the Whitelist",
  "rewardCost": 1000,
  "eventSubPort": 8080,
  "autoCreateReward": false,
  "banTwitchOnMinecraftBan": false,
  "banMinecraftOnTwitchBan": false,
  "syncTempBans": false,
  "maxActiveWhitelistsPerUser": 1
}
```

## Configuration Options

### Required Settings

| Setting | Type | Description |
|---------|------|-------------|
| `clientId` | String | Your Twitch Application Client ID |
| `clientSecret` | String | Your Twitch Application Client Secret |
| `broadcasterAccessToken` | String | User token for broadcaster account (see scopes below) |
| `botAccessToken` | String | User token for bot account (scope: `user:write:chat`) |
| `broadcasterUsername` | String | Your Twitch channel username |
| `rewardTitle` | String | Exact title of Channel Point reward (case-sensitive) |

### Optional Settings

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `rewardCost` | Integer | 1000 | Point cost (only used if `autoCreateReward` is true) |
| `eventSubPort` | Integer | 8080 | Port for EventSub WebSocket |
| `autoCreateReward` | Boolean | false | Auto-create/delete reward on startup/shutdown |
| `banTwitchOnMinecraftBan` | Boolean | false | Ban Twitch user when MC player is banned |
| `banMinecraftOnTwitchBan` | Boolean | false | Ban MC players when Twitch user is banned |
| `syncTempBans` | Boolean | false | Timeout Twitch users for temp MC bans (requires `banTwitchOnMinecraftBan`) |
| `maxActiveWhitelistsPerUser` | Integer | 1 | Maximum active whitelists per Twitch user |

## Getting Twitch Credentials

### Step 1: Create Twitch Application

1. Visit [Twitch Developer Console](https://dev.twitch.tv/console/apps)
2. Click **"Register Your Application"**
3. Fill in details:
   - **Name:** Any name (e.g., "Minecraft Whitelist Bot")
   - **OAuth Redirect URLs:** `http://localhost`
   - **Category:** Application Integration
   - **Client Type:** **CONFIDENTIAL** (important!)
4. Click **"Create"**, then **"Manage"**
5. Copy your **Client ID**
6. Click **"New Secret"** and copy the **Client Secret**

### Step 2: Generate Access Tokens

You need **TWO tokens**: one for broadcaster, one for bot.

#### A) Broadcaster Token

Choose based on features you need:

**Option 1 - Basic Whitelist Only:**
```
https://id.twitch.tv/oauth2/authorize?client_id=YOUR_CLIENT_ID&redirect_uri=http://localhost&response_type=token&scope=channel:read:redemptions+channel:manage:redemptions
```

**Option 2 - With Ban Sync:**
```
https://id.twitch.tv/oauth2/authorize?client_id=YOUR_CLIENT_ID&redirect_uri=http://localhost&response_type=token&scope=channel:read:redemptions+channel:manage:redemptions+channel:moderate+moderator:manage:banned_users
```

**Steps:**
1. Replace `YOUR_CLIENT_ID` with your actual Client ID
2. Visit the URL while logged in as your **broadcaster account**
3. Click **"Authorize"**
4. Copy the token from the redirect URL (after `#access_token=`)
5. This is your `broadcasterAccessToken`

#### B) Bot Token

```
https://id.twitch.tv/oauth2/authorize?client_id=YOUR_CLIENT_ID&redirect_uri=http://localhost&response_type=token&scope=user:write:chat
```

**Steps:**
1. Replace `YOUR_CLIENT_ID` with your actual Client ID
2. Visit the URL while logged in as your **bot account**
3. Click **"Authorize"**
4. Copy the token from the redirect URL (after `#access_token=`)
5. This is your `botAccessToken`

**Important:** Make your bot account a **moderator** in your channel!

### Step 3: Create Channel Point Reward

1. Go to **Twitch Creator Dashboard** → **Channel Points** → **Manage Rewards**
2. Click **"Add New Custom Reward"**
3. Configure:
   - **Title:** "Join the Whitelist" (or your preference)
   - **Cost:** Your desired points (e.g., 50,000)
   - **Description:** "Enter your Minecraft username to join the whitelist!"
   - **✓ Require Viewer to Enter Text** (REQUIRED)
   - **User Input Prompt:** "Enter your Minecraft username"
4. Click **"Save"**

### Step 4: Edit Configuration

Edit `config/twitchwhitelist/config.json` with your credentials:

```json
{
  "clientId": "abc123def456",
  "clientSecret": "xyz789uvw012",
  "broadcasterAccessToken": "your_broadcaster_token_here",
  "botAccessToken": "your_bot_token_here",
  "broadcasterUsername": "your_twitch_channel",
  "rewardTitle": "Join the Whitelist",
  "rewardCost": 50000,
  "eventSubPort": 8080,
  "autoCreateReward": false,
  "banTwitchOnMinecraftBan": false,
  "banMinecraftOnTwitchBan": false,
  "syncTempBans": false,
  "maxActiveWhitelistsPerUser": 1
}
```

### Step 5: Restart Server

Restart your Minecraft server. Check logs for:

```
[twitchwhitelist] Successfully authenticated with Twitch
[twitchwhitelist] Resolved broadcaster ID ... for username: ...
[twitchwhitelist] EventSub WebSocket connected
```

## Token Scopes Explained

### Broadcaster Token Scopes

- `channel:read:redemptions` - **Required** - Read channel point redemptions
- `channel:manage:redemptions` - **Required** - Fulfill/refund redemptions
- `channel:moderate` - *Optional* - Required for ban sync
- `moderator:manage:banned_users` - *Optional* - Required for ban sync

### Bot Token Scopes

- `user:write:chat` - **Required** - Send chat messages

## Feature-Specific Configuration

### Enabling Ban Sync

To sync bans between Minecraft and Twitch:

1. Regenerate broadcaster token with **Option 2** scopes (includes `channel:moderate` and `moderator:manage:banned_users`)
2. Set `banTwitchOnMinecraftBan` to `true` (MC → Twitch)
3. Set `banMinecraftOnTwitchBan` to `true` (Twitch → MC)
4. Restart server

See [Ban Sync](Ban-Sync) for more details.

### Enabling Temp Ban Timeouts

To convert temporary Minecraft bans to Twitch timeouts:

1. Enable ban sync (see above)
2. Set `syncTempBans` to `true`
3. Restart server

When a player gets temp banned in Minecraft (e.g., `/ban player 7d reason`), their linked Twitch account will be timed out for the same duration (up to 14 days max).

### Limiting Active Whitelists

Set `maxActiveWhitelistsPerUser` to control how many Minecraft accounts a single Twitch user can have whitelisted simultaneously:

```json
"maxActiveWhitelistsPerUser": 1
```

- Default: `1` (one Minecraft account per Twitch user)
- Set to `0` for unlimited
- When limit is reached, user must wait for manual whitelist removal

## Security Best Practices

- **Never share** your Client Secret or access tokens
- Add `config/twitchwhitelist/config.json` to `.gitignore`
- Tokens don't expire automatically but can be revoked
- Revoke compromised tokens at: https://www.twitch.tv/settings/connections
- Regularly rotate credentials if exposed

## Reloading Configuration

After editing `config.json`, reload without restarting:

```
/twitchwhitelist reload
```

See [Commands](Commands) for more details.

---

**Next:** [Commands →](Commands)
