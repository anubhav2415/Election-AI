# 🗳️ Election Process Assistant

An AI-powered chatbot that helps users understand the democratic election process — voter registration, the Electoral College, vote counting, campaign finance, recounts, and more.

Built with vanilla HTML, CSS, and JavaScript. Powered by the [Anthropic Claude API](https://www.anthropic.com).

---

## ✨ Features

- 💬 Real-time AI chat powered by Claude (claude-sonnet)
- 🗳️ Covers the full election process — registration, primaries, voting, counting, certification
- ⚡ Quick-start suggestion chips for common questions
- 🔄 Conversation memory within a session (multi-turn)
- 🌗 Light & dark mode support
- 📱 Fully responsive design
- 🏛️ Nonpartisan, accurate, plain-language answers

---

## 🚀 Getting Started

### 1. Clone the repo

```bash
git clone https://github.com/YOUR_USERNAME/election-assistant.git
cd election-assistant
```

### 2. Get an Anthropic API Key

- Go to [console.anthropic.com](https://console.anthropic.com)
- Create an account and generate an API key

### 3. Add your API key

Open `index.html` and replace the placeholder on this line:

```js
const ANTHROPIC_API_KEY = "YOUR_API_KEY_HERE";
```

### 4. Open in browser

Just open `index.html` directly in your browser — no build step, no server needed.

```bash
open index.html
```

---

## 📁 Project Structure

```
election-assistant/
└── index.html       # Complete single-file app (HTML + CSS + JS)
└── README.md        # This file
```

---

## 🛠️ Tech Stack

| Layer     | Technology              |
|-----------|-------------------------|
| Frontend  | HTML5, CSS3, JavaScript |
| AI Model  | Claude Sonnet (Anthropic) |
| API       | Anthropic Messages API  |

---

## ⚠️ Important Note

This project calls the Anthropic API directly from the browser. This is fine for local development and demos, but **do not expose your API key publicly** in a deployed/hosted version. For production, route API calls through a backend server.

---

## 📄 License

MIT
