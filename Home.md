Welcome to the **Twitch Whitelist Mod** documentation! This Fabric mod automatically whitelists Minecraft players when they redeem a Twitch channel point reward, with advanced features like bidirectional ban synchronization.

## 🚀 Quick Start

1. **[Install the mod](Installation)** on your Minecraft 1.21.1 Fabric server
2. **[Configure Twitch credentials](Configuration#getting-twitch-credentials)** (Client ID, Secret, Tokens)
3. **[Set up your config](Configuration)** in `config/twitchwhitelist/config.json`
4. **Create a Channel Point reward** on Twitch requiring text input
5. **Restart your server** and test with a redemption!

## 📚 Documentation

### Getting Started
- **[Installation Guide](Installation)** - Build and install the mod
- **[Configuration](Configuration)** - Configure Twitch integration and settings
- **[Getting Twitch Credentials](Configuration#getting-twitch-credentials)** - Create app and generate tokens

### Features
- **[Commands](Commands)** - All available commands and usage
- **[Permissions](Permissions)** - Permission nodes and integration
- **[Ban Sync](Ban-Sync)** - Bidirectional ban synchronization
- **[Database](Database)** - SQLite database structure

### Help & Support
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions
- **[Changelog](https://github.com/foxunfocused/TwitchWhitelistFabric/blob/main/CHANGELOG.md)** - Version history

## ✨ Key Features

### Core Features
- 🎮 **Automatic Whitelisting** - Real-time via Twitch EventSub WebSocket
- ✅ **Smart Validation** - UUID verification for Minecraft usernames
- 💾 **SQLite Database** - Track redemptions, bans, and events
- 💰 **Auto-Refund** - Invalid or duplicate usernames get refunded
- 💬 **Chat Integration** - Confirmation messages via bot account

### Advanced Features
- 🔄 **Bidirectional Ban Sync** - Sync bans between Minecraft and Twitch
- ⏱️ **Temp Ban Timeouts** - Convert temp bans to Twitch timeouts (up to 14 days)
- 📊 **Active Tracking** - Limit whitelists per Twitch user
- 🔍 **Account Lookup** - Find linked Minecraft/Twitch accounts
- 🎮 **In-Game Commands** - Reload config, update rewards, lookup accounts

## 📋 Version Info

- **Minecraft:** 1.21.1
- **Fabric Loader:** 0.18.4+
- **Fabric API:** 0.116.7+1.21.1
- **Current Version:** 1.2.0

## 🔗 Quick Links

- [GitHub Repository](https://github.com/foxunfocused/TwitchWhitelistFabric)
- [Issue Tracker](https://github.com/foxunfocused/TwitchWhitelistFabric/issues)
- [Releases](https://github.com/foxunfocused/TwitchWhitelistFabric/releases)

## 🆘 Need Help?

- Check **[Troubleshooting](Troubleshooting)** for common issues
- Review server logs for detailed error messages
- Open an issue on GitHub with logs and config (remove tokens!)

---

**New to the mod?** Start with the **[Installation Guide](Installation)** →
