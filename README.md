# 🔐 CyberGuru: All-in-One Security App

A multilingual cybersecurity toolkit built with Streamlit.

## Features
- 📘 **Cybersecurity Learning Center** — Tips, topic explainers, and quizzes
- 📝 **User Registration** — Generates a PIN from your word (English/Hindi/Gujarati) via Devanagari transliteration
- 🔓 **Login** — via TOTP OTP (Google Authenticator) or PIN
- 🧠 **Forgot PIN** — Recover via security questions

## Run Locally

```bash
pip install -r requirements.txt
streamlit run app.py
```

## Deploy on Streamlit Cloud
1. Push this repo to GitHub
2. Go to [share.streamlit.io](https://share.streamlit.io)
3. Connect your repo and set `app.py` as the main file
4. Click **Deploy**

> ⚠️ Note: User data is stored in `users.csv` on the server filesystem. On Streamlit Cloud, this resets on each reboot. For persistent storage, consider upgrading to a database like SQLite or Firebase.
