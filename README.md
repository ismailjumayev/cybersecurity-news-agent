# 🛡️ Cybersecurity Daily News Agent

An automated Python agent that fetches the most important cybersecurity news
from multiple RSS feeds, analyzes and summarizes them using Groq AI (LLaMA 3.3 70B),
and delivers a daily briefing via Gmail.

## Features
- Monitors 7 major cybersecurity RSS sources
- AI-powered filtering and prioritization with Groq (LLaMA 3.3 70B)
- Turkish summarization with priority categories: Critical / Important / Watch / Info
- Automated email delivery via Gmail SMTP
- Keyword-based pre-filtering to reduce noise

## Tech Stack
- Python 3.12
- Groq API (LLaMA 3.3 70B)
- feedparser
- Gmail SMTP

## Setup

**1. Clone the repository:**
```bash
git clone https://github.com/ismailjumayev/cybersecurity-news-agent.git
cd cybersecurity-news-agent
```

**2. Create virtual environment:**
```bash
python3 -m venv venv
source venv/bin/activate
```

**3. Install dependencies:**
```bash
pip install groq feedparser python-dotenv
```

**4. Configure environment variables:**
```bash
cp .env.example .env
nano .env
```

**5. Run:**
```bash
python3 agent.py
```

## Environment Variables

| Variable | Description |
|----------|-------------|
| `GROQ_API_KEY` | Your Groq API key from console.groq.com |
| `GMAIL_USER` | Your Gmail address |
| `GMAIL_APP_PASSWORD` | Gmail App Password (16 digits) |
| `RECIPIENT_EMAIL` | Email address to receive the briefing |

## RSS Sources
- The Hacker News
- Bleeping Computer
- Dark Reading
- Krebs on Security
- Security Week
- Schneier on Security
- SANS Internet Storm Center

## License
MIT
