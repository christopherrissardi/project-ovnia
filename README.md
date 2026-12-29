<div align="center">

# Project Ovnia

**Experimental AI-powered Discord bot built with `discord.py` and `g4f` for conversational prompts and automated server assistance.**

[![Language: Python](https://img.shields.io/badge/Language-Python%203.12-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Framework: discord.py](https://img.shields.io/badge/Framework-discord.py-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discordpy.readthedocs.io/)
[![Status: Experiment](https://img.shields.io/badge/Status-Experiment-orange?style=for-the-badge)](#experimental-context--limitations)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

**English** • [Português (BR)](README.pt-BR.md)

[Overview](#-overview) • [Experimental Context & Limitations](#-experimental-context--limitations) • [Features](#-features) • [Commands](#-commands) • [Installation](#-installation--usage) • [License](#-license)

</div>

---

## 📖 Overview

**Project Ovnia** is an experimental Discord bot created in 2024 to bring conversational AI directly into Discord servers using `discord.py` and `g4f` (`gpt4free`) with `nest_asyncio` support. It exposes simple prefix commands (`!!!`) for querying language models and displaying bot information.

> **Note:** This repository was built as an **experiment and learning exercise**, not a production-ready project.

---

## ⚠️ Experimental Context & Limitations

The original idea behind this repository was to integrate a **capable, completely free AI model** into a Discord bot without relying on paid APIs. Because `g4f` (`gpt4free`) is written in Python, its library was imported directly into the bot's Python codebase so the integration could run natively. However, in 2024, there was no 100% free and native way to access high-quality models — reliable APIs were paid, and the models available for free were all of low quality.

The only viable workaround at the time to use a strong model for free was through the `g4f` (`gpt4free`) Gemini module, which **exclusively worked using browser cookies**. To make it function, it was necessary to extract cookies from the Gemini website and inject them into the bot.

This introduced a **critical security flaw**:
- Every single input sent by any user in any Discord server using the bot was routed to the **personal Gemini account** from which the cookies were extracted.
- From a **development standpoint**, getting it to work was possible.
- From a **security standpoint**, it was **completely unviable**.

Although viable free alternatives exist today, in 2024 they definitely did not. As a result, this repository remains archived as a **learning experience** reflecting the technical constraints, trade-offs, and security lessons encountered at the time.

---

## ✨ Features

| Feature | Description |
| :--- | :--- |
| **🧠 AI Chat Integration** | Connects to `g4f.client.Client` to answer user questions directly in Discord channels |
| **⚡ Async Event Loop Support** | Uses `nest_asyncio` to run nested async AI client calls smoothly inside `discord.py` |
| **🍪 Provider Cookie Config** | Supports configurable provider cookies (`set_cookies`) required by the Gemini backend at the time |
| **💬 Custom Prefix (`!!!`)** | Dedicated command prefix to avoid collisions with other server bots |

---

## 📂 Project Structure

```text
project-ovnia/
├── main.py          # Bot initialization, cookie setup, and Discord commands
├── LICENSE          # MIT License
├── README.md        # Project documentation (English)
└── README.pt-BR.md  # Project documentation (Portuguese)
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

> **Security Warning:** Do not use personal browser cookies in shared or public Discord servers. All user prompts will be associated with the account tied to those cookies.

### 4. Start the bot
```bash
python main.py
```

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

<div align="center">

Made by [**Christopher Rissardi**](https://github.com/christopherrissardi)

</div>
