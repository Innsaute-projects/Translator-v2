# Translator v2

A Discord bot that automatically translates foreign-language messages into your server's language, using any
OpenAI-compatible chat-completions API. It works in many servers at once, each with its own settings.

This repository holds only what is needed to run the bot. The tests, the changelog and the development records are in
[Translator-v2-extended](https://github.com/Innsaute-projects/Translator-v2-extended).

## What it does

- **Automatic translation** of messages in the channels you choose. Messages already in the target language are left alone.
- **Translation on request** with `/translate message`, `/translate text` and `/translate range`; only you see the answer.
- **Settings for each server** with `/config show`, `/config set` and `/config reset`.
- **Glossary** of terms that are never translated: `/glossary add`, `remove`, `list`.
- **Moderation:** `/autotranslate server`, `channel`, `exclude`, `mute`, `unmute`, `list`.
- **Post locks:** `/postlock` lets people lock their own forum posts. Admins can also have every new post of a forum locked.
- **Several API keys** that take over from each other: `/apikey add`, `list`, `reset`, `remove` (bot owner only).
- **`/ask`:** an AI chat for the owner and the users they allow.

## Setup

You need Python 3.14 (the version it is developed on), a Discord bot, and a key for an OpenAI-compatible API.

1. In the [Discord developer portal](https://discord.com/developers/applications), create an application with a bot. Under
   **Bot**, turn on the **Message Content** and **Server Members** intents, then invite the bot to your server.
2. Get the code and install what it needs:

   ```bash
   git clone https://github.com/Innsaute-projects/Translator-v2.git
   cd Translator-v2
   python -m venv .venv
   .venv/bin/pip install -r requirements.txt
   cp .env.example .env
   ```

   On Windows, use `.venv\Scripts\pip` and `.venv\Scripts\python`.
3. Fill in `.env`:

   | Setting | What |
   |---|---|
   | `DISCORD_BOT_TOKEN` | the bot's token from the developer portal |
   | `MASTER_PASSWORD` | a password you make up; it activates the bot in a server |
   | `OWNER_USER_ID` | your Discord user ID |
   | `TRANSLATION_API_URL`, `TRANSLATION_API_KEY`, `TRANSLATION_MODEL` | the API that translates |

   The rest is optional and explained in the file. Most of it can also be changed later with `/config`.
4. Start it with `.venv/bin/python main.py`.
5. In your server, run `/password` with the master password to activate the bot there. `/status` shows whether it is active.

The bot keeps its settings, statistics and API keys in `data/`. **Never share or commit `.env` or `data/`.**

## License

[GNU Affero General Public License v3.0](LICENSE) (AGPL-3.0). You may use, change and share the bot. If you share it, or let
others use a changed version of it, for example as a bot in their server, you must offer them its source code under the
same license.
