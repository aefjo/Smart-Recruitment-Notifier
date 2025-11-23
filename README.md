# 📬 Smart Recruitment Email Notifier  
AI-powered recruitment email classifier & Telegram notification system built with **n8n**, **Google Gemini**, and **Gmail API**.

## 📌 Overview
Smart Recruitment Email Notifier adalah sistem otomatis yang mendeteksi email masuk dari Gmail, mengklasifikasikannya menggunakan **AI (Gemini)**, dan mengirimkan notifikasi ke Telegram **hanya jika email tersebut benar-benar dari HR / Recruiter**.

Sistem ini sangat berguna bagi pelamar kerja yang ingin:
- Memisahkan email HR dari spam secara otomatis  
- Tidak melewatkan panggilan interview  
- Mendapat notifikasi cepat melalui Telegram  

---

## 🧠 How It Works

```
Gmail Trigger (email masuk)
       ↓
Edit Fields (membuat konteks email)
       ↓
AI Agent (Gemini – klasifikasi HR vs Spam)
       ↓
Structured Output Parser (format JSON terstruktur)
       ↓
IF Node:
    - Jika spam → stop
    - Jika HR → kirim notifikasi Telegram
       ↓
Telegram Alert (GitHub-style)
```

---

## 🚀 Features
✔ AI-powered email classification  
✔ Detect genuine HR/recruiter emails  
✔ Ignore newsletters, job-portal spam, marketing emails  
✔ Clean Telegram message in GitHub notification style  
✔ Structured JSON output for reliability  
✔ Works automatically every minute (Gmail poll)  

---

## 🗂 Technologies Used
- **n8n Workflow Automation**
- **Google Gemini AI Agent**
- **Gmail API (Trigger)**
- **Telegram Bot API**
- **Structured Output Parsing**
- JavaScript Expressions

---

## 📁 Repository Structure

```
Smart Recruitment Notifier - 09.json    → Workflow utama
README.md                               → Dokumentasi project
/screenshots (opsional)                 → Screenshot workflow & hasil Telegram
```

---

## 📝 Example Output (Telegram)

```
🔎 Recruitment Email Detected

📥 New HR Email Pushed to Your Inbox

👤 Author:
hr@company.com

📝 Subject:
Interview Invitation – Backend Developer

📄 Diff Preview:
Halo Arfan, kami ingin mengundang Anda untuk interview pertama...

🟢 Status: Classified as "HR / Recruiter"
🗂 Repository: Your Career Path
```

---

## 💡 AI Classification Logic
AI Agent mengklasifikasikan email berdasarkan:

**HR Email**
- Dari HR / Recruiter / Talent Acquisition  
- Mengandung jadwal interview  
- Follow up lamaran  
- Assessment test  
- Hiring manager messages  

**Spam**
- Newsletter job portal  
- Notifikasi otomatis  
- Promosi, marketing  
- Email mass-mailing  

---

## 🛠 Setup Instructions

### 1. Import Workflow
Buka n8n → *Import from File* → pilih `Smart Recruitment Notifier - 09.json`

### 2. Setup Credentials
Pastikan semua kredensial disiapkan:

- Gmail OAuth2  
- Google Gemini API Key  
- Telegram Bot API  

### 3. Jalankan Workflow  
Aktifkan Gmail Trigger dan workflow berjalan otomatis setiap menit.

---

## 🖼️ Recommended Screenshots
Agar repo terlihat profesional, tambahkan:

- Tampilan Gmail Trigger  
- Tampilan AI Agent & output parser  
- Screenshot hasil Telegram  
- Diagram workflow n8n  

Letakkan dalam folder `/screenshots`.

---

## 🔮 Future Enhancements
- Extract company name & interview date automatically  
- Integrasi ke Google Calendar  
- Label otomatis di Gmail  
- Menyimpan semua email HR ke Notion / Airtable  
- Priority scoring untuk HR email penting

---

## 👤 Author
**Arfan Fadillah**  
Mobile Developer & Automation Enthusiast  
- Instagram: [@aefjocode](https://www.instagram.com/aefjocode)  
- YouTube: [@AefjoCode](https://www.youtube.com/@AefjoCode)

---

## ⭐ Support
Jika proyek ini bermanfaat, berikan ⭐ pada repository GitHub.
