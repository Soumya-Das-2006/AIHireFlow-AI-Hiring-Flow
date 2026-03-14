# ⬡ AIHireFlow — AI-Powered Hiring Automation System

> Screen resumes, schedule interviews, analyze transcripts, and manage your hiring pipeline — all automated with Groq LLaMA3 AI.

![Python](https://img.shields.io/badge/Python-3.11-blue?style=flat-square)
![FastAPI](https://img.shields.io/badge/FastAPI-0.111-green?style=flat-square)
![Groq](https://img.shields.io/badge/AI-Groq%20LLaMA3-orange?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-purple?style=flat-square)

---

## 🎯 What is AIHireFlow?

AIHireFlow is a complete AI-powered hiring automation platform built for modern HR teams. It automates the most time-consuming parts of the hiring workflow:

| Feature | Description |
|---------|-------------|
| 🔍 **AI Resume Screener** | Upload PDF/DOCX/TXT resumes → AI extracts skills, experience, education → Scores 0–100 → Recommends Reject/Review/Interview |
| 📅 **Interview Scheduler** | Auto-schedules interviews for top candidates → Generates .ICS calendar files → Creates meeting links |
| 📋 **Transcript Analyzer** | Upload interview transcript → AI generates summary, strengths, weaknesses, action items |
| 🤖 **HR Chatbot** | Natural-language interface → "Show top candidates", "Generate report", "Summarize Rahul" |
| ⚡ **n8n Automation** | Background pipelines for resume processing, report emails, and status updates |

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    AIHireFlow Platform                       │
│                                                             │
│  ┌─────────────┐    ┌──────────────────────────────────┐   │
│  │  Frontend   │    │       FastAPI Backend            │   │
│  │  Dashboard  │◄──►│  /api/resume   /api/scheduler    │   │
│  │ (HTML/JS)   │    │  /api/transcript  /api/chatbot   │   │
│  └─────────────┘    │  /api/candidates                 │   │
│                     └────────────┬─────────────────────┘   │
│                                  │                          │
│           ┌──────────────────────┼──────────────┐          │
│           ▼                      ▼              ▼          │
│    ┌─────────────┐    ┌─────────────────┐  ┌──────────┐   │
│    │  SQLite DB  │    │   Groq API      │  │   n8n    │   │
│    │  Candidates │    │  LLaMA3-70B     │  │Automation│   │
│    │  Interviews │    │  Resume Screen  │  │Pipelines │   │
│    │  Reports    │    │  Transcript AI  │  │          │   │
│    └─────────────┘    │  HR Chatbot     │  └──────────┘   │
│                       └─────────────────┘                  │
└─────────────────────────────────────────────────────────────┘
```

---

## 📁 Repository Structure

```
AIHireFlow/
├── app/
│   ├── __init__.py
│   ├── main.py              # FastAPI app entry point
│   ├── db.py                # SQLAlchemy + SQLite setup
│   ├── models.py            # ORM models (Candidate, Interview, TranscriptReport)
│   ├── schemas.py           # Pydantic request/response schemas
│   ├── ai_client.py         # Groq API integration + all AI prompts
│   ├── utils.py             # PDF extraction, ICS generator, email formatter
│   └── routers/
│       ├── __init__.py
│       ├── resume.py        # Resume screening endpoints
│       ├── scheduler.py     # Interview scheduling endpoints
│       ├── transcript.py    # Transcript analysis endpoints
│       ├── chatbot.py       # HR chatbot endpoint
│       └── candidates.py    # Candidate CRUD endpoints
├── frontend/
│   └── index.html           # Single-file dashboard UI
├── n8n/
│   ├── resume_screening_pipeline.json
│   ├── daily_hiring_report.json
│   └── transcript_processing.json
├── ics_files/               # Generated .ics calendar files (auto-created)
├── .env.example             # Environment variables template
├── requirements.txt
├── Dockerfile
├── docker-compose.yml
└── README.md
```

---

## ⚡ Quick Start (Local)

### 1. Clone and setup

```bash
git clone https://github.com/yourname/AIHireFlow.git
cd AIHireFlow

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Configure environment

```bash
cp .env.example .env
# Edit .env and set your GROQ_API_KEY
```

Get your free Groq API key at: **https://console.groq.com**

```env
GROQ_API_KEY=gsk_your_key_here
GROQ_MODEL=llama3-70b-8192
DATABASE_URL=sqlite:///./airhireflow.db
```

### 3. Run the server

```bash
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

### 4. Open the dashboard

```
Dashboard:    http://localhost:8000
API Docs:     http://localhost:8000/docs
ReDoc:        http://localhost:8000/redoc
```

---

## 🐳 Docker Setup

### Using Docker Compose (recommended)

```bash
# Set your API key
echo "GROQ_API_KEY=gsk_your_key_here" > .env

# Start everything (API + n8n)
docker-compose up -d

# Check logs
docker-compose logs -f api
```

Services:
- **AIHireFlow API**: http://localhost:8000
- **n8n Automation**: http://localhost:5678 (admin / airhireflow123)

### Using Docker only

```bash
docker build -t airhireflow .
docker run -p 8000:8000 \
  -e GROQ_API_KEY=your_key_here \
  -v $(pwd)/airhireflow.db:/app/airhireflow.db \
  airhireflow
```

---

## 🔌 API Endpoints

### Resume Screener
```
POST /api/resume/screen           # Upload PDF/DOCX/TXT file
POST /api/resume/screen-text      # Submit raw resume text
```

### Candidates
```
GET  /api/candidates/             # List all (filter by recommendation, min_score)
GET  /api/candidates/stats        # Pipeline statistics
GET  /api/candidates/{id}         # Get single candidate
DELETE /api/candidates/{id}       # Delete candidate
```

### Interview Scheduler
```
POST /api/scheduler/schedule      # Schedule interview → returns ICS
POST /api/scheduler/auto-schedule # Auto-schedule all "interview" candidates
GET  /api/scheduler/interviews    # List all interviews
GET  /api/scheduler/ics/{id}      # Download .ICS calendar file
```

### Transcript Analyzer
```
POST /api/transcript/analyze      # Analyze transcript from JSON body
POST /api/transcript/upload       # Analyze transcript from .txt file
GET  /api/transcript/reports      # List all reports
GET  /api/transcript/reports/{id} # Get single report
```

### HR Chatbot
```
POST /api/chatbot/chat            # Natural language HR queries
```

---

## 💬 Example API Calls

### Screen a resume
```bash
curl -X POST http://localhost:8000/api/resume/screen-text \
  -F "job_title=Python Developer" \
  -F "job_description=3+ years Python, FastAPI, PostgreSQL experience required" \
  -F "resume_text=John Doe, john@example.com, 5 years Python development..."
```

### Chat with HR bot
```bash
curl -X POST http://localhost:8000/api/chatbot/chat \
  -H "Content-Type: application/json" \
  -d '{"message": "Show me the top 3 candidates"}'
```

### Schedule interview
```bash
curl -X POST http://localhost:8000/api/scheduler/schedule \
  -H "Content-Type: application/json" \
  -d '{
    "candidate_id": 1,
    "interview_datetime": "2025-09-15T10:00:00",
    "duration_mins": 45,
    "interviewer_email": "hr@company.com"
  }'
```

---

## 🤖 AI Scoring Logic

```
Score Breakdown (0–100):
  Skills match          → up to 40 points
  Experience relevance  → up to 30 points
  Education             → up to 15 points
  Overall quality       → up to 15 points

Recommendation:
  score < 50  → reject
  50 ≤ score < 70 → review
  score ≥ 70  → interview
```

---

## ⚡ n8n Workflow Setup

1. Open n8n at `http://localhost:5678`
2. Go to **Workflows → Import**
3. Import JSON files from the `n8n/` folder:
   - `resume_screening_pipeline.json` — Full pipeline: upload → AI → score → schedule → notify
   - `daily_hiring_report.json` — Daily 8 AM cron → AI report → email HR
   - `transcript_processing.json` — Transcript upload → AI analysis → email summary
4. Configure your email credentials in n8n settings
5. Activate each workflow

---

## 🚀 Deployment

### Railway
```bash
# Install Railway CLI
npm install -g @railway/cli
railway login
railway init
railway up

# Set environment variable
railway variables set GROQ_API_KEY=your_key
```

### Render
1. Push to GitHub
2. New Web Service → Connect repo
3. Build command: `pip install -r requirements.txt`
4. Start command: `uvicorn app.main:app --host 0.0.0.0 --port $PORT`
5. Add `GROQ_API_KEY` environment variable

### VPS (Ubuntu)
```bash
# Install dependencies
sudo apt update && sudo apt install python3.11 python3-pip -y

# Clone and setup
git clone https://github.com/yourname/AIHireFlow.git
cd AIHireFlow
pip install -r requirements.txt

# Configure
cp .env.example .env && nano .env

# Run with PM2
npm install -g pm2
pm2 start "uvicorn app.main:app --host 0.0.0.0 --port 8000" --name airhireflow
pm2 startup && pm2 save
```

---

## 🎬 90-Second Demo Script

See [DEMO_SCRIPT.md](DEMO_SCRIPT.md) for the complete hackathon demo walkthrough.

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|-----------|
| Backend   | Python 3.11, FastAPI |
| AI Model  | Groq API (LLaMA3-70B) |
| Database  | SQLite (default), PostgreSQL (optional) |
| Frontend  | Vanilla HTML/CSS/JS dashboard |
| Automation| n8n workflows |
| Deployment| Docker, Railway, Render, VPS |

---

## 📄 License

MIT — free to use, modify, and distribute.

---

*Built with ❤️ for hackathons. Powered by Groq AI.*
"# AIHireFlow-AI-Hiring-Flow" 
