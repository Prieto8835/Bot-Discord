[🇧🇷 Português](README.pt-br.md) | [🇺🇸 English](README.md)

# Discord Welcome Bot 🤖

A Discord bot developed in Python to automate welcome messages for new members joining a server.

## 🎯 Purpose

This project was created to improve the onboarding experience for new members of a Discord server by automatically sending a welcome message with useful information and references to important server channels.

## ⚙️ Features

- Automatically detects when a new member joins the server.
- Sends a welcome message in the configured channel.
- Mentions the newly joined member.
- Provides a link to the server rules channel.
- Directs members to the general chat channel.
- Informs members where live stream notifications will be posted.

## 🛠️ Technologies Used

- Python
- Discord.py
- Discord API

## 📚 Concepts Applied

- Event-driven programming.
- Asynchronous functions (`async` and `await`).
- Discord events (`on_ready` and `on_member_join`).
- Intents and permissions.
- API integration.

## 🚀 How to Run

### 1. Clone the repository

```bash id="a9z3rk"
git clone REPOSITORY_URL
```

### 2. Navigate to the project directory

```bash id="f3n5wm"
cd REPOSITORY_NAME
```

### 3. Install the required library

```bash id="u4j8xs"
pip install discord.py
```

### 4. Configure the bot

- Create an application in the [Discord Developer Portal](https://discord.com/developers/applications).
- Add a bot to your application.
- Enable **Server Members Intent** in the Bot settings.
- Configure the required permissions to view channels, send messages, and mention members.
- Configure the channel IDs used by the code.

### 5. Configure the bot token

Add your bot token to the runtime configuration.

**Important:** Never publish your actual bot token directly in your source code or on GitHub. Use an environment variable to store it securely.

### 6. Run the project

```bash id="w5k2pz"
python welcome.py
```

## 📌 Status

Functional in its initial scope. Developed as part of my Python learning journey and exploration of API integration.

## 🎓 Learning Outcomes

This project provided an opportunity to practice Python through a real-world application, exploring events, asynchronous programming, and integration with the Discord API.
