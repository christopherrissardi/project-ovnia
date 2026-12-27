<div align="center">

# 🤖 Project Ovnia

**AI-powered Discord bot built with `discord.py` and `g4f` for conversational prompts and automated server assistance.**

[![Language: Python](https://img.shields.io/badge/Language-Python%203.12-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Framework: discord.py](https://img.shields.io/badge/Framework-discord.py-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discordpy.readthedocs.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

[Overview](#-overview) • [Features](#-features) • [Commands](#-commands) • [Installation](#-installation) • [License](#-license)

</div>

---

## 📖 Overview

**Project Ovnia** is a Discord bot designed to bring conversational AI directly into Discord servers using `discord.py` and `g4f` (`gpt4free`) with `nest_asyncio` support. It exposes simple prefix commands (`!!!`) for querying language models and displaying bot information.

---

## ✨ Features

| Feature | Description |
| :--- | :--- |
| **🧠 AI Chat Integration** | Connects to `g4f.client.Client` to answer user questions directly in Discord channels |
| **⚡ Async Event Loop Support** | Uses `nest_asyncio` to run nested async AI client calls smoothly inside `discord.py` |
| **🍪 Provider Cookie Config** | Supports configurable provider cookies (`set_cookies`) for supported backends |
| **💬 Custom Prefix (`!!!`)** | Dedicated command prefix to avoid collisions with other server bots |

---

## 📂 Project Structure

```text
project-ovnia/
├── main.py      # Bot initialization, cookie setup, and Discord commands
├── LICENSE      # MIT License
└── README.md    # Project documentation
```

---

## 💬 Commands

| Command | Description |
| :--- | :--- |
| `!!!projectovnia` | Displays project information and bot overview |
| `!!!ia` | Shows AI assistant usage instructions |
| `!!!gpt4 <question>` | Sends a prompt to the GPT-4 provider |
| `!!!ovnia <question>` | Queries the Ovnia AI assistant |

---

## 🚀 Installation & Usage

### 1. Clone the repository
```bash
git clone https://github.com/christopherrissardi/project-ovnia.git
cd project-ovnia
```

### 2. Install dependencies
```bash
pip install discord.py g4f nest_asyncio
```

### 3. Configure your bot token
Set your Discord bot token and any optional provider cookies in `main.py` (or via environment variables) before running.

### 4. Start the bot
```bash
python main.py
```

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

<div align="center">

Made with ☕ by [**Christopher Rissardi**](https://github.com/christopherrissardi)

</div>