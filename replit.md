# Free Fire TCP Bot - Emote & Like System

## Overview

This is a Python-based TCP bot for Free Fire that enables automated emotes, chat interactions, squad management, player search, and like functionality through direct server communication. The bot connects directly to Free Fire game servers using TCP sockets and handles encrypted communication via Protocol Buffers.

**Status**: Ready to use (requires user credentials)

**Last Updated**: October 28, 2025 - **MAJOR UPDATE**: Advanced bot with help system, smart like selection, and background command processing!

## Project Architecture

### Core Components

- **main.py**: Main bot logic including authentication, connection management, chat handling, emote functionality, and like/search commands
- **network_utils.py**: Network utilities for AES encryption/decryption and Protocol Buffer encoding/decoding with region support
- **like_utils.py**: Player search, like sending, and JWT authentication utilities
- **player_utils.py**: Player information retrieval, API functions, and security-enhanced token management
- **generated_proto/**: Compiled Python Protocol Buffer files for Free Fire's communication protocol
- **like_proto/**: Protocol Buffer files for like functionality
- **proto/**: Source .proto definition files for the game's message formats

### Technology Stack

- **Python 3.11**: Main programming language
- **asyncio**: Asynchronous I/O for handling multiple concurrent connections
- **aiohttp**: Async HTTP client for API requests
- **httpx**: Modern async HTTP client for like API requests
- **pycryptodome**: AES encryption for secure server communication
- **protobuf**: Protocol Buffer serialization for game messages
- **cfonts**: Terminal text rendering

### Key Features

1. **Authentication**: OAuth-based authentication via Garena's system
2. **TCP Connection Management**: Direct server communication with automatic reconnection
3. **Encrypted Communication**: AES encryption/decryption for all messages
4. **Advanced Help System** 🆕: `/help`, `/status`, `/about` commands with beautiful formatting
5. **Smart Like System** 🆕: Randomly selects 100 from 254 bot accounts for each like request
6. **Background Processing** 🆕: `/like` and `/5` commands run concurrently without blocking
7. **Enhanced Error Handling** 🆕: Helpful usage examples for all commands
8. **Chat Bot**: Responds to in-game chat commands with enhanced greeting messages
9. **Emote System**: Automated emote triggering
10. **Squad Management**: Join/leave squads, handle invitations
11. **Advanced Emote System**: Send emotes with region support (IND/BD/default)
12. **Player Information**: Get detailed player info including guild, level, likes, etc.
13. **Player Search**: Search any Free Fire player by UID and view their profile
14. **Like Count**: Check how many likes any player has
15. **Multi-Region Support**: Full support for IND, BD, SG, BR, and many more regions

## Configuration

### Main Bot Credentials (REQUIRED)

**IMPORTANT**: The main bot credentials are configured at line 45 in `main.py`:

```python
MAIN_BOT_ACCOUNT = ("4165966122", "8FA6ACD38CD442E99BA5EB98953A89D87D51959F0C5C2836A1E6243BC72D2C74")
```

Replace with your actual Free Fire guest account credentials:
- First value: Your Bot UID
- Second value: Your Bot Password (encrypted)

### Like Bot Accounts (OPTIONAL)

Configure additional bot accounts in `like_bot_accounts.py` to send multiple likes. The more accounts you add, the more likes will be sent when using `/like` command.

### Bot Commands

✅ **PUBLIC ACCESS**: All commands are available to everyone! No authorization required.

Commands work from anywhere: Direct Messages, Squad Chat, or Clan/Guild Chat.

The bot responds to these chat commands in-game:

#### Help & Information Commands 🆕 **ADVANCED!**
- `/help` or `/commands` or `/cmd` - **Show all available commands** with beautiful formatting
- `/status` or `/stats` - **Bot status & statistics** (shows like bots count, features, etc.)
- `/about` or `/version` - **About the bot** (version, capabilities, developer info)
- Greetings: `hi`, `hello`, `hey`, `sup`, `fen`, `salam` - Get quick start guide

#### Emote & Squad Commands
- `/start` - Activate emote functionality and show available commands
- `/join <teamcode>` - Join a squad using the provided code
- `leave` - Leave the current squad
- `/5` - Accept squad invitations automatically (runs in background!)
- `/s` - Quick squad functionality

#### Advanced Emote Commands 🎭 **NEW!**
- `@a <uid> <emote_id> [region]` - Send emote to a specific player with region support
  - Example: `@a 123456789 909000001 BD` (sends emote to player in BD region)
  - Regions: IND, BD, or default (leave empty for default)
- `@emote <uid1> [uid2] [uid3] [uid4] [uid5] <emote_id> [region]` - Send emotes to multiple players
  - Example: `@emote 123456789 987654321 909000001 IND` (sends emote to 2 players)
  - Supports up to 5 UIDs simultaneously with region selection

#### Player Information Commands 📊 **NEW!**
- `@info <uid>` - Get detailed player information including:
  - Player name, UID, likes, level, server, bio
  - Guild name, UID, level, members, and leader info (if in guild)
  - Account creation date and last login time
  - Requires `FF_API_TOKEN` environment variable

#### Player Search & Like Commands 🆕 **ADVANCED!**
- `/search <player_uid> [region]` - Search for a player and view their profile (nickname, level, likes)
- `/like <player_uid> [region]` - **Send 100 random likes** from 254 bot accounts (runs in background!)
  - 🎲 **Smart Selection**: Randomly picks 100 accounts from pool of 254 each time
  - ⚡ **Background Processing**: Other commands work while likes are being sent
  - 📊 Shows progress: Selected X/254 accounts, Success count, Failed count
- `/likecount <player_uid> [region]` - Check how many likes a player has

**Enhanced Error Handling**: All commands now show helpful usage examples if you forget parameters!

**Region Support:**
- Default region: **BD** (Bangladesh Server - optimized for BD/India region)
- Supported regions: BD, IND, PK, BR, US, SG, ID, TH, VN, MY, and more
- If no region specified, BD server is used automatically

#### Other Commands
- Greetings like "hi", "hello", "fen", "salam" trigger friendly responses

**Example Usage:**
```
/search 123456789         → Shows player info (BD server)
/search 123456789 IND     → Shows player info (India server)
/like 123456789           → Sends likes to that player (BD server)
/like 123456789 BD        → Sends likes to that player (Bangladesh server)
/likecount 123456789      → Shows like count (BD server)

@a 123456789 909000001    → Sends emote to player (default region)
@a 123456789 909000001 BD → Sends emote to player (Bangladesh region)
@emote 111 222 333 909000001 IND → Sends emote to 3 players (India region)
@info 123456789           → Shows detailed player information
```

## Running the Bot

The bot is configured to run automatically via the Replit workflow. After setting your credentials:

1. Edit `main.py` and add your credentials (line 480)
2. The bot will automatically restart and attempt to connect
3. Monitor the console output for authentication status and bot activity

## Project Structure

```
.
├── main.py                    # Main bot application
├── network_utils.py           # Network and encryption utilities
├── requirements.txt           # Python dependencies
├── generated_proto/           # Compiled Protocol Buffer files
│   ├── __init__.py
│   ├── DEcwHisPErMsG_pb2.py
│   ├── MajoRLoGinrEq_pb2.py
│   ├── MajoRLoGinrEs_pb2.py
│   ├── PorTs_pb2.py
│   └── sQ_pb2.py
└── proto/                     # Protocol Buffer definitions
    ├── DecodeWhisperMsg.proto
    ├── Friends.proto
    ├── GenWhisperMsg.proto
    ├── GetLoginDataRes.proto
    ├── MajorLoginReq.proto
    ├── MajorLoginRes.proto
    ├── recieved_chat.proto
    └── Team_msg.proto
```

## Environment Variables

For full functionality, set the following environment variable in Replit Secrets:
- `FF_API_TOKEN` - Free Fire API token for player information features (@info command)
  - This is optional but required for `@info` command to work
  - If not set, `@info` command will return an error message

## Recent Changes

- **October 28, 2025 (Update 7)**: Advanced Emote System & Player Info
  - 🎭 NEW: `@a` command for single-target emotes with region support
  - 🎭 NEW: `@emote` command for multi-target emotes (up to 5 players)
  - 📊 NEW: `@info` command for detailed player information retrieval
  - 🔐 SECURITY: Replaced external token fetching with environment variable (FF_API_TOKEN)
  - 🌏 Enhanced all emote functions with region support (IND/BD/default)
  - 📁 Added `player_utils.py` for player information and API functions
  - 🔧 Updated network_utils.py with region parameter support

- **October 24, 2025 (Update 6)**: Optimized BD Server Configuration
  - 🇧🇩 DEFAULT REGION: BD (Bangladesh) server set as default for all like/search commands
  - ✅ BD server properly configured to use India server endpoint
  - 💖 Enhanced like system messages with emojis and better formatting
  - 🎨 Colorized in-game messages for better user experience
  - 📊 Improved console logging with region information
  - 🌏 Full region support: BD, IND, PK, BR, US, SG, ID, TH, VN, MY, and more

- **October 24, 2025 (Update 5)**: Removed Authorization - Public Access for All
  - 🌐 OPEN ACCESS: All commands now available to everyone!
  - ✓ No authorization checks - anyone can use any command
  - ✓ Commands work from anywhere: DM, Squad, Clan/Guild
  - 🎉 Fully public bot - perfect for community use
  - 📝 Simplified codebase by removing authorization system
  - 🚀 Improved performance without authorization overhead

- **October 24, 2025 (Update 2)**: Added Player Search & Like Features
  - ✨ NEW: `/search` command to search any player by UID
  - ✨ NEW: `/like` command to send likes to other players
  - ✨ NEW: `/likecount` command to check player's like count
  - Added `like_utils.py` with search and like functionality
  - Added `httpx` dependency for HTTP requests
  - Integrated with Free Fire public APIs for player data
  - Added protobuf support for like requests
  - Updated documentation with new commands

- **October 24, 2025 (Initial Setup)**: Initial Replit environment setup
  - Installed Python 3.11 and all required dependencies
  - Fixed requirements.txt encoding issue (converted from UTF-16 to UTF-8)
  - Configured console workflow for bot execution
  - Added .gitignore for Python project
  - Created project documentation

## Important Notes

⚠️ **Disclaimer**: This project is for educational and research purposes only. Use at your own risk.

- The bot continuously attempts to authenticate and reconnect if the connection is lost
- Authentication errors are expected if credentials are not set or are invalid
- The bot uses a 7-hour timeout before restarting the session (token expiry)
- All communication with game servers is encrypted using AES-CBC

## Troubleshooting

### Authentication Errors

If you see `[AUTHENTICATION] Error: Invalid user account credentials provided for system access`:
- Verify your credentials are correctly set in `main.py` line 480
- Ensure you're using valid Free Fire guest account credentials
- Check that your account is not suspended

### Connection Issues

If the bot cannot connect to game servers:
- Check your internet connection
- Verify that Free Fire servers are accessible
- The bot will automatically attempt to reconnect

## User Preferences

None set yet. Add any coding style preferences or workflow preferences here.
