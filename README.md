<p align="center">
  <img src="https://img.shields.io/badge/CyberGuard_AI-National_Cyber_Crime_Complaint_System-1a365d?style=for-the-badge&logo=shield&logoColor=white" alt="CyberGuard AI">
</p>

<h1 align="center">CyberGuard AI</h1>

<p align="center">
  <strong>Multilingual AI-Powered Cyber Crime Complaint System</strong><br>
  File, track, and manage cyber crime complaints in 23 Indian languages with AI assistance.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Gemini_AI-4285F4?style=flat-square&logo=google&logoColor=white" alt="Gemini AI">
  <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite">
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS">
</p>

---

# Features

| Feature | Description |
|---|---|
| AI Chat Assistant | Guided complaint filing through conversational AI (powered by Google Gemini) |
| 23 Languages | Full support for all scheduled Indian languages including Hindi, Tamil, Bengali, Telugu, etc. |
| Voice Input | Speech-to-text for hands-free complaint filing |
| Smart Forms | Auto-filled complaint forms based on AI conversation |
| Complaint Tracking | Track complaint status using ticket ID (`CGAI-YYYYMMDD-XXXX`) |
| Admin Dashboard | Secure admin panel to review, manage, and update complaint statuses |
| Evidence Upload | Upload evidence files with AI-powered text extraction |
| Email Notifications | Automatic email confirmations to users and admins via SMTP |
| JWT Authentication | Secure admin access with JWT-based authentication |

---

# Architecture

```text
guardia-lingua/
├── backend/
│   ├── main.py
│   ├── config.py
│   ├── database.py
│   ├── models/
│   │   ├── user.py
│   │   ├── complaint.py
│   │   ├── evidence.py
│   │   ├── admin.py
│   │   └── conversation.py
│   ├── routes/
│   │   ├── chat.py
│   │   ├── complaint.py
│   │   ├── admin.py
│   │   └── ai.py
│   ├── services/
│   │   ├── gemini_service.py
│   │   ├── translation_service.py
│   │   ├── complaint_service.py
│   │   ├── conversation_service.py
│   │   ├── email_service.py
│   │   ├── auth_service.py
│   │   └── validation_service.py
│   ├── schemas/
│   ├── utils/
│   └── requirements.txt
│
└── frontend/
    ├── src/
    │   ├── App.tsx
    │   ├── pages/
    │   │   ├── HomePage.tsx
    │   │   ├── ComplaintPage.tsx
    │   │   ├── TrackPage.tsx
    │   │   ├── AdminLoginPage.tsx
    │   │   └── AdminDashboard.tsx
    │   ├── services/
    │   │   └── api.ts
    │   ├── components/
    │   └── contexts/
    ├── vite.config.ts
    └── package.json
```

---

# Quick Start

## Prerequisites

- Python 3.10+
- Node.js 18+
- Google Gemini API Key — https://aistudio.google.com/apikey

## 1. Clone & Setup Backend

```bash
cd backend

python3 -m venv .venv
source .venv/bin/activate    # Windows: .venv\Scripts\activate

pip install -r requirements.txt

cp .env.example .env
# Edit .env and configure your environment variables
```

## 2. Configure Environment Variables

Edit `backend/.env`:

```env
GEMINI_API_KEY=your_gemini_api_key_here
DATABASE_URL=sqlite:///./cyberguard.db
SMTP_EMAIL=your_email@gmail.com
SMTP_PASSWORD=your_gmail_app_password
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
ADMIN_EMAIL=admin@gmail.com
ADMIN_PASSWORD=admin3967
JWT_SECRET=change_this_secret_in_production
```

For PostgreSQL:

```env
DATABASE_URL=postgresql+psycopg://user:pass@localhost:5432/cyberguard_db
```

## 3. Start Backend

```bash
cd backend
source .venv/bin/activate

python -m uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

The API will be available at:

```
http://localhost:8000
```

On first startup:

- Database tables are created automatically
- Default admin account is seeded

## 4. Start Frontend

```bash
cd frontend

npm install

npm run dev
```

The frontend will be available at:

```
http://localhost:8080
```

---

# API Reference

## Chat

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/chat` | Send message to AI assistant |

## Complaints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/complaint/create` | Submit a complaint |
| POST | `/complaint/upload` | Upload evidence |
| GET | `/complaint/{ticket_id}` | Track complaint |

## Admin (JWT Protected)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/admin/login` | Admin login |
| GET | `/admin/complaints` | List complaints |
| PUT | `/admin/update-status` | Update complaint status |

## AI Utilities

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/ai/detect-language` | Detect language |
| POST | `/ai/translate` | Translate text |
| POST | `/ai/speech-to-text` | Speech to text |
| POST | `/ai/text-to-speech` | Browser TTS |

Swagger UI:

```
http://localhost:8000/docs
```

---

# Supported Languages

English

Hindi

Bengali

Tamil

Telugu

Kannada

Malayalam

Marathi

Gujarati

Odia

Punjabi

Assamese

Urdu

Konkani

Manipuri

Nepali

Sanskrit

Sindhi

Dogri

Maithili

Bodo

Santali

Kashmiri

---

# Admin Access

| Field | Default Value |
|-------|---------------|
| Email | `admin@gmail.com` |
| Password | `admin3967` |

Admin panel:

```
http://localhost:8080/admin
```

---

# Complaint Types

The system supports more than 33 cyber crime categories including:

- UPI / Payment Fraud
- Credit/Debit Card Fraud
- Phishing / Vishing / Smishing
- Social Media Hacking
- Identity Theft
- Sextortion
- Blackmail
- Ransomware
- Malware Attacks
- E-Commerce Fraud
- Job Fraud
- Employment Scam
- Data Breach
- Data Theft
- And many more

---

# Configuration

## Database Options

| Database | DATABASE_URL |
|----------|--------------|
| SQLite | `sqlite:///./cyberguard.db` |
| PostgreSQL | `postgresql+psycopg://user:pass@host:5432/dbname` |

## Gmail SMTP

To configure Gmail SMTP:

1. Open Google Account Security.
2. Enable Two-Step Verification.
3. Generate an App Password.
4. Use the generated password as `SMTP_PASSWORD`.

---

# Ticket ID Format

```
CGAI-YYYYMMDD-XXXX
```

Example:

```
CGAI-20260326-4821
```

---

# Development

## Backend

```bash
uvicorn main:app --reload --port 8000
```

Swagger:

```
http://localhost:8000/docs
```

## Frontend

```bash
npm run dev

npm run build

npm test

npm run lint
```

---

# License

This project is part of the National Cyber Crime Complaint System initiative.

---

<p align="center">
Built for India • Powered by AI • Available in 23 Languages
</p>
