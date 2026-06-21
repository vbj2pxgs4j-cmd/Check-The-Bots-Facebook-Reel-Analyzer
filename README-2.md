# 🤖 Check The Bots — Facebook Reel Analyzer

A Python tool to analyze Facebook Reel engagement metrics, detect view spikes, and identify potential bot/artificial inflation using the Meta Graph API.

---

## 📋 What It Does

- Fetches real-time **likes, comments, and views** from any Facebook Reel
- Calculates **Engagement Rate** automatically
- Detects **sudden view spikes** and analyzes whether they are organic or artificial
- Gives a clear **verdict** on whether views are real or bot-inflated

---

## 🔍 Sample Output

```
==================================================
       REEL ANALYSIS REPORT
==================================================
📹 Reel     : Day 29 - Advika Sharma
⏱️  Duration  : 38.9 seconds
👁️  Views     : 34,000
👍 Likes     : 699
💬 Comments  : 151
📊 Engagement: 850 total

==================================================
  ENGAGEMENT RATE CALCULATION
==================================================
  (699 likes + 151 comments)
  ─────────────────────────── × 100
           34,000 views
==================================================
  = 2.50%
==================================================

📋 VERDICT:
  ✅ HEALTHY - 2.50% is above average
  ✅ Real audience engagement confirmed
  ✅ No signs of artificial/bot views

📈 SPIKE ANALYSIS (Jun 17 → Jun 18 2026):
  Views before spike : ~24,000
  Views after spike  : ~34,000
  Overnight jump     : +10,000 views

  MOST LIKELY CAUSE:
  ✅ Facebook algorithm boost
  ✅ Organic viral sharing
  ❌ NOT bots (engagement too high)
  ❌ NOT artificial inflation
==================================================
```

---

## ⚙️ Requirements

- Python 3.8+
- Facebook Developer Account
- Facebook Page Access Token with permissions:
  - `pages_read_engagement`
  - `pages_show_list`
  - `read_insights`

---

## 🚀 Installation

**Step 1 — Clone the repository:**
```bash
git clone https://github.com/yourusername/check-the-bots.git
cd check-the-bots
```

**Step 2 — Create and activate virtual environment:**
```bash
python3 -m venv venv
source venv/bin/activate        # Mac/Linux
venv\Scripts\activate           # Windows
```

**Step 3 — Install dependencies:**
```bash
pip install requests python-dotenv
```

**Step 4 — Create your `.env` file:**
```bash
touch .env
```

Add these values inside `.env`:
```
FB_ACCESS_TOKEN=your_page_access_token_here
FB_VIDEO_ID=your_reel_id_here
FB_PAGE_ID=your_page_id_here
```

---

## 🔑 Getting Your Facebook Access Token

1. Go to [developers.facebook.com/tools/explorer](https://developers.facebook.com/tools/explorer)
2. Select your **Meta App**
3. Under **User or Page** → select your **Facebook Page**
4. Add permissions:
   - `pages_read_engagement`
   - `pages_show_list`
   - `read_insights`
5. Click **Generate Access Token**
6. Copy the token into your `.env` file

---

## 🎯 Getting Your Reel ID

From your Reel URL:
```
https://www.facebook.com/reel/2515763738857141
                                ↑
                          This is your Reel ID
```

---

## ▶️ Usage

```bash
source venv/bin/activate
python check.py
```

---

## 📊 How Engagement Rate Works

```
Engagement Rate = (Likes + Comments) / Views × 100
```

| Rate | Meaning |
|------|---------|
| Below 0.1% | ⚠️ Possible bot views |
| 0.1% - 0.5% | ⚠️ Paid/boosted, low organic |
| 0.5% - 1.5% | ✅ Average |
| 1.5% - 3% | ✅ Healthy |
| Above 3% | 🚀 Excellent |

---

## 🔍 How Spike Detection Works

```
ORGANIC spike pattern:
Day 1: 2,000 views
Day 2: 5,000 views  ← gradual growth
Day 3: 15,000 views ← algorithm boost
Day 4: 8,000 views  ← natural slowdown
Engagement stays 2-5% ✅

BOT spike pattern:
Day 1: 2,000 views
Day 2: 2,100 views
Day 3: 32,000 views ← sudden overnight jump ⚠️
Day 4: 2,000 views  ← drops immediately back
Engagement stays flat ❌
```

---

## 📁 Project Structure

```
check-the-bots/
├── .env              ← Your secret tokens (never share)
├── .gitignore        ← Keeps .env out of GitHub
├── check.py          ← Main analysis script
├── venv/             ← Virtual environment
└── README.md         ← This file
```

---

## 🔒 Security

- **Never share your Access Token** publicly
- The `.env` file is listed in `.gitignore` so it will never be pushed to GitHub
- Tokens expire — regenerate from Meta Developer Portal if you get auth errors

---

## ⚠️ Known Limitations

- Facebook API does **not** expose per-day view history for individual Reels
- Page-level insights show aggregate video views, not per-reel breakdown
- For daily spike data, use **Meta Business Suite → Content → Insights** directly
- Access tokens expire and need to be regenerated periodically

---

## 🛠️ Troubleshooting

| Error | Fix |
|-------|-----|
| `No module named 'requests'` | Run `source venv/bin/activate` first |
| `Missing Permissions` | Regenerate token with correct Page permissions |
| `Malformed access token` | Check `.env` for duplicate/corrupted token |
| `command not found: python` | Use `python3` instead on Mac |
| `Invalid parameter` | Facebook API doesn't support that metric for Reels |

---

## 📄 License

MIT License — free to use and modify.

---

## 👤 Author

Made with ❤️ to fight fake engagement and protect content creators.

---

## 🌟 Support

If this tool helped you, please give it a ⭐ on GitHub!
```
