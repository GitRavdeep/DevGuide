# DevGuide AI — Team Guidelines Chatbot

An AI-powered chatbot that answers your team's questions based on your development guidelines. Paste your guidelines, share the link, and your team gets instant, accurate answers.

---

## Quick Start (Local)

```bash
# 1. Clone or download this folder

# 2. Install dependencies
npm install

# 3. Set your Anthropic API key
#    Linux/Mac:
export ANTHROPIC_API_KEY=sk-ant-xxxxx
#    Windows (PowerShell):
$env:ANTHROPIC_API_KEY="sk-ant-xxxxx"

# 4. Start the server
npm start

# 5. Open in browser
#    http://localhost:3000
```

Get your API key at: https://console.anthropic.com/settings/keys

---

## Deploy & Share with Your Team

### Option A: Render (Free — Recommended)

1. Push this folder to a **GitHub repo**
2. Go to [render.com](https://render.com) → **New Web Service**
3. Connect your GitHub repo
4. Settings:
   - **Build Command:** `npm install`
   - **Start Command:** `npm start`
5. Add Environment Variable:
   - Key: `ANTHROPIC_API_KEY`
   - Value: `sk-ant-xxxxx`
6. Click **Deploy** → Share the URL with your team!

### Option B: Railway

1. Go to [railway.app](https://railway.app) → **New Project → Deploy from GitHub**
2. Connect your repo
3. Add variable: `ANTHROPIC_API_KEY` = `sk-ant-xxxxx`
4. Railway auto-detects Node.js and deploys
5. Share the generated URL with your team

### Option C: Any VPS / Server

```bash
# On your server
git clone <your-repo-url>
cd devguide-ai
npm install
export ANTHROPIC_API_KEY=sk-ant-xxxxx
npm start
# Runs on port 3000 (set PORT env var to change)
```

Use a reverse proxy (nginx) + a domain for production.

---

## How It Works

1. **You or your team** open the app and paste development guidelines
2. **AI answers** questions using ONLY the loaded guidelines
3. If something isn't covered, it tells you instead of guessing
4. Conversation memory keeps context for follow-up questions

## Project Structure

```
devguide-ai/
├── server.js          # Express server (proxies API calls securely)
├── public/
│   └── index.html     # Full frontend (single file, no build step)
├── package.json
└── README.md
```

## Tips

- **Pre-load guidelines:** Edit `public/index.html` and change the `SAMPLE` variable to your actual guidelines — your team won't need to paste anything
- **API costs:** Uses Claude Sonnet which is affordable. Each question costs ~$0.003–$0.01
- **Security:** The API key stays on the server — never exposed to the browser
