# SmartOps Backend

The FastAPI backend routes questions to the CSV analysis or PDF retrieval engine and manages conversation context. See the [SmartOps README](../README.md) for the architecture, Docker setup, and an example workflow.

## Run without the API container

Use Python 3.11 and create a virtual environment in `backend/`. Run all commands below from this directory with the virtual environment active. Set `GOOGLE_API_KEY` in `.env` as described in the [root setup guide](../README.md#1-start-the-backend-and-qdrant).

For PDF workflows, run `docker compose up -d qdrant` and leave `QDRANT_URL` unset, or configure a hosted Qdrant instance with `QDRANT_URL` and `QDRANT_API_KEY`. The local host and port default to `localhost:6333`.

```sh
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --reload --port 8000
```

## Diagnose and test

- `GET /health` checks API liveness. `GET /api/status` powers the browser’s backend status indicator.
- `GET /health/ready` checks Qdrant connectivity. An HTTP 503 here indicates that PDF search and ingestion may be unavailable.
- Set `DEBUG=true` locally to enable interactive API documentation at `http://localhost:8000/docs`.

```sh
python -m unittest discover -s tests
```

The regression tests cover API availability during Qdrant outages, failed PDF uploads, and error metadata returned by the unified endpoint.
