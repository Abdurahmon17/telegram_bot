# 🎬 Telegram Video Search Bot

A Telegram bot that allows users to find and receive videos from a Telegram channel using unique numeric codes.

## 📌 About the Project

This bot automatically detects videos posted in a specified Telegram channel and saves their `file_id` together with a numeric code.

Users can send a code to the bot, and the bot will search for the corresponding video and send it directly to them.

If the code does not exist, the bot returns an error message.

## ⚙️ Features

- `/start` command to start the bot.
- Automatic video detection from a Telegram channel.
- Extracts numeric codes from video captions.
- Searches videos by numeric code.
- Sends the requested video to users.
- Returns an error if the code is not found.
- Flask endpoint for Render Web Service health checks.

## 🛠️ Technologies Used

- Python 3.13
- Aiogram 3.22.0
- Flask
- Telegram Bot API
- Asyncio
- Threading

## 📂 Project Structure

```text
telegram_bot/
│
├── main.py
├── keep_alive.py
├── requirements.txt
├── README.md
└── .gitignore
```

## 🚀 Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/Abdurahmon17/telegram_bot.git
cd telegram_bot
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / Kali Linux:**
```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create the following environment variables:

| Variable | Description |
|---|---|
| `BOT_TOKEN` | Telegram bot token from BotFather |
| `CHANNEL_ID` | Telegram channel username or ID |

Example:

```env
BOT_TOKEN=your_telegram_bot_token
CHANNEL_ID=@your_channel_username
```

Never publish your bot token publicly.

### 5. Run the bot

```bash
python main.py
```

## 📱 How to Use

1. Open your Telegram channel.
2. Add the bot as a channel administrator.
3. Upload a video with a caption containing a code.

Example caption:

```text
Kod: 12345
```

4. Open the Telegram bot.
5. Send `/start`.
6. Send the video code:

```text
12345
```

7. The bot sends the corresponding video if the code exists.

If the code is unavailable, the bot responds:

```text
❌ Kod topilmadi
```

## ☁️ Deployment on Render

1. Push the project to GitHub.
2. Open [Render](https://render.com/).
3. Create a new Web Service.
4. Connect your GitHub repository.
5. Configure the following commands:

**Build Command:**
```bash
pip install -r requirements.txt
```

**Start Command:**
```bash
python main.py
```

6. Add Environment Variables:

```text
BOT_TOKEN
CHANNEL_ID
```

7. Deploy the service.

## ⚠️ Notes

- The bot must be an administrator in the Telegram channel to receive channel posts.
- The current implementation stores video codes in memory.
- Video code mappings are lost when the bot restarts.
- SQLite or another database can be added for persistent storage.
- The Flask endpoint is used for web health checks; it does not independently guarantee 24/7 uptime.

## 👨‍💻 Author

**Abdurahmon**

GitHub: [@Abdurahmon17](https://github.com/Abdurahmon17)
