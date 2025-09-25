## Utility Invoice Analyzer (FastAPI + React)

Modern full-stack app to upload an Italian electricity/gas invoice PDF, extract structured data via OpenAI (GPT-5, Structured Outputs), and display the resulting JSON in a glass-morphism dark UI with EY Yellow accents.

### Stack
- Backend: FastAPI, Python 3.11, Uvicorn, Pydantic v2, OpenAI SDK v1, python-multipart
- Frontend: React + TypeScript (Vite), TailwindCSS, Framer Motion, lucide-react, react-json-view
- Tooling: ruff/black (backend), ESLint/Prettier (frontend)

### Prerequisites
- Python 3.11+
- Node 18+
- OpenAI API key

### Environment
Backend expects `backend/.env` with:

```
OPENAI_API_KEY=sk-...
```

Do NOT expose the API key on the frontend.

### Run (local)
Backend:

```
pip install -r backend/requirements.txt
uvicorn app.main:app --reload --app-dir backend --port 8000
```

Frontend:

```
cd frontend
npm i
npm run dev
```

Open `http://localhost:5173`.

### Run (Docker Compose)

```
# Create backend/.env with OPENAI_API_KEY first
docker compose up --build
```

Services:
- API: http://localhost:8000
- Web: http://localhost:5173

### Tests

Backend unit & integration tests:

```
cd backend
pytest -q
```

### API
- POST `/api/analyze` (multipart/form-data, field `file`):
  - Accepts only PDF; max 20MB
  - Returns `{ ok: true, data: <JSON> }` or `{ ok: false, error: <msg> }` on error

### Notes
- Temperature fixed at 0 for deterministic extraction.
- Dates normalized to YYYY-MM-DD; amounts as numbers with dot decimal.
- The UI is in English; accent color uses `--ey-yellow`.
- CORS is open for local dev. Rate limiting 10 req/min/IP.


