# FairHire.ai - Backend

AI-powered asynchronous interview platform built with FastAPI.

## ðŸš€ Quick Start (3 Steps)

### 1ï¸âƒ£ Install uv (if not installed)

```bash
# macOS/Linux
curl -LsSf https://astral.sh/uv/install.sh | sh

# Windows (PowerShell)
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"
```

### 2ï¸âƒ£ Setup Environment

**âš ï¸ Important: All commands must be run from the `backend` directory**

```bash
# Navigate to backend directory
cd backend

# Create virtual environment and install dependencies
uv sync

# Activate virtual environment
# macOS/Linux:
source .venv/bin/activate

# Windows:
.venv\Scripts\activate
```

**Note:**
- The `.env` file ships with local database credentials (`interview_user` / `interview_pass` / `interview_db`)
- PostgreSQL and Redis run locally via Docker — see step 3 below

### 3. Start PostgreSQL + Redis (Docker)

Requires Docker Desktop running.

```bash
# From backend directory:
docker compose up -d postgres redis
```

Wait until `docker ps` shows both containers healthy. Tables are auto-created on the first backend startup.

### 4. Run the Application

**âš ï¸ Make sure you're in the `backend` directory before running these commands**

**Method 1: Using uvicorn (Recommended)**
```bash
# From backend directory:
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

**Method 2: Using Python directly (Alternative)**
```bash
# From backend directory, set PYTHONPATH first:
# macOS/Linux:
export PYTHONPATH=$(pwd)

# Windows:
set PYTHONPATH=%cd%

# Then run:
python app/main.py
```

**That's it!** The API is now running at:
- **API**: http://localhost:8000
- **Swagger Docs**: http://localhost:8000/api/docs
- **ReDoc**: http://localhost:8000/api/redoc

---

## ðŸ“‹ What You Need

- **Python 3.13** (required - newer versions may have compatibility issues)
- **uv** (package manager - installed in step 1)
- **.env file** (already provided with database credentials)

---

## ðŸ› ï¸ Development Workflow

### Adding New Dependencies

```bash
# âœ… CORRECT - Use uv add (updates pyproject.toml)
uv add package-name

# After pulling new code from git
uv sync
```

**Important:** Never use `pip install` - always use `uv add` to ensure dependencies are tracked.

### Running Tests

```bash
pytest
```

### Code Formatting

```bash
# Format code
black app/

# Lint code
ruff check app/
```

---

## ðŸ“š Project Structure

```
backend/
â”œâ”€â”€ app/
â”‚   â”œâ”€â”€ api/endpoints/      # API routes (auth, jobs, candidates, etc.)
â”‚   â”œâ”€â”€ core/               # Config, security, JWT
â”‚   â”œâ”€â”€ models/             # Database models (SQLAlchemy)
â”‚   â”œâ”€â”€ schemas/            # Request/response schemas (Pydantic)
â”‚   â”œâ”€â”€ services/           # Business logic (AI, email, storage)
â”‚   â””â”€â”€ main.py            # FastAPI app entry point
â”œâ”€â”€ tests/                  # Test suite
â”œâ”€â”€ pyproject.toml         # Dependencies (managed by uv)
â”œâ”€â”€ .env                   # Environment variables (provided)
â””â”€â”€ README.md              # This file
```

---

## ðŸ”‘ API Endpoints

Once running, visit http://localhost:8000/api/docs for interactive documentation.

### Main Features

- **Authentication**: Register, login, JWT tokens
- **Jobs**: Create and manage job postings (HR only)
- **Candidates**: Track applicants through interview pipeline
- **Interviews**: Candidates take interviews via unique tokens
- **AI Analysis**: Automatic resume parsing and interview scoring
- **Practice**: AI-powered practice interview sessions
- **Dashboard**: Analytics for HR and candidates

---

## ðŸ§ª Tech Stack

- **Framework**: FastAPI (async)
- **Database**: PostgreSQL (Docker for local dev)
- **ORM**: SQLAlchemy 2.0 (async)
- **AI**: OpenAI GPT-4, Anthropic Claude, Google Gemini
- **Package Manager**: uv
- **Python**: 3.13

---

## ðŸ’¡ Common Commands

```bash
# First time setup
uv sync                                  # Install all dependencies
source .venv/bin/activate                # Activate venv (macOS/Linux)

# Start server (Method 1 - Recommended)
uvicorn app.main:app --reload --port 8000

# Start server (Method 2 - Alternative)
export PYTHONPATH=$(pwd)                 # Set PYTHONPATH
python app/main.py                       # Run with Python

# Add new package
uv add requests

# Run tests
pytest

# Update dependencies
uv sync
```

---

## ðŸ”§ Environment Variables

The `.env` file is already provided with:
- Database credentials pointing to local Docker PostgreSQL (`interview_user` / `interview_pass` / `interview_db`)
- JWT secret (change for production)
- Placeholder AI / AWS / SendGrid keys (fill in as needed)
- CORS allows `http://localhost:3000` and `http://127.0.0.1:3000` for the Next.js frontend

**âš ï¸ Important:**
- Tables are auto-created on first backend startup from SQLAlchemy models (no manual schema setup)
- To reset: `docker compose down -v` (drops volume) then start containers again

---

## â“ Troubleshooting

### "ModuleNotFoundError" when running

```bash
# Make sure you activated the virtual environment
source .venv/bin/activate  # macOS/Linux
.venv\Scripts\activate     # Windows

# And installed dependencies
uv sync
```

### "Command not found: uvicorn"

```bash
# Make sure dependencies are installed
uv sync

# And virtual environment is activated
source .venv/bin/activate

# Alternative: Run using Python directly
export PYTHONPATH=$(pwd)  # Set to current directory
python app/main.py
```

### Port 8000 already in use

```bash
# Kill the process
lsof -ti:8000 | xargs kill

# Or use a different port
uvicorn app.main:app --reload --port 8001
```

---

## ðŸ“– Documentation

For detailed API documentation, visit:
- **CLAUDE.md** - Development guide for AI assistants
- **Swagger UI** - http://localhost:8000/api/docs
- **ReDoc** - http://localhost:8000/api/redoc
- **OpenAPI YAML** - http://localhost:8000/api/openapi.yaml

---

## ðŸ‘¥ Team

**FairHire.ai** - AI-powered hiring platform

- GitHub: https://github.com/Akashog123/ai-recruiting-platform
- License: MIT

---

## ðŸ†˜ Need Help?

1. Check the Swagger docs at http://localhost:8000/api/docs
2. Read CLAUDE.md for detailed development info
3. Open an issue on GitHub

