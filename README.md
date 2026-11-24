# finance-ssc-scraper

Downloads the financial reports that Vietnamese listed companies file with the State Securities Commission (SSC,
`congbothongtin.ssc.gov.vn`), turns the PDFs into markdown with a vision LLM, and makes them searchable with
pgvector so you can ask questions about them. It comes with a REST API and a React web app to run and browse it all.

The Python package inside is called `scrape-ssc`.

## What it does

1. **Scrape.** The SSC portal is an Oracle ADF site rendered by JavaScript, so a headless Chromium (Playwright) reads
   the report table page by page, optionally filtered by ticker and date range, and downloads the attached files.
   Companies and reports go into PostgreSQL, files into MinIO. Re-scraping does not create duplicate reports. The
   report name is parsed into a type (consolidated `hop_nhat`, separate `rieng`, parent `me`, combined `tong_hop`)
   and a period (annual `nam`, semi-annual `ban_nien`, quarterly `quy`).
2. **Convert.** A conversion job renders each PDF page to an image (150 dpi) and sends it to an OpenAI-compatible
   vision model, which returns markdown. Pages are saved as they finish, so a failed job can resume where it stopped.
   Jobs over the concurrency limit wait in a queue. You can convert one report, a selection, everything matching a
   filter, or a predefined group (VN30).
3. **Embed.** After a conversion (automatic by default) the markdown is split by headings into chunks of about 800
   tokens with 100 tokens of overlap (tables are kept whole), and each chunk is embedded through an
   OpenAI-compatible `/embeddings` endpoint or Ollama's native `/api/embeddings`. Vectors are stored in pgvector.
4. **Search.** Hybrid search combines vector similarity with PostgreSQL full-text search using Reciprocal Rank Fusion,
   with optional filters for ticker, year, report type and period.
5. **Ask.** RAG answers: the top 10 chunks go to a chat model, which answers with `[Source N]` citations in the
   language of the question.
6. **Insights.** For one company, four searches (results, balance sheet, strengths and risks, strategy) feed a chat
   model that writes a short analysis in Vietnamese with 4–6 sections. It is stored and shown on the company page.

The web app has pages for a dashboard with charts, companies (with each company's reports and insight), documents
(filters, CSV export, batch convert, a PDF viewer with a markdown tab), scrape jobs and conversion jobs with live
progress, the knowledge base (search and ask), and settings for the LLM models. It has a login screen and dark mode.

LLM models are configured in the web app's **Settings** page, not in `.env`. There are two kinds: `vision` (PDF to
markdown) and `embedding`. Ask and Insights use the default vision model as their chat model unless a request names
another config. API keys are stored encrypted in the database.

## Requirements

