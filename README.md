# Quizizz Telegram Bot

A multiplayer, timed quiz bot for Telegram groups. Questions are loaded from a
Quizizz-style CSV export, players answer via inline buttons, and the bot posts
live per-question stats plus a final leaderboard.

## Features

- 📥 Loads questions directly from a Quizizz CSV export
- 🔘 Inline-button answers — no typing required
- ⏳ Countdown timer on each question, updated live in the message
- 📊 Per-question breakdown: who answered what, and in what percentage
- 🏆 Final leaderboard with medals for the top 3
- 👥 Designed for group chats — everyone answers the same question at once

## Requirements

- Python 3.10+
- A Telegram bot token from [@BotFather](https://t.me/BotFather)

## Setup

1. **Clone the repo and install dependencies**

   ```bash
   git clone https://github.com/<your-username>/quizizz-telegram-bot.git
   cd quizizz-telegram-bot
   pip install -r requirements.txt
   ```

2. **Set your bot token as an environment variable**

   Never commit your token to the repo. Set it as an environment variable instead:

   ```bash
   export TELEGRAM_BOT_TOKEN="your-token-here"
   ```

   Then update `quiz_telegram_bot.py` to read it from the environment:

   ```python
   import os
   TOKEN = os.environ["TELEGRAM_BOT_TOKEN"]
   ```

   > ⚠️ If you've already pushed a token to a public (or shared) repo, treat it
   > as compromised — regenerate it via @BotFather immediately.

3. **Add your question CSV**

   Place your Quizizz export in the project root as `ITT_Quizizz_Import.csv`
   (or update `CSV_FILE` in `quiz_telegram_bot.py` to point elsewhere). Expected columns:

   | Question | Option 1 | Option 2 | Option 3 | Option 4 | Correct Answer |
   |----------|----------|----------|----------|----------|-----------------|

4. **Run the bot**

   ```bash
   python quiz_telegram_bot.py
   ```

## Configuration

These constants live at the top of `quiz_telegram_bot.py`:

| Variable | Description | Default |
|---|---|---|
| `CSV_FILE` | Path to the questions CSV | `ITT_Quizizz_Import.csv` |
| `TIME_LIMIT` | Seconds allowed per question | `23` |
| `MAX_QUESTIONS` | Max questions per quiz session | `25` |
| `PAUSE_AFTER_RESULT` | Pause (seconds) between showing results and the next question | `7` |

## Usage

In any chat with the bot:

- `/start` — shuffles the question set and starts a new quiz session

Players tap an answer button; the bot locks in the first response per user,
shows a live countdown, then reveals the correct answer, per-option stats,
and who got it right or wrong once time runs out. After all questions are
asked, it posts a final leaderboard.

## Notes

- State (scores, current question, active session) is kept in memory per
  chat — restarting the bot resets all in-progress quizzes.
- Question and option order are shuffled per session/question, so players
  can't just copy each other's button positions.

## License

Add a license of your choice (e.g. MIT) if you plan to share this publicly.
