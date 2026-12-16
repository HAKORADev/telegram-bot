# Telegram AI Assistant Bot

A Telegram bot that answers with AI-generated replies (via the
[g4f](https://github.com/xtekky/gpt4free) library), remembers conversations,
searches the web, and lets each user pick a language and a personality.
Self-hosted, no API fees, MIT licensed.

## Download v1.0

- [Executable (Windows)](https://drive.google.com/file/d/1KSwA9Go9HTBDM6TB1zn55lTctw_jEEOD/view?usp=drivesdk)
- [Source code](https://drive.google.com/file/d/1H_TsrWGdzv7s18n9-R2R8FqQC5pHj4w7/view?usp=drivesdk)

## What it does

- Replies in English, Spanish, French, Russian, or Arabic
- Keeps conversation memory for 2 days (`/clear` resets it)
- `/think` and `/think_full` for slower multi-perspective analysis
- `/web` searches the internet and answers with sources
- `/customize` changes the bot's personality; presets can be saved and loaded
- Per-user statistics, feedback command, and server info commands

## Install

### From source (any OS)

```bash
git clone https://github.com/HAKORADev/telegram-bot.git && cd telegram-bot
python3 -m venv venv && source venv/bin/activate
pip install -U pip -r requirements.txt
echo '{"token":"YOUR_TELEGRAM_BOT_TOKEN"}' > token.json
python telegram_bot.py
```

### Windows executable

Download `telegram-bot-exe-v1.0.zip`, extract it, put a `token.json` next to
the exe, and run it. Antivirus may flag the unsigned exe; add an exception if
needed.

### Linux service (systemd)

```bash
sudo tee /etc/systemd/system/telegram-bot.service >/dev/null <<'EOF'
[Unit]
Description=Telegram AI Bot
After=network.target
[Service]
Type=simple
User=$USER
WorkingDirectory=$PWD
ExecStart=$PWD/venv/bin/python telegram_bot.py
Restart=always
RestartSec=5
[Install]
WantedBy=multi-user.target
EOF
sudo systemctl daemon-reload
sudo systemctl enable --now telegram-bot
sudo journalctl -u telegram-bot -f   # live logs
```

### Getting a token

1. Message [@BotFather](https://t.me/BotFather) on Telegram
2. Send `/newbot` and follow the steps
3. Paste the token into `token.json`:

```json
{
  "token": "1234567890:ABCdefGhIjKlMnOpQrStUvWxYz"
}
```

## Commands

| Command | Description |
|---------|-------------|
| `/start` | Start the bot and show help |
| `/help` | List all commands |
| `/clear` | Clear your conversation memory |
| `/think [text]` | Deep analysis of the given text |
| `/think_full` | Analyze the last 10 messages |
| `/web [query]` | Search the internet |
| `/customize` | Change the bot's personality |
| `/mystats` | Your usage statistics |
| `/users_info` | General user statistics |
| `/server_info` | Server performance info |
| `/feedback` | Send feedback |
| `/credits` | Developer info |
| `/en` `/sp` `/fr` `/ru` `/ar` | Switch language |

## Files

```
token.json              bot authentication token
conversations.json      conversation memory
user_stats.json         per-user statistics
user_feedbacks.json     feedback
bot_stats.json          bot statistics
telegram_bot.py         the bot
```

Old conversations are cleaned up automatically.

## Troubleshooting

- Bot doesn't start: check that `token.json` is valid JSON and the token is
  correct.
- No replies: check your internet connection and the token.
- Python users need Python 3.7+ and the packages in `requirements.txt`.

## Contributing

Fork, branch, commit, open a pull request. Keep to PEP 8 and Python 3.7+
compatibility.

## License

MIT.

Contact: [@HAKORAdev](https://twitter.com/HAKORAdev)
