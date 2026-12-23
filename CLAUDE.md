# SSC filings scraper

The production stack here is stopped. Keep it stopped unless asked to revive it. For local tests avoid
production ports and data. Bearer failures must omit the Basic challenge to prevent native browser prompts.

Read the relevant guide before changing that area. Keep details there.

- [Service layout, job lifecycle, authentication, deduplication and ADF selectors](docs/pipeline.md)

## Project Purpose

Scrapes financial reports from Vietnam's State Securities Commission (SSC) portal (`congbothongtin.ssc.gov.vn`) and provides a React SPA + REST API for managing the dataset. The site uses Oracle ADF with JavaScript-rendered content, requiring Playwright browser automation.

## Requirements

- Python 3.13+ (`uv` for dependency management)
- Node.js 20+ (for frontend build)
- Docker and Docker Compose for the containerized stack
- Chromium (installed via Playwright) for scraping

## Commands

```bash
uv sync                                        # install Python deps
uv run playwright install chromium              # install browser (once)

# Frontend dev
cd frontend && npm install                      # install frontend deps
cd frontend && npm run dev                      # Vite dev server on :5173 (proxies /api → :8030)
cd frontend && npm run build                    # production build → frontend/dist/

# CLI scraper
uv run scrape-ssc                               # latest 5 pages
uv run scrape-ssc --ticker VNM                  # all VNM reports
uv run scrape-ssc --ticker VNM --download-all   # + download PDFs
uv run scrape-ssc --max-pages 0                 # all pages
uv run scrape-ssc --from-date 01/01/2024 --to-date 31/12/2024

# Web application (Docker)
docker compose up -d                            # start postgres + minio + api
docker compose up -d --build                    # rebuild and start
docker compose --profile debug up -d            # + MinIO console on :9003
docker compose down                             # stop all
docker compose down -v                          # stop + DELETE the dataset (scrape-ssc_pgdata embeddings + scrape-ssc_minio_data, ~76 GB of PDFs); neither is backed up

# Docker CLI scraper (separate profile)
docker compose --profile cli run --rm scraper --ticker VNM

# Web application (local dev — backend only, no frontend)
uv run ssc-api                                  # http://localhost:8000
```

No test suite or linter is configured.

## Configuration

Settings loaded from `.env` via pydantic-settings (`app/config.py`). See `.env.example` for all variables. Key groups:

- **Database**: `DATABASE_URL`
- **MinIO**: `MINIO_ENDPOINT`, `MINIO_ACCESS_KEY`, `MINIO_SECRET_KEY`, `MINIO_BUCKET`, `MINIO_SECURE`
- **Auth**: `BASIC_AUTH_USERNAME`, `BASIC_AUTH_PASSWORD`, `BASIC_AUTH_REALM` — app fails at startup if missing
- **JWT**: `JWT_SECRET_KEY` (optional — auto-derived from auth password if empty), `JWT_EXPIRY_HOURS` (default 24)
- **Server**: `ROOT_PATH` — set when behind a reverse proxy subpath (e.g., `/ssc-portal`). Also passed as `VITE_BASE_PATH` build arg for frontend.
- **Scraper**: `MAX_CONCURRENT_SCRAPES` (default 1), `SCRAPE_HEADLESS` (default true)
- **LLM Conversions**: `MAX_CONCURRENT_CONVERSIONS` (default 3) — concurrent PDF-to-markdown jobs
- **RAG / Embeddings**: `AUTO_EMBED_AFTER_CONVERSION` (default true) — auto-embed after markdown conversion. The embedding dimension is per embedding config (`llm_configs.embedding_dimension`); `EMBEDDING_DIMENSION` is not a setting (docker-compose still passes it, harmlessly)
- **Local server**: `HOST` / `PORT` (default `0.0.0.0` / 8000) for `uv run ssc-api`
- `Settings` forbids extra keys from `.env`: an unknown key in `.env` stops the app at import (environment variables that are not settings are ignored). Keep `.env.example` to real settings only

If you change environment variables, update `.env.example`, `README.md`, and any Docker environment wiring.

### Working rules

- Keep authentication centralized in `app/auth.py` — do not add route-by-route auth checks
- Keep file-serving logic centralized in `app/services/file_stream.py` — reuse for inline/download responses
- Prefer app-proxied `/content` and `/download` routes over presigned MinIO URLs in user-facing flows
- When deleting or proxying files, respect `File.bucket` instead of assuming the default bucket
- To support new previewable file types, extend `file_supports_inline_view()` in `app/services/file_stream.py`
- Treat `/docs` and `/openapi.json` as first-class endpoints — keep them working behind auth
- Do not add real or live-looking secrets to tracked files — use placeholders in `.env.example` and README
- When adding new API endpoints, add corresponding functions in `frontend/src/api/` and update TypeScript types in `frontend/src/types/index.ts`
- Keep all API base path handling in `frontend/src/api/client.ts` — use `withBase()` for direct URLs, `apiFetch()` for data fetching
- LLM API keys are encrypted at rest — use `crypto_service.encrypt_api_key()` / `decrypt_api_key()` and never return plaintext keys in API responses
- Background jobs (scrape, conversion, embedding) all follow the same pattern: create job record → `asyncio.create_task` → progress updates → completion/failure → orphan cleanup at startup

### Validation after changes

- Verify `uv run python -c "from app.main import app"` succeeds (catches import and startup errors)
- For frontend: `cd frontend && npm run build` succeeds (catches TypeScript errors)
- Check that `/docs` remains available behind auth
- If touching frontend, verify pages with the Vite dev server; rebuild Docker only when asked to revive the stack
- If touching file serving, verify `/content` uses inline disposition and `/download` uses attachment
