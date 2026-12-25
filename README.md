Discord Bots Project
<p align="center">
<strong>{=html}A collection of useful Discord bots</strong>{=html}<br>{=html} Built with Python and discord.py
</p>
📌 About the Project
This repository is a growing collection of Discord bots designed to make Discord servers more fun, organized, and easier to manage.
The project currently includes an Among Us Voice Control Bot, with plans to add more bots and features in future updates.
🤖 Available Bots
1. Among Us Bot
A bot that helps manage voice chat during Among Us games.
Current commands:
Command                             Description
/start                            Starts the round and mutes/deafens everyone in your current voice channel.
/meeting                          Starts a meeting and allows players to talk. Players marked as dead remain deafened.
/dead @member                     Marks a player as dead.
/end                              Ends the game, clears the dead-player list, and unmutes/undeafens everyone in your voice channel.
🛠️ Built With
Python
discord.py
Discord Application Commands (Slash Commands)
🚀 Getting Started
Requirements
Python 3.10 or newer
A Discord application and bot account
The required bot permissions and intents
Installation
Clone or download this repository.
Open a terminal in the project folder.
Install the dependency:
pip install -U discord.py
Create a bot in the Discord Developer Portal.
Enable the Server Members Intent and Message Content Intent only if your bot features require them. The current code enables the Members and Voice States intents.
Invite the bot to your server with the permissions it needs, including Mute Members and Deafen Members.
Configure the Bot Token
Keep your bot token private. Never publish it in source code or upload it to GitHub.
Set an environment variable named DISCORD_TOKEN, then change the final line of the Python file to:
import os

client.run(os.getenv("DISCORD_TOKEN"))
Set DISCORD_TOKEN in your operating system or hosting provider before starting the bot.
Run
python AmongUs.py
After the bot starts and syncs its slash commands, use the commands in a server where it has the required permissions.
🗺️ Future Plans
The project is intended to grow into a multi-bot collection. Possible future additions include:
[ ]
Music Bot --- music playback and queue management, subject to platform support.
[ ]
Moderation Bot --- warnings, timeouts, moderation logs, and automatic moderation tools.
[ ]
Ticket Bot --- support tickets and private staff channels.
[ ]
Welcome Bot --- welcome messages and member onboarding.
[ ]
Leveling Bot --- XP, levels, and server activity rewards.
[ ]
Giveaway Bot --- configurable community giveaways.
[ ]
Utility Bot --- polls, reminders, and useful server tools.
[ ]
Among Us improvements --- reset command, game-state checks, and better error handling.
[ ]
Configuration system --- per-server settings.
[ ]
Database support --- persistent settings and game data.
[ ]
Docker support --- easier deployment and hosting.
These are planned ideas, not features currently implemented.
📁 Current Project Structure
Discord-Bots/
├── AmongUs.py
└── README.md
Additional bots can be added as separate Python files or organized into their own folders as the project grows.
🔒 Security Notes
Do not share your Discord bot token.
Store secrets in environment variables.
If a token has been exposed, reset it immediately in the Discord Developer Portal.
Give the bot only the permissions it needs.
Do not commit .env files or secrets to a public repository.
🤝 Contributing
Suggestions, bug reports, and feature ideas are welcome. Contributions can help expand the collection with more useful Discord bots.
📜 License
No license has been specified yet. Add a LICENSE file before allowing others to reuse or distribute this project.
More bots. More features. One growing Discord project.
