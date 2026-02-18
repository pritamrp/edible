# Edible Arrangements — AI Gift Concierge

AI-powered gift discovery experience that helps customers find the perfect gift through conversational interaction.

## Tech Stack

| Layer | Technology |
|-------|------------|
| Backend | Python 3.11+ / FastAPI |
| Database | SQLite |
| ORM | SQLAlchemy 2.0 |
| AI | Anthropic Claude API |
| Frontend | Next.js 14 (coming soon) |

## Project Structure

```
Edible/
├── .venv/                  # Python virtual environment
├── requirements.txt        # Python dependencies
├── README.md
├── CLAUDE_CODE_PLAN.md     # Detailed project spec
│
└── backend/
    ├── .env                # Environment variables
    ├── alembic.ini         # Database migrations config
    ├── edible_poc.db       # SQLite database (created on first run)
    ├── alembic/
    │   └── versions/       # Migration files
    └── app/
        ├── main.py         # FastAPI entry point
        ├── config.py       # Settings
        ├── database.py     # DB connection
        ├── models.py       # SQLAlchemy models
        ├── schemas.py      # Pydantic schemas
        ├── base.py         # SQLAlchemy base
        ├── routers/
        │   ├── chat.py     # POST /api/chat
        │   ├── search.py   # POST /api/search
        │   └── analytics.py# POST /api/analytics/*
        ├── services/
        │   ├── intent_service.py    # Intent extraction (Claude)
        │   ├── curation_service.py  # Product curation (Claude)
        │   └── edible_client.py     # Edible API client
        └── prompts/
            ├── intent_extractor.py
            └── product_curator.py
```

## Setup

### 1. Clone and navigate to project
```bash
cd C:\Users\prita\Desktop\Edible
```

### 2. Create virtual environment
```bash
python -m venv .venv
```

### 3. Activate virtual environment

**Windows PowerShell:**
```powershell
.\.venv\Scripts\Activate
```

**Windows CMD:**
```cmd
.venv\Scripts\activate.bat
```

**Linux/Mac:**
```bash
source .venv/bin/activate
```

### 4. Install dependencies
```bash
pip install -r requirements.txt
```

### 5. Configure environment variables

Edit `backend/.env`:
```env
ANTHROPIC_API_KEY=sk-ant-your-key-here
DATABASE_URL=sqlite:///./edible_poc.db
EDIBLE_API_URL=https://www.ediblearrangements.com/api/search/
```

### 6. Run database migrations
```bash
cd backend
alembic upgrade head
```

### 7. Start the server
```bash
cd backend
uvicorn app.main:app --reload --port 8000
```

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/health` | Health check |
| POST | `/api/chat` | Main chat endpoint |
| POST | `/api/search` | Product search proxy |
| POST | `/api/analytics/click` | Track product clicks |
| POST | `/api/analytics/convert` | Mark session converted |

### API Documentation

Once the server is running, visit:
- Swagger UI: http://localhost:8000/docs
- ReDoc: http://localhost:8000/redoc

## Example Chat Request

```bash
curl -X POST http://localhost:8000/api/chat \
  -H "Content-Type: application/json" \
  -d '{
    "message": "I need a birthday gift for my mom",
    "session_id": null,
    "history": []
  }'
```

## Database

The app uses SQLite stored at `backend/edible_poc.db`. Tables:

- **sessions** — Anonymous session tracking
- **conversations** — Message history per session
- **intent_logs** — Extracted intents (occasion, recipient, etc.)
- **product_clicks** — What products were clicked

## AI Pipeline

```
User Message
     │
     ▼
┌─────────────────────────────┐
│  Stage 1: Intent Extraction │
│  Model: Claude Sonnet       │
│  Output: Structured JSON    │
└──────────────┬──────────────┘
               │
               ▼
       Edible API Search
               │
               ▼
┌─────────────────────────────┐
│  Stage 2: Product Curation  │
│  Model: Claude Haiku        │
│  Output: Top 3-5 picks      │
└─────────────────────────────┘
```

## License

Internal POC — Not for distribution.
