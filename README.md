📁 Discord File Saver Bot
🚀 Overview

Discord File Saver Bot is a simple bot developed in Python using the discord.py library. Its main purpose is to save files that users send as attachments in a Discord server.

When a user executes the !guardar command with one or more attached files, the bot automatically downloads them and stores them in a local folder called downloads.

✨ Features
📥 Downloads files attached to Discord messages.
📂 Automatically creates the downloads folder if it does not exist.
📝 Supports multiple attachments in a single command.
✅ Sends a confirmation message after each file is saved.
⚙️ Easy to modify and expand with new commands.
🛠️ How It Works

A user sends the command:

!guardar
The message must include one or more attached files.
The bot checks whether attachments exist:

If there are no files, it replies:

No has enviado ningún archivo.
If files are attached, it creates the downloads folder (if necessary).
Each attachment is saved locally using its original filename.

The bot confirms the successful download with a message like:

Archivo guardado: example.png
📸 Screenshots

You can include screenshots here:

![Bot Example](images/example.png)

Or add an animated GIF:

![Demo](images/demo.gif)
📦 Requirements
Python 3.x
discord.py

Install the dependency with:

pip install discord.py
▶️ Running the Bot

Replace:

bot.run("DISCORD_TOKEN")

with your own Discord bot token and execute:

python main.py

Then use the !guardar command in any server where the bot has permission to read messages and attachments.

📂 Project Structure
project/
├── main.py
├── downloads/
├── README.md
└── LICENSE
🔒 Security
