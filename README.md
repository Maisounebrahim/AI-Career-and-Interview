# CareerCompass AI — AI Career & Interview Coach

A locally hosted, privacy-first career coaching web application developed by **Team Head & Hand** for fresh computing graduates. Built around the Human-Centered AI (HCAI) principle of **User Control and Agency** (*"The AI guides. The user decides."*), it supports **English and Arabic (RTL)** workflows for CV building, evaluation, optimization, job matching, mock interviews, rejection analysis, and job offer review.

---

## Features

### 1. Conversational AI Career Coach (Tool-Calling Agent)
- Real-time NDJSON streaming chat (`/api/chat/stream`) in **English and Arabic**.
- Server-side allowlisted tool calling (`chat_agent.py`) that executes real backend services and renders structured cards directly in the conversation.
- Direct CV file attachment (`.pdf`, `.docx`, `.txt`) inside chat.

### 2. Seven Core Career Services
| # | Service | Description | AI Required |
|---|---------|-------------|:-----------:|
| 1 | **Create & Export CV** | Live preview, 3 templates (`professional`, `modern`, `simple`), English/Arabic RTL support, AI summary & bullet helpers, and PDF/DOCX export | Optional |
| 2 | **Optimize CV (User Control)** | Side-by-side phrasing suggestions with individual **Accept / Edit / Reject** controls; saves original snapshots in `cv_versions` before creating a revised CV | Yes |
| 3 | **Evaluate CV** | 7-dimension quality rubric (1–10), strengths, weaknesses, and prioritized improvements tailored to an optional target role | Yes |
| 4 | **Job Match Analysis** | Compares CV against a job description, highlights evidence, missing ATS keywords, and separates *Confirmed Gaps* from *Missing Info* | Yes |
| 5 | **Mock Interviews** | One-question-at-a-time practice (Behavioral/Technical/HR/Situational), STAR feedback, retry option, and final performance report | Yes |
| 6 | **Rejection Analysis** | Separates *Facts* from *Hypotheses* and creates an immediate, short-term, and long-term recovery plan | Yes |
| 7 | **Job Offer Review** | Summarizes terms, flags contract concerns by severity, lists HR clarification questions, and drafts a negotiation message (career guidance, not legal advice) | Yes |

### 3. Interactive 3-Stage Onboarding & Low-Vision Accessibility
- **Stage 1 — The System Does It (Steps 1–3):** Introduces *User Control and Agency*, persona lenses (**Mostafa**, **Nour Hassan**, **Salma Adel**), service discovery, and a synthetic walkthrough.
- **Stage 2 — Co-pilot (Steps 4–5):** Live guided practice (`/api/evaluate`, `/api/offer/review`) and the interactive **User Control Lab** (`/api/optimize/apply`).
- **Stage 3 — The User Does It (Steps 6–7):** Transitions to independent workspace use with collapsible contextual page guides and 1-click synthetic sample loaders.
- **Accessibility (WCAG 2.2 AA aligned):** Persistent **Large Text (`A+`)** and **High Contrast (`◐`)** toggles, full keyboard navigation (`Tab`, `ArrowLeft/Right`, `Escape`), `prefers-reduced-motion` support, and ARIA live announcements.

---

## Technology Stack

- **Backend:** Python 3.10+, Flask, Flask-CORS, SQLite (`WAL` mode)
- **AI Layer:** Google Gemini (`gemini-3.5-flash-lite`) via OpenAI-compatible Python SDK (configurable for OpenAI / Azure / compatible providers)
- **Frontend:** HTML5, Tailwind CSS (CDN), Vanilla JavaScript (`static/index.html`, `static/onboarding.js`)
- **Documents:** `PyPDF2` (PDF parsing), `ReportLab` + `arabic-reshaper` + `python-bidi` (English & Arabic RTL PDF export), `python-docx` (DOCX import/export)

---

## Project Structure

```text
project/
├── app.py                  # Flask server & REST / streaming API routes
├── chat_agent.py           # Gemini function-calling agent & allowlisted tool executor
├── ai_service.py           # AI client factory, retry logic & structured prompts
├── config.py               # Environment & path configuration loader
├── database.py             # SQLite schema (11 tables) & CRUD helpers
├── doc_utils.py            # PDF/DOCX extraction & English/Arabic CV export
├── requirements.txt        # Python dependencies
├── start.bat               # One-click Windows setup & launcher
├── .env.example            # Environment variable template
├── .gitignore              # Excludes secrets, DB, uploads, venv, cache
├── static/
│   ├── index.html          # Single-page frontend application (8 views)
│   └── onboarding.js       # 3-stage interactive onboarding & contextual guides
├── data/                   # Auto-created at runtime (stores career_coach.db)
├── uploads/                # Auto-created at runtime (stores uploaded documents)
└── tests/
    ├── test_app.py             # Unit tests for API & SQLite CRUD
    ├── test_comprehensive.py   # Integration, regression & onboarding tests
    └── gemini_smoke_test.py    # Live Gemini API connectivity check
```

---

## Installation & Setup

### Prerequisites
- **Python 3.10+** installed and added to `PATH`
- A **Google Gemini API Key** (or any OpenAI-compatible API key)

