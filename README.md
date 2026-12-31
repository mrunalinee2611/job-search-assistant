# 💼 Job Search Assistant (n8n)

🤖 A workflow that collects remote job postings, scores them against my skills,
tracks them in Google Sheets and emails me the top matches daily.

## ⚙️ How it works
⏰ Schedule → 🌐 Remotive API → ✂️ Split → 🎯 Score (JavaScript) → 📊 Google Sheets → 🏆 Top 5 → 📧 Gmail

## ✨ Features
- 🔁 Updates existing rows by job ID, so the sheet has no duplicates
- 🎯 Keyword-based scoring with the matched skills shown
- 📬 Daily email summary

## 🚧 Limitations
- 🌍 Remote jobs only, from one source
- 🔍 Keyword matching doesn't check experience level or location
- 📨 The same job can appear in more than one email

📌 Job data: [Remotive](https://remotive.com)
