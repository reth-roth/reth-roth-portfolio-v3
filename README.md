# Reth Roth Portfolio v3 (Python + Node.js)

This project keeps the exact **v2 design** you liked, upgraded to run with a **Node.js (Express)** frontend and a **Python (FastAPI + SQLite)** backend.

## Project Structure
- `frontend/` — Node.js Express server serving your `v2` HTML/CSS/JS design on port `3000`.
- `backend/` — Python FastAPI server with SQLite storing contact form messages on port `8000`.

## Quick Start (Windows PowerShell)

### 1. Start the Python Backend (Terminal 1)
```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

### 2. Start the Node.js Frontend (Terminal 2)
```powershell
cd frontend
npm install
npm start
```

Open **`http://localhost:3000`** in your browser. Contact form submissions will be saved directly into `backend/portfolio.db`.
