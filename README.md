# Vitech AI Engineering Assistant: first prototype

The first version of an AI assistant that answers engineering questions from past projects and drafts specifications and quotations. Development continued in [vitech-ai-vps](https://github.com/keerthivasanram/vitech-ai-vps).

## The problem

Before preparing a new offer, an engineer needs to know which past projects are relevant and which values the records really support. Searching old files by hand is slow.

## Features

- Answers questions from past project records and shows its sources.
- Remembers the conversation, so follow-up questions work.
- Drafts a technical specification for review.
- Estimates a budgetary price from similar past projects and exports a quotation as PDF.
- Lets users browse project records and upload files.

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React 18, Vite |
| Backend | Python, FastAPI, Pydantic, Uvicorn |
| Search | ChromaDB with all-MiniLM-L6-v2 embeddings (ONNX) |
| Language model | Ollama, Llama 3.1 8B by default |
| PDF | fpdf2 |
| Deployment files | Docker Compose |

## How it works

1. Project records are loaded from JSON in batches by a background job.
2. The question is analysed for its intent, equipment type and sizes.
3. ChromaDB returns similar records, and weak matches are filtered out.
4. Python code calculates the values. The language model writes the explanation. If Ollama is not running, a fixed template is used.

## Design decisions

- **Numbers come from code, not the model,** so a price or dimension is not invented.
- **Unknown values stay unknown.** They are marked "To Be Determined" instead of guessed.
- **Prices are scaled from the nearest past project** and shown as a range with a confidence level.

## Run locally

You need Python and Node.js. [Ollama](https://ollama.com) is optional.

**Backend**

```sh
cd backend
python -m venv .venv
.venv\Scripts\activate            # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python -m app.ingest
uvicorn app.main:app --reload
```

**Frontend**, in a second terminal

```sh
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`. To use the language model, run `ollama pull llama3.1:8b` and restart the backend.

## Settings

| Setting | Purpose |
|---|---|
| `DATA_SOURCE` | JSON file or folder to load |
| `CHROMA_DIR` | Where the search index is stored |
| `TOP_K` | Number of records to retrieve |
| `OLLAMA_HOST`, `OLLAMA_MODEL` | Language model address and name |

Never commit real keys or passwords.

## Folder structure

| Path | Contents |
|---|---|
| `backend/app/main.py` | API routes |
| `backend/app/retriever.py` | Search |
| `backend/app/understand.py` | Intent and size extraction |
| `backend/app/resolver.py` | Builds the specification |
| `backend/app/pricing.py` | Price estimate |
| `backend/app/quotation_pdf.py` | Quotation PDF |
| `frontend/src/` | React interface |

## Main API routes

| Route | Purpose |
|---|---|
| `POST /api/ingest` | Start loading records |
| `GET /api/ingest/{job_id}` | Loading progress |
| `POST /api/query` | Ask a question |
| `POST /api/query/stream` | Ask and stream the answer |
| `POST /api/tools/spec` | Draft a specification |
| `POST /api/tools/quote` | Draft a quotation |
| `POST /api/quotation/pdf` | Export a quotation |
| `GET /api/offers` | List project records |

## Tests

```sh
cd backend
python tests_golden.py
```

This compares 10 saved cases with the current output to catch unintended changes.

## Current limits

The records were prepared in advance, so reading raw CAD and PDF files is outside this version. Background jobs run inside the API process. Every output is a draft for an engineer to review.

## More information

- [PROJECT_REPORT.md](PROJECT_REPORT.md)
