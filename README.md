# Moon Kittens Bot

[Русский README](README.ru.md)

Python Telegram bot for community moderation and administration. It uses aiogram for the bot and aiohttp for the web administration interface. Automation handles activity checks and scheduled moderation tasks.

## Project layout

- [`requirements.txt`](requirements.txt): Python dependencies.
- [`app/services/automation.py`](app/services/automation.py): activity checks and moderation automation.
- [`app/web.py`](app/web.py): web administration interface.
- [`db.py`](db.py): bot data access.

Keep the bot token and administration credentials out of the repository and documentation.
