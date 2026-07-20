# Yue Discord Bot

**Yue** is a spanish-speaking Discord bot designed to maintain a single conversation shared among all users. It leverages the [discord.js](https://discord.js.org/) library for bot interactions and the [OpenAI](https://www.npmjs.com/package/openai) SDK pointed at the DeepSeek API for generating text responses.

---

## Features

1. **Shared Conversation**: All messages go into a single, global history (not per-user or per-channel — that's deliberate).
2. **Rolling History**: The last `MAX_HISTORY_LENGTH` messages (30 by default) are kept and sent as context on every call; older messages roll off. History is persisted to `chat_history.json`, saved every 60s and on shutdown, and reloaded on startup.
3. **Mention/Keyword Trigger**: Yue responds if mentioned with `@Yue` or if certain keywords configured in `app.js` (`shouldRespond`) appear in the message.
4. **Cooldown**: A short cooldown (8 seconds by default) per user to prevent spam or overload.
5. **Palworld server management**: Yue can start/stop/restart a local Palworld dedicated server via natural-language requests ("inicia el servidor", "cierra el servidor", "reinicia el servidor"), using function calling — only triggered when a message explicitly matches a server-command phrase (see `SERVER_COMMANDS` in `app.js`). Runs `steam://rungameid/...` / `taskkill` locally, so this only works on the machine actually hosting the game server.

There is currently **no long-term-memory/summarization layer** — earlier versions had one, it was removed in favor of relying on the rolling multi-round history above. If you're looking for that behavior, it doesn't exist in the current code; check `git log` before assuming otherwise.

---

## Prerequisites

1. **Node.js** 18+ (uses `fs/promises`, ES modules).
2. **A Discord Application**:
   - Go to [Discord Developer Portal](https://discord.com/developers/applications).
   - Create a new application (e.g., `YueBot`).
   - Under **Bot** section, click **Add Bot**.
   - Copy the **Token** (this will be your `DISCORD_TOKEN`).
3. **Permissions / Invite**:
   - In **OAuth2** => **URL Generator**, check `bot`.
   - Under **Bot Permissions**, select at least `Send Messages`, `Read Messages/View Channels`, `Read Message History`.
   - Copy the generated URL and **invite** the bot to your server.
4. **A DeepSeek API key** (`DEEPSEEK_API_KEY`) — https://platform.deepseek.com.

---

## Setup

1. **Clone or Download** this repository.
2. **Install Dependencies**:
   ```bash
   npm install
   ```
3. Copy `.env.example` to `.env` and fill in the real values:
   ```bash
   cp .env.example .env
   ```
   Only `DISCORD_TOKEN` and `DEEPSEEK_API_KEY` are actually read by `app.js` — see `.env.example` for why `APP_ID`/`PUBLIC_KEY` are commented out.
4. Run the Bot:
   ```bash
   npm start
   ```

---

## Usage

1. Run `npm start`.
2. Check your server. Once online, Yue will log `login_success` in `log.txt`.
3. Interact by mentioning @Yue in chat, or use one of the configured keywords.
4. Cooldown: If you spam commands within 8 seconds, it may ignore or react with ⌛.

---

## How to Invite the Bot

1. Go to the Discord Developer Portal.
2. Select your bot.
3. OAuth2 > URL Generator:
    * Check bot under Scopes.
    * Under Bot Permissions, enable at least the following:
        * Send Messages
        * Read Message History
        * Add Reactions (optional, if you want reaction usage)
    * Copy the Generated URL.
    * Open that URL in your browser.
    * Select the server you want to add the bot to and authorize it.

---

## Running

* Local:

    ```bash
    npm start
    ```
    The bot will connect to Discord. Press Ctrl + C to stop it — shutdown saves history and disconnects cleanly (`SIGINT`/`SIGTERM` handled in `app.js`).

* Long-running:
    * Use a process manager like pm2 or forever.
    * Ensure `.env` is present or environment variables are set.

---

## Logging

* Logs are written to `log.txt` (gitignored — runtime data, not source).
* Console logs are also appended to `log.txt`.
* On shutdown (Ctrl + C, or `SIGTERM`), the bot saves history before exiting.

---

## Development

This repo uses the shared personal dev-context loop — see `CLAUDE.md` for
the entry point (stack defaults, practices, AI-usage policy live in
`../sdd-context-personal`).

- **Spec first for non-trivial changes:** `/opsx:propose <name>` → `/opsx:apply` → `/opsx:sync` (if it touches living specs) → `/opsx:archive`. Config/context for OpenSpec lives in `openspec/config.yaml`.
- **Branches:** `feat-<desc>` / `fix-<desc>` / `spike-<desc>`, born from `dev`. Flow: `feat/fix/spike` → PR to `dev` → `stage` → `prod`. See `../sdd-context-personal/context/engineering-practices.md` for the full GitFlow + hotfix path.
- **PR template:** `.github/PULL_REQUEST_TEMPLATE.md`.
- **Never** commit `.env`, or read/print its contents in an AI session.
- **Learnings check** on closing any change — see `../sdd-context-personal/context/learnings/README.md`.

---

## License

MIT License — see `LICENSE`. Feel free to modify and adapt to your needs.
