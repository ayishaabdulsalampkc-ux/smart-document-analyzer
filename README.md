# Smart Document Analyzer (RAG + Gemini)

Full-stack demo: upload PDFs, index chunks with **sentence-transformers** + **Chroma**, answer questions with **Google Gemini** using strict context-only prompting. Optional **JWT** auth, **summarization**, and **SSE streaming**.

## Architecture

- **Backend**: Python **FastAPI** (`backend/app/`)
  - `services/loader.py` — PDF text per page (`pdfplumber`)
  - `services/chunking.py` — token-based splits with overlap (`langchain-text-splitters` + model tokenizer)
  - `services/embeddings.py` — HuggingFace **sentence-transformers** (default: `BAAI/bge-small-en-v1.5`)
  - `services/vector_store.py` — **Chroma** persistent store + metadata (document id/name, page, chunk index)
  - `services/retriever.py` — top-k similarity search
  - `services/generator.py` — **google-generativeai** (Gemini) for answers / summary / stream
- **Frontend**: **React** + **Vite** + **Tailwind** (`frontend/`)

## Prerequisites

- Python 3.10+
- Node.js 18+
- A **Google AI Studio** API key for Gemini: [https://aistudio.google.com/apikey](https://aistudio.google.com/apikey)

## Gemini API key setup

1. Create a key in Google AI Studio (link above).
2. Backend loads `GEMINI_API_KEY` from the environment (see `.env` below).
3. Default is **`GEMINI_MODEL=auto`**, which selects a working **Flash** model for your API key (Google often rotates model IDs; this avoids `404` on old names). Override with a specific id if you prefer.

**Security**: never commit real API keys. Use `.env` locally and your host’s secret manager in production.

## Backend setup

```bash
cd backend
python -m venv .venv
.\.venv\Scripts\activate
pip install -r requirements.txt
```

Create `backend/.env` (copy from `.env.example`):

```env
GEMINI_API_KEY=your_key_here
# Optional overrides:
# GEMINI_MODEL=auto
# AUTH_ENABLED=false
# JWT_SECRET=change-me
# AUTH_USERNAME=admin
# AUTH_PASSWORD=changeme
# CORS_ORIGINS=http://localhost:5173,http://127.0.0.1:5173
```

Run the API:

```bash
cd backend
python run.py
```

`run.py` disables auto-reload on **Windows** by default (WatchFiles often retriggers when `.venv` changes, which can crash the worker). To enable reload on Windows: `set UVICORN_RELOAD=1` then `python run.py`. You can also run Uvicorn directly:

```bash
uvicorn app.main:app --reload --reload-dir app --host 0.0.0.0 --port 8000
```

Endpoints:

| Method | Path | Description |
|--------|------|-------------|
| GET | `/health` | Liveness |
| POST | `/upload` | Multipart PDF upload → index |
| POST | `/query` | JSON question → answer + source chunks |
| POST | `/query/stream` | SSE stream of answer (+ meta event for sources) |
| GET | `/documents` | List indexed documents |
| POST | `/summarize` | Gemini summary for one `document_id` |
| POST | `/auth/token` | JWT (when `AUTH_ENABLED=true`) |

With `AUTH_ENABLED=true`, send `Authorization: Bearer <token>` on protected routes (all except `/health` and `/auth/token`).

## Frontend setup

```bash
cd frontend
npm install
```

Optional: `frontend/.env`

```env
VITE_API_URL=http://127.0.0.1:8000
```

```bash
npm run dev
```

Open the printed local URL (default `http://localhost:5173`). Upload a PDF, ask questions, and expand **Sources** on assistant messages (page + chunk). Use the sidebar to restrict retrieval to selected documents or summarize a file.

## Notes

- **Chunk size**: defaults to **512 tokens** with overlap (aligned with the default embedding model’s max length). Adjust `CHUNK_SIZE_TOKENS` / `CHUNK_OVERLAP_TOKENS` in settings if you switch models.
- **First run**: downloading the embedding model and initializing Chroma may take a few minutes and disk space.
- **Data**: uploads and Chroma data live under `backend/data/` by default.

## License

MIT (sample project).
