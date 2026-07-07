# SRMBot

A Telegram bot for the SRMIST Startup Ecosystem, powered by Google Gemini AI.

## Features

- `/start` — Welcome message
- `/about` — Info about the SRMIST Startup Ecosystem
- `/location` — Send SRMIST location
- Text messages — AI-powered responses via Gemini 2.5 Flash

## Setup

1. Clone the repo and install dependencies:
   ```bash
   npm install
   ```

2. Copy the environment file and fill in your credentials:
   ```bash
   cp .env.example .env
   ```

3. Start the bot:
   ```bash
   node bot.js
   ```

## Environment Variables

| Variable | Description |
|----------|-------------|
| `TOKEN`  | Telegram bot token from [@BotFather](https://t.me/BotFather) |
| `APIKEY` | Google GenAI API key from [Google AI Studio](https://aistudio.google.com/) |
