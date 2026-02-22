# 🧠 Ghostwriter – AI DevOps Commit Analyzer

Ghostwriter is an AI-powered DevOps automation workflow built using n8n, Google Gemini AI, and GitHub Webhooks.

It automatically analyzes every Git push, generates structured documentation, calculates commit risk & quality scores, logs analytics to Google Sheets, and sends real-time Telegram notifications.

---

## ⚙️ How It Works

GitHub Push  
→ Fetch Commit Details  
→ Gemini AI Analysis  
→ JSON Parsing  
→ Risk + Quality Scoring  
→ Google Sheets Logging  
→ Telegram Alert  

---

## 🔍 What It Analyzes

For every commit, Ghostwriter automatically:

- Detects commit type (feature / bugfix / refactor / chore)
- Generates plain-English summary
- Determines impact level (Low / Medium / High)
- Calculates commit risk score
- Calculates commit quality score (1–10)
- Tracks lines added & deleted
- Logs repository & author info

---

## 📊 Risk Scoring Logic

Risk is calculated based on:
- Impact level
- Total lines changed
- Large code modifications

Risk Levels:
- Low (Score 1)
- Medium (Score 2)
- High (Score 3)

---

## 📈 Quality Score Logic

Quality score (1–10) is evaluated based on:
- Commit message clarity
- Commit size
- Type of change
- Change volume penalties

---

## 📂 Data Logging

All commit analytics are logged into:

- Google Sheets (for tracking & reporting)
- Telegram (real-time DevOps alert)

This enables:
- Trend analysis
- Risk monitoring
- Dev activity insights
- Lightweight DevOps reporting

---

## 🛠 Tech Stack

- n8n (Workflow Automation)
- Google Gemini AI
- GitHub Webhooks
- Google Sheets API
- Telegram Bot API
- JavaScript (custom scoring logic)

---

## 🔐 Security

- OAuth2 authentication
- No API keys stored in repository
- Credentials managed securely inside n8n

---

## 🎯 Use Cases

- DevOps Monitoring
- Commit Risk Detection
- Code Quality Tracking
- AI-powered Documentation Automation
- Engineering Analytics

---

## 🚀 Future Improvements

- Weekly risk summary report
- Slack integration
- Dashboard visualization
- Critical commit alert system
- Anomaly detection

---

## 👨‍💻 Author

Shawndhar  
Full Stack Developer

---

> “Turning every Git commit into actionable intelligence.”