### Step 1: Clone the Repository
```bash
git clone <YOUR_GITHUB_REPO_URL>
cd <REPO_FOLDER_NAME>
```

### Step 2: Configure API Keys (`.env.local`)
1. Copy `.env.example` to `.env.local`:
   - **Windows:**
     ```bash
     copy .env.example .env.local
     ```
   - **macOS / Linux:**
     ```bash
     cp .env.example .env.local
     ```
2. Edit `.env.local` and paste your API key:
   ```env
   AI_PROVIDER=gemini
   AI_API_KEY=your-actual-gemini-api-key
   AI_MODEL=gemini-3.5-flash-lite
   AI_API_BASE=[https://generativelanguage.googleapis.com/v1beta/openai/](https://generativelanguage.googleapis.com/v1beta/openai/)

   FLASK_SECRET_KEY=replace-with-a-random-secret
   FLASK_PORT=3000
   FLASK_DEBUG=false
   ```

#### Supported AI Providers
| Provider | `.env.local` Configuration |
|----------|----------------------------|
| **Google Gemini (Default)** | Get key from [aistudio.google.com/apikey](https://aistudio.google.com/apikey); keep `AI_PROVIDER=gemini` and `AI_API_BASE=https://generativelanguage.googleapis.com/v1beta/openai/` |
| **OpenAI** | Set `AI_PROVIDER=openai`, `AI_MODEL=gpt-4o-mini`, remove `AI_API_BASE` |
| **Azure / Compatible** | Set `AI_PROVIDER=compatible`, `AI_API_BASE=https://your-endpoint/v1`, and your model name |

> **Security Note:** `.env.local` is listed in `.gitignore`. Never commit real API keys to GitHub.

### Step 3: Install Dependencies & Run

**Option A — Quick Start (Windows):**
Double-click `start.bat` to create the virtual environment, install dependencies, and start the server.

**Option B — Manual Setup (Windows / macOS / Linux):**
```bash
# 1. Create a virtual environment
python -m venv venv

# 2. Activate it
# Windows (CMD):
venv\Scripts\activate
# Windows (PowerShell):
.\venv\Scripts\Activate.ps1
# macOS / Linux:
source venv/bin/activate

# 3. Install dependencies
python -m pip install -r requirements.txt

# 4. Run the server
python app.py
```

### Step 4: Open the App
Open **[http://localhost:3000](http://localhost:3000)** in your browser.

> **Without an API Key:** CV Creation, live preview, local saving, and PDF/DOCX export work offline without AI. AI-powered tabs show a setup notice until `AI_API_KEY` is configured.

---

## API Endpoints Overview

| Category | Endpoints | Purpose |
|----------|-----------|---------|
| **System** | `GET /api/status` | Server health, AI availability, active provider & model |
| **Chat Agent** | `POST /api/chat`, `POST /api/chat/stream`, `GET/DELETE /api/chat/conversations/<id>` | Streaming & JSON chat agent + conversation history |
| **CV Builder** | `GET/POST /api/cvs`, `GET/PUT/DELETE /api/cvs/<id>`, `GET /api/cvs/<id>/export/pdf`, `GET /api/cvs/<id>/export/docx` | CV CRUD, version snapshots, and PDF/DOCX export |
| **AI Writing** | `POST /api/ai/generate-summary`, `POST /api/ai/generate-description` | Generate CV summary & experience bullets from user facts |
| **Evaluation** | `POST /api/evaluate`, `GET /api/evaluations` | 7-dimension CV evaluation & history |
| **Optimization** | `POST /api/optimize`, `PUT /api/optimize/suggestion/<id>`, `POST /api/optimize/apply` | Per-suggestion Accept/Edit/Reject & non-destructive apply |
| **Job Match** | `POST /api/match` | CV vs. job description matching & gap analysis |
| **Interviews** | `POST /api/interview/start`, `POST /api/interview/<id>/question`, `POST /api/interview/<id>/answer`, `GET /api/interview/<id>/report` | Interactive mock interview workflow & final report |
| **Rejection** | `POST /api/rejection/analyze`, `GET /api/rejections` | Fact vs. hypothesis rejection analysis & action plan |
| **Offer Review** | `POST /api/offer/review`, `GET /api/offers` | Offer terms breakdown, risk flags & negotiation draft |
| **Documents** | `POST /api/upload`, `POST /api/extract-text`, `GET/DELETE /api/documents/<id>` | Upload & text extraction for PDF, DOCX, TXT (max 16 MB) |

---

## Running Tests

```bash
# Run full unit, integration, regression & onboarding test suite
python -m pytest tests/test_app.py tests/test_comprehensive.py -v

# Optional: verify live Gemini API connection
python tests/gemini_smoke_test.py
```

---

## Privacy & Local Data
- All CVs, chat histories, evaluations, and uploaded documents stay **local** in `data/career_coach.db` and `uploads/`.
- Data is sent to the configured AI API **only** when the user explicitly triggers an AI feature.
- To reset local data, stop the server and delete `data/career_coach.db` and the contents of `uploads/`.