- Python 3.13+ and [uv](https://docs.astral.sh/uv/)
- Docker and Docker Compose for the full stack (PostgreSQL 15 with pgvector, MinIO, the app)
- Node.js 20+ only to build or develop the frontend outside Docker
- Chromium through Playwright (`uv run playwright install chromium`) to scrape outside Docker
- An OpenAI-compatible vision model and an embedding model for the convert, search and ask steps (scraping works
  without them)

## Configure

```bash
cp .env.example .env
```

Then set at least `BASIC_AUTH_USERNAME` and `BASIC_AUTH_PASSWORD`: the app refuses to start without them. Every
key in `.env` must be a setting the app knows (see `app/config.py`); an unknown key also stops it from starting.

| Variable | Default | Purpose |
|---|---|---|
| `DATABASE_URL` | local Postgres | SQLAlchemy URL of a PostgreSQL database with pgvector |
| `MINIO_ENDPOINT`, `MINIO_ACCESS_KEY`, `MINIO_SECRET_KEY`, `MINIO_BUCKET`, `MINIO_SECURE` | `localhost:9000`, bucket `ssc-reports` | File storage. The bucket is created at startup |
| `BASIC_AUTH_USERNAME`, `BASIC_AUTH_PASSWORD` | – | The single login, used for the web app and the API. Required |
| `BASIC_AUTH_REALM` | `SSC Finance` | Realm shown by Basic Auth prompts |
| `ROOT_PATH` | empty | Subpath when served behind a reverse proxy (see below) |
| `JWT_SECRET_KEY` | derived from the password | Signs login tokens and derives the key that encrypts stored LLM API keys |
| `JWT_EXPIRY_HOURS` | `24` | Token lifetime |
| `HOST`, `PORT` | `0.0.0.0`, `8000` | Address of `uv run ssc-api` |
| `MAX_CONCURRENT_SCRAPES` | `1` | Scrape jobs allowed at once; more are rejected |
| `SCRAPE_HEADLESS` | `true` | Run Chromium without a window |
| `MAX_CONCURRENT_CONVERSIONS` | `3` | Conversion jobs running at once; more wait in a queue |
| `AUTO_EMBED_AFTER_CONVERSION` | `true` | Embed a report as soon as its conversion finishes |

`JWT_SECRET_KEY` (or, when it is empty, `BASIC_AUTH_PASSWORD`) is also the source of the encryption key for the LLM
API keys saved in Settings. Change it and those keys can no longer be decrypted: enter them again.

With Docker Compose, only `BASIC_AUTH_*`, `ROOT_PATH`, `MAX_CONCURRENT_CONVERSIONS` and
`AUTO_EMBED_AFTER_CONVERSION` are taken from `.env`. The database and MinIO settings are fixed in
`docker-compose.yml`, and the other variables keep their defaults (so in Docker the JWT key is always derived from
the password).

### Reverse proxy subpath

If you serve the app behind a reverse proxy at a subpath (e.g. `/ssc-portal`), set `ROOT_PATH=/ssc-portal`. This sets:

- FastAPI's `root_path`, for correct `/docs` and `/openapi.json` URLs
- the frontend base path (passed to the Docker build as `VITE_BASE_PATH`) for React Router and API calls

## Run with Docker (recommended)

```bash
docker compose up -d --build
```

The app (API and web app) is at `http://localhost:8030`. PostgreSQL and MinIO have no host ports.

```bash
docker compose logs -f api              # follow the app
docker compose down                     # stop
docker compose down -v                  # stop and DELETE all data: reports, PDFs, markdown, embeddings
docker compose --profile debug up -d    # also start the MinIO console on :9003
```

**Network exposure.** `docker-compose.yml` publishes `8030` (and `9003` with the debug profile) on all network
interfaces, and Docker's published ports usually bypass host firewalls such as ufw. On a machine others can reach,
change the mapping to `127.0.0.1:8030:8000` (and `127.0.0.1:9003:9001`) or firewall those ports. The database and
MinIO passwords in `docker-compose.yml` are fixed defaults, and the debug MinIO console accepts them: change them
before you rely on the stack.

## Run locally with uv

The local API needs a PostgreSQL with pgvector and a MinIO that it can reach at the addresses in `.env`. The
compose stack does not publish those ports, so start your own, for example:

```bash
docker run -d --name ssc-postgres -p 127.0.0.1:5432:5432 \
  -e POSTGRES_DB=scrape_ssc -e POSTGRES_USER=scrape_ssc -e POSTGRES_PASSWORD=change-me \
  pgvector/pgvector:pg15
docker run -d --name ssc-minio -p 127.0.0.1:9000:9000 \
  -e MINIO_ROOT_USER=ssc-admin -e MINIO_ROOT_PASSWORD=change-me-minio-secret \
  minio/minio server /data
```

(These match the placeholders in `.env.example`; pick your own passwords and update `.env`.) Then:

```bash
uv sync
uv run playwright install chromium
uv run ssc-api                 # API with auto-reload on http://localhost:8000 (/docs for Swagger)
```

Tables are created at startup. The API serves the web app too once it has been built into `frontend_dist/`:

```bash
cd frontend && npm install && npm run build && cd .. && cp -r frontend/dist frontend_dist
```

For frontend development, `cd frontend && npm run dev` starts Vite on `http://localhost:5173`. It proxies `/api` to
`http://localhost:8030`, the Docker stack; to use the local API on port 8000 instead, change `server.proxy` in
`frontend/vite.config.ts`.

## CLI scraper

The CLI scrapes the SSC portal straight to files. It does not use the database, MinIO or any LLM.

```bash
uv run scrape-ssc                                         # latest 5 pages of all reports
uv run scrape-ssc --ticker VNM                            # VNM reports, first 5 pages
uv run scrape-ssc --ticker VNM --max-pages 0              # all VNM reports
uv run scrape-ssc --ticker VNM --download-all             # + download every attached file
uv run scrape-ssc --max-downloads 3                       # + download the first 3 files of page 1
uv run scrape-ssc --from-date 01/01/2024 --to-date 31/12/2024
uv run scrape-ssc --ticker VNM -o out/vnm                 # choose the output folder
```

Results go to `financial_reports_data[_<TICKER>]/` by default: `financial_reports.json`, `financial_reports.csv`,
and downloaded files in `downloads/`.

With Docker (the `cli` profile builds a separate image). Pass `-o /app/output` so the files land in `./output` on
the host:

```bash
docker compose --profile cli run --rm scraper --ticker VNM -o /app/output
```

`main.py` shows how to use the `SSCScraper` class from Python.

## API

Everything under `/api/`, plus `/docs` and `/openapi.json`, needs either Basic Auth or `Authorization: Bearer <JWT>`.
Only `POST /api/auth/login` and `GET /api/health` are public. The web app's own pages load without auth and send you
to the login screen. Swagger UI at `/docs` lists every endpoint with its parameters.

| Group | Endpoints |
|---|---|
| Auth | `POST /api/auth/login` (username + password → JWT), `GET /api/auth/me` |
| Health | `GET /api/health` → `{"db": true, "minio": true, "status": "ok"}` (`degraded` if one is down) |
| Dashboard | `GET /api/dashboard/stats` |
| Companies | `GET/POST /api/companies`, `GET/PUT/DELETE /api/companies/{id}`, `GET /api/companies/{id}/documents`, `GET /api/companies/count`, `POST /api/companies/batch-delete` |
| Documents | `GET /api/documents` (filters: `ticker`, `exchange`, `report_type`, `report_period`, `year`, `quarter`, `search`, `page`, `page_size`), `GET/PUT/DELETE /api/documents/{id}`, `/content` (inline), `/download`, `/navigation` (newer/older), `GET/DELETE /api/documents/{id}/markdown`, `GET /api/documents/stats`, `/count`, `/export` (CSV), `POST /api/documents/batch-delete`, `POST /api/documents/deduplicate` |
| Files | `GET /api/files/{id}`, `/content`, `/download` |
| Scrape jobs | `GET/POST /api/scrape-jobs`, `GET/DELETE /api/scrape-jobs/{id}`, `GET /api/scrape-jobs/count` |
| LLM configs | `GET/POST /api/llm-configs`, `GET/PUT/DELETE /api/llm-configs/{id}`, `POST /api/llm-configs/{id}/test`, `POST /api/llm-configs/test-endpoint` |
| Conversions | `GET/POST /api/conversions`, `POST /api/conversions/batch`, `/batch-by-filter`, `/batch-retry`, `GET /api/conversions/{id}`, `POST /api/conversions/{id}/retry?resume=true`, `DELETE /api/conversions/{id}`, `DELETE /api/conversions/failed`, plus `preview-count`, `status-counts`, `stats`, `converted-documents` |
| Knowledge | `POST /api/knowledge/search`, `POST /api/knowledge/ask`, `GET /api/knowledge/stats`, `POST /api/knowledge/embed` (1–50 document ids), `POST /api/knowledge/embed-all?force=false`, `GET /api/knowledge/embed-jobs` |
| Insights | `GET /api/insights/{ticker}`, `POST /api/insights/{ticker}` (`{"force": false}`) |
| Stock groups | `GET /api/stock-groups` |

### Example

Start a scrape, then search the knowledge base (after the reports have been converted and embedded):

```bash
curl -u admin:your-password -X POST http://localhost:8030/api/scrape-jobs \
  -H 'Content-Type: application/json' \
  -d '{"ticker": "VNM", "max_pages": 2, "download_files": true}'

curl -u admin:your-password -X POST http://localhost:8030/api/knowledge/search \
  -H 'Content-Type: application/json' \
  -d '{"query": "lợi nhuận sau thuế năm 2024", "ticker": "VNM", "limit": 3}'
```

The search answers with this shape (values are illustrative):

```json
{
  "results": [
    {
      "chunk_text": "| Chỉ tiêu | Năm 2024 | Năm 2023 |\n|---|---|---|\n| Lợi nhuận sau thuế | ... | ... |",
      "document_id": "6f1c2a9e-...",
      "ticker": "VNM",
      "report_name": "Báo cáo tài chính hợp nhất năm 2024",
      "section_heading": "Báo cáo kết quả hoạt động kinh doanh hợp nhất",
      "score": 0.0323,
      "year": 2024,
      "report_type": "hop_nhat",
      "report_period": "nam",
      "company_name": "..."
    }
  ],
  "total_results": 1
}
```

`POST /api/knowledge/ask` takes the same filters and returns `{"answer": "... [Source 1] ...", "sources": [...]}`,
where `sources` has the same fields as `results`. A web client can log in instead of using Basic Auth:
`POST /api/auth/login` with `{"username", "password"}` returns
`{"access_token": "...", "token_type": "bearer", "expires_in": 86400}`.

## Limits

- The scraper follows the SSC portal's current page structure (Oracle ADF element ids); a redesign of the portal
  breaks it. It drives a real browser through the site, so large scrapes are slow. Jobs run one at a time by
  default (a second one gets HTTP 429); keep it that way to stay gentle on a public government site.
- Conversion makes one vision-model call per PDF page. A long annual report is many calls, with the cost and time
  that implies. The markdown is only as good as the model: check numbers and tables against the PDF.
- Answers from Ask and Insights are generated by an LLM from retrieved excerpts. They can be wrong or incomplete,
  and they are not investment advice.
- Search needs at least one `embedding` config, and query vectors must come from the same model as the stored
  ones. After switching embedding models, re-embed everything (`POST /api/knowledge/embed-all?force=true`).
- Full-text search uses PostgreSQL's `simple` configuration: no Vietnamese stemming or accent folding.
- Background jobs run inside the API process (no external queue). On restart, running jobs are marked failed;
  pending conversions are queued again.
- The schema is created at startup with `create_all` plus a few `ADD COLUMN IF NOT EXISTS` statements. There are no
  Alembic migrations.
- There is one login, set in the environment. The API also accepts the token as a `?token=` query parameter (for
  inline file views), so tokens can end up in proxy logs.
- There is no test suite.

## Project layout

```text
scrape_ssc/        Scraper library: Playwright + ADF helpers (browser.py), SSCScraper (scraper.py), CLI (cli.py)
app/main.py        FastAPI app: startup (tables, pgvector, bucket, job cleanup), health, serves the built SPA
app/config.py      Settings from the environment / .env
app/auth.py        Basic Auth + Bearer JWT middleware
app/api/           REST routes: auth, dashboard, companies, documents, files, scrape-jobs, llm-configs,
                   conversions, knowledge, insights, stock-groups
app/models/        SQLAlchemy models (UUID keys)
app/services/      Scraping, MinIO, file streaming, PDF→markdown (llm_service), chunking, embedding,
                   hybrid search + RAG (knowledge_service), insights, API key encryption
frontend/          React 19 + Vite + TypeScript SPA (shadcn/ui, TanStack Query)
Dockerfile.api     Builds the SPA, then the API image with Playwright
Dockerfile         CLI scraper image
```

`CLAUDE.md` has more detail on the architecture, written for AI coding assistants.

## License

GNU Affero General Public License v3.0 (AGPL-3.0). See [LICENSE](LICENSE).

The PDF conversion uses [PyMuPDF](https://pymupdf.readthedocs.io/), which is licensed under the AGPL-3.0, so this
project uses the same license. In short: if you modify this software and let others use it over a network, you must
offer them the source code of your version under the AGPL as well.
