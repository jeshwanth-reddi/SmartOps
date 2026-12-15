# SmartOps

**An AI workspace for asking questions about spreadsheets and documents.**

SmartOps helps operations analysts and business teams turn CSV exports and PDFs into answers they can use. Upload a sales export to compare revenue by region, or upload a policy PDF to find approval requirements. Both workflows use the same chat interface, and follow-up questions can reuse the active file in the workspace.

## What you can do

| Workflow | Example question | How SmartOps answers |
| --- | --- | --- |
| Analyze a CSV | “What is total revenue by region?” | Runs a pandas calculation against the uploaded data and returns the result in chat. |
| Ask about a PDF | “What approval is required for purchases above $5,000?” | Retrieves relevant passages from the indexed PDF and uses them to generate an answer with source filenames. |
| Ask a follow-up | “Which region had the most orders?” | Uses the active file and session context, so you can continue without attaching the file again. |

The web app supports drag-and-drop uploads and separate chat workspaces. You can switch between a dataset and a document by opening each in its own workspace.

## Architecture

```mermaid
flowchart LR
    UI["Next.js chat workspace"] --> API["FastAPI · POST /api/ask"]
    API --> Router["LangGraph router"]
    Router --> CSV["CSV engine · Gemini + pandas"]
    Router --> PDF["PDF engine · Gemini + Qdrant"]
    Router --> Clarify["Greeting or clarification"]
    CSV --> Response["Format the result"]
    PDF --> Response
```

- **Routing.** LangGraph selects a workflow using the uploaded file type, the current question, and session context. The browser submits every turn to the same API endpoint.
- **CSV analysis.** The backend parses the full CSV into a pandas DataFrame and sends Gemini a compact profile with column names, types, sample rows, and basic statistics. Gemini generates Python for the requested calculation, and the backend validates and runs it with restricted built-ins. If validation or execution fails, the engine can request revised code for up to three total attempts.
- **PDF retrieval.** The backend extracts text with pypdf, splits it into overlapping chunks, and stores the Gemini embeddings and chunk text in Qdrant. On each question, it retrieves similar chunks filtered by session ID and supplies them to Gemini as context. The API returns source filenames and the number of chunks used.
- **Session context.** The backend keeps conversation history and active DataFrames in memory. It summarizes older messages as the conversation grows. Qdrant availability is checked separately so a vector-store outage can leave CSV analysis and basic chat available.

### Technology stack

| Layer | Technologies |
| --- | --- |
| Web interface | Next.js 14, React 18, TypeScript, Tailwind CSS, React Markdown |
| API and orchestration | Python 3.11, FastAPI, Uvicorn, LangGraph |
| Analysis and retrieval | pandas, NumPy, pypdf, Google Gemini, Qdrant |
| Local infrastructure | Docker and Docker Compose |

## Run locally

You’ll need Docker with Compose, Node.js with npm, and a Google Gemini API key. Start Docker before running the backend.

### 1. Start the backend and Qdrant

Create `backend/.env` with your Gemini key. For local Qdrant, omit `QDRANT_URL` so Compose uses its bundled Qdrant service.

```dotenv
GOOGLE_API_KEY=your_gemini_api_key
DEBUG=true
```

From the repository root:

```sh
cd backend
docker compose up --build
```

The API runs at `http://localhost:8000`. With `DEBUG=true`, the interactive API docs are available at `http://localhost:8000/docs`.

### 2. Start the frontend

In a second terminal, from the repository root:

```sh
cd frontend
npm ci
npm run dev
```

Open `http://localhost:3000`. For local development, the frontend uses `http://localhost:8000` by default.

### Configuration reference

| Variable | Location | Purpose |
| --- | --- | --- |
| `GOOGLE_API_KEY` | `backend/.env` | Required for Gemini model and embedding calls. Keep this key on the backend. |
| `DEBUG` | `backend/.env` | Set to `true` for local API documentation and detailed diagnostics. Defaults to `false`. |
| `QDRANT_URL`, `QDRANT_API_KEY` | `backend/.env` | Point the PDF engine to a hosted Qdrant instance and provide its key if required. |
| `CORS_ORIGINS` | `backend/.env` | Comma-separated browser origins. Set this if you serve the frontend from a custom origin. |
| `NEXT_PUBLIC_API_URL` | `frontend/.env.local` | Backend base URL for the browser. Set this if the API is served at a different address. |

## Try it in two minutes

1. Save the sample below as `orders.csv` and attach it in the chat.
2. Ask **“What is the total revenue by region?”** The expected totals are **North: 400** and **South: 250**.
3. Ask **“How many orders are in the dataset?”** The expected answer is **3**, using the CSV already loaded in the session.
4. Open a second workspace, attach a text-based PDF, and ask **“What are the main points in this document?”** Check the **Sources** section below the answer for the PDF filename.

```csv
order_id,region,revenue
1001,North,120
1002,South,250
1003,North,280
```

## API overview

| Endpoint | Purpose |
| --- | --- |
| `POST /api/ask` | Submit a form with `question`, `session_id`, and an optional `file`. Reuse the session ID for follow-ups. |
| `DELETE /api/session/{session_id}` | Clear the session’s in-memory chat history and active CSV. |
| `GET /api/status` | Check whether the browser can reach the backend. |
| `GET /health` | Check whether the API process is live. |
| `GET /health/ready` | Check Qdrant connectivity. Returns HTTP 503 when Qdrant is unreachable. |

## Project layout

| Path | Responsibility |
| --- | --- |
| [`frontend/src/app/page.tsx`](frontend/src/app/page.tsx) | Chat UI, file uploads, workspace switching, and backend status |
| [`backend/app/api/routes.py`](backend/app/api/routes.py) | Upload handling and API endpoints |
| [`backend/app/agent/graph.py`](backend/app/agent/graph.py) | Routing and response formatting |
| [`backend/app/engines/analytical.py`](backend/app/engines/analytical.py) | CSV parsing, DataFrame caching, and calculations |
| [`backend/app/engines/semantic.py`](backend/app/engines/semantic.py) | PDF extraction, indexing, and retrieval |
| [`backend/app/memory/session.py`](backend/app/memory/session.py) | Conversation history and summaries |
| [`backend/tests/`](backend/tests/) | Backend availability and error-handling regression tests |

From `backend/`, run `python -m unittest discover -s tests` in a Python environment with the backend dependencies installed. From `frontend/`, run `npm run lint` to check the frontend.

## Current scope

- Upload limits are **20 MB for CSVs** and **50 MB for PDFs**. PDF extraction requires an unlocked file with selectable text. Image-only scans require OCR before upload.
- PDF answers use retrieved excerpts and identify sources by filename. Summaries are based on the retrieved passages.
- Restarting the backend clears chat history and active CSVs. PDF chunks live in Qdrant and are retained when a chat session is cleared.
- Gemini receives CSV sample rows and statistics for analysis, and PDF text for embedding and answer generation.
