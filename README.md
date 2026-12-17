# GROUPBUY — AI-Powered Collective Car Buying Platform

GROUPBUY connects buyers interested in the same car so they can approach dealerships together. It includes a React/TypeScript dashboard, FastAPI service, SQLAlchemy/Alembic database layer, and a constrained buying assistant.

## Features

- Responsive marketplace, vehicle comparison, saved cars, groups, quotation comparison, profile, and assistant dashboard.
- Buying-group cards link their city to Google Maps; no Maps API key is required.
- FastAPI REST API with interactive OpenAPI documentation at `/docs`.
- PostgreSQL support, SQLAlchemy models, and Alembic migrations; SQLite is the local-development default.
- Demo records and offers are explicitly labelled simulated. Uploaded or OCR-extracted offers remain unverified until reviewed.
- Cookie-based JWT authentication, account export/deletion, password reset, rate limiting, role checks, private quotation uploads, and audit records.
- Vehicle imports from CSV, JSON, or Parquet with validation, de-duplication, idempotency, and source/licence provenance. Historical/reference prices are separate from dealership quotations.
- Tool-allowlisted assistant with deterministic fallback. Group changes require user intent; external email drafts require approval; no purchase/offer acceptance action exists.

## Requirements

- Windows PowerShell 5.1+ (setup instructions below)
- Python 3.11+
- Node.js 20+
- PostgreSQL for deployment (optional for local development)
- Docker Compose v2 for the containerized deployment (not available in every development environment)

## Windows setup and run

From the project directory:

```powershell
.\scripts\setup.ps1
```

This installs Python and npm dependencies, creates `.env` from `.env.example` if needed, and generates local JWT, upload-encryption, and PostgreSQL secrets when missing. Keep `.env` private; it is ignored by Git.

Start API and frontend in separate PowerShell windows:

```powershell
.\scripts\dev.ps1 -Service api
```

```powershell
.\scripts\dev.ps1 -Service web
```

Visit [http://localhost:5173](http://localhost:5173). Health check: [http://localhost:8000/api/health](http://localhost:8000/api/health). API docs: [http://localhost:8000/docs](http://localhost:8000/docs).

Local development uses SQLite and seeds clearly identified demo records on first startup when `DEMO_MODE=true`. Demo account:

- Email: `demo@groupbuy.app`
- Password: `GroupBuy123!`

Do not use the demo account or demo mode in production.

## Database migrations and Docker Compose

For an existing local database or deployment, run Alembic migrations before starting the API:

```powershell
.\scripts\migrate.ps1
```

The backend container also runs `alembic upgrade head` before serving. For local testing with Docker Compose:

```powershell
.\scripts\setup.ps1
docker compose up --build
```

The Compose stack contains PostgreSQL, API and frontend services with health checks and persistent database/upload volumes. The following production walkthrough deploys that stack on an Ubuntu VPS, with Caddy providing HTTPS in front of the app and API.

## Production deployment: Docker Compose on an Ubuntu VPS

1. **Prepare the server and DNS.** Provision a supported Ubuntu VPS, point DNS A records such as `app.example.com` and `api.example.com` to its public IP, and install Docker Engine with the Compose plugin and Caddy using their official Ubuntu instructions: [Docker Engine](https://docs.docker.com/engine/install/ubuntu/) and [Caddy](https://caddyserver.com/docs/install#debian-ubuntu-raspbian). Open inbound SSH, HTTP (80), and HTTPS (443) in the provider firewall. Keep ports 8000 and 5173 closed to public traffic.

2. **Get the application code.** SSH into the VPS, install Git if needed, clone this repository, and enter its root directory:

   ```sh
   git clone https://github.com/afsi1204-git/Academix.git
   cd Academix
   ```

3. **Create production configuration and secrets.** Copy the example file, then generate three distinct values. The last command creates a valid Fernet key using Python's standard library:

   ```sh
   cp .env.example .env
   openssl rand -hex 48
   openssl rand -hex 32
   python3 -c "import base64,os; print(base64.urlsafe_b64encode(os.urandom(32)).decode())"
   ```

   Edit `.env` and set `JWT_SECRET` to the first command's output, `POSTGRES_PASSWORD` to the second command's output, and `UPLOAD_ENCRYPTION_KEY` to the Python command's output. Set these deployment values, replacing the example hostnames with your real DNS names:

   ```dotenv
   ENVIRONMENT=production
   DEMO_MODE=false
   COOKIE_SECURE=true
   CORS_ORIGINS=https://app.example.com
   FRONTEND_URL=https://app.example.com
   VITE_API_URL=https://api.example.com
   ```

   Keep `.env` private and backed up securely. Do not reuse local/demo secrets or commit this file. `VITE_API_URL` is embedded into the frontend at image-build time, so rebuild the frontend after changing it. Configure SMTP separately if password-reset email delivery is required.

4. **Configure the HTTPS reverse proxy.** Edit `/etc/caddy/Caddyfile` so Caddy serves the two hostnames and forwards to the Compose-published ports:

   ```caddy
   app.example.com {
       reverse_proxy 127.0.0.1:5173
   }

   api.example.com {
       reverse_proxy 127.0.0.1:8000
   }
   ```

   Validate and reload Caddy with `sudo caddy validate --config /etc/caddy/Caddyfile` and `sudo systemctl reload caddy`. Caddy obtains and renews HTTPS certificates automatically when DNS points to this server and ports 80/443 are reachable. Use the exact frontend origin in `CORS_ORIGINS` and `FRONTEND_URL`.

5. **Build and start the services.** Check the Compose configuration, build the images, and start the database, API, and web services:

   ```sh
   docker compose config
   docker compose up -d --build
   docker compose ps
   ```

   Wait until the `db` and `api` health checks pass. The API container runs Alembic migrations before starting. Confirm the deployment at `https://api.example.com/api/health`, then open `https://app.example.com` and test registration/sign-in. Verify demo mode is off and HTTPS cookies work.

6. **Operate and update safely.** Monitor logs with `docker compose logs -f api web`. For a code update, fetch the intended release/branch and run `docker compose up -d --build`; back up PostgreSQL before deploying schema changes. The Compose volumes persist the database and uploaded files, but are not a backup. Schedule encrypted off-server backups, test restores, and protect the upload-encryption key: losing it makes encrypted uploads unreadable.

The Compose file publishes ports 8000 and 5173 on the host. Configure the VPS/provider firewall to allow public access only on SSH, 80, and 443 so requests use the HTTPS reverse proxy. TLS termination is not included in the Compose stack. PostgreSQL volume encryption, encrypted backups, key rotation, and disaster recovery must be configured by the operator.

Backup PostgreSQL using `pg_dump` before upgrades and on a scheduled basis:

```powershell
docker compose exec -T db pg_dump -U groupbuy -d groupbuy -Fc > groupbuy-backup.dump
```

Restore into a separately verified database with `pg_restore`; test recovery procedures regularly. Protect and encrypt backup files.

## Configuration and integrations

Copy `.env.example` to `.env` (the setup script does this automatically). Important variables:

- `DATABASE_URL`: SQLAlchemy URL; e.g. `postgresql+psycopg://user:password@localhost:5432/groupbuy`.
- `JWT_SECRET`: strong random secret. The API refuses to start without a sufficiently strong configured value.
- `UPLOAD_ENCRYPTION_KEY`: Fernet key; setup generates one. Back it up securely because encrypted uploaded documents cannot be recovered without it.
- `COOKIE_SECURE=true`, `ENVIRONMENT=production`, `DEMO_MODE=false`, and HTTPS `CORS_ORIGINS` for production.
- `DATA_RETENTION_DAYS` and `UPLOAD_RETENTION_DAYS`: configurable retention periods (minimum 30 days).
- `LLM_API_KEY`, `LLM_BASE_URL`, `LLM_MODEL`: optional OpenAI-compatible extraction provider. No key is required; deterministic extraction is used otherwise. Requirements are redacted before provider calls, and model output cannot select arbitrary tools.
- `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD`, `SMTP_FROM`: optional real email delivery. Outreach always requires specific human approval. Without SMTP, approval records a mock result.
- `TESSERACT_CMD`: optional path to the Tesseract executable for local OCR; Docker backend installs Tesseract.

Do not put secrets in frontend variables; `VITE_*` values are public. Production requires HTTPS and secure cookies. Configure firewalling, TLS, backups and infrastructure-level encryption for the database and backups.

## Dataset import

Required columns: `brand`, `model`, `variant`, `year`. Optional vehicle fields: `price` (current base price), `body_type`, `fuel_type`, `transmission`, `image_url`, `engine_cc`, `power_bhp`, and `mileage_kmpl`. Optional city price fields: `city`, `reference_price`, `price_date` (`YYYY-MM-DD`), and `price_type` (`reference` or `historical`). Reference prices are dataset observations only, never current dealership offers.

Administrators can upload CSV through `POST /api/admin/datasets/vehicles` with `source` and `licence` query parameters. For CSV, JSON, or Parquet, run the CLI from `backend` after configuring environment variables:

```powershell
.\.venv\Scripts\python.exe -m app.manage import-vehicles C:\data\vehicles.csv --source "Dataset name" --licence "CC BY 4.0"
```

Imports are limited to 25 MB and 50,000 rows, validated before persistence, and replays of the same file content are skipped. Conflicting vehicle definitions are rejected rather than silently overwritten. A changed dataset updates matching reference-price observations by vehicle, city, date, and source. Administrators can inspect import records at `GET /api/admin/datasets/imports`; reference observations are returned separately by `GET /api/vehicles/{id}/reference-prices`.

## Roles and operator commands

New users receive the `customer` role. Promote a trusted existing account to administrator or assign an account to a dealership from `backend`:

```powershell
.\.venv\Scripts\python.exe -m app.manage promote-admin admin@example.com
.\.venv\Scripts\python.exe -m app.manage assign-dealership dealer@example.com 1
```

Run configured retention cleanup periodically:

```powershell
.\.venv\Scripts\python.exe -m app.manage purge-expired
```

To migrate legacy quotation files stored before encryption was enabled:

```powershell
.\.venv\Scripts\python.exe -m app.manage reencrypt-uploads
```

These commands must use the same environment/database and encryption key as the API. `scripts\dev.ps1` loads `.env` for server execution; for standalone commands, export the required environment variables in that PowerShell session.

## API overview

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/health` | Health check |
| POST | `/api/auth/register`, `/api/auth/login`, `/api/auth/logout` | Cookie authentication |
| POST | `/api/auth/password-reset/request`, `/api/auth/password-reset/complete` | Expiring single-use password reset |
| GET/PATCH/DELETE | `/api/auth/me` | Profile, update, and account deletion |
| GET | `/api/auth/me/export` | Account data export |
| GET/POST | `/api/vehicles` | Paginated vehicle listing; catalog writes are admin-only |
| GET | `/api/vehicles/{id}/reference-prices` | Dataset reference observations, not quotations |
| GET/POST | `/api/groups` | List and create groups |
| GET | `/api/groups/{id}` | Authorized group details |
| POST | `/api/groups/{id}/join` | Explicit group join |
| GET | `/api/quotations` | Authorized sample, unverified, and verified quotations |
| POST | `/api/groups/{id}/quotations/upload` | Upload an unverified quotation |
| POST | `/api/admin/datasets/vehicles` | Administrator CSV import |
| GET | `/api/admin/datasets/imports` | Administrator import history |
| POST | `/api/agent/chat` | Authenticated assistant and registered tool execution |
| GET | `/api/agent/activity` | Caller-scoped activity and approval queue |
| POST | `/api/agent/approvals/{id}/decision` | Approve or reject a specific email draft |
| POST | `/api/agent/quotations/analyze` | Extract and validate uploaded quotation pricing |

Use `/docs` for complete schemas and query parameters. Sensitive group, quotation, and agent data is scoped to the authorized user or group membership.

## Testing

```powershell
Set-Location backend
.\.venv\Scripts\python.exe -m pytest -q
Set-Location ..\frontend
npm run test
npm run build
```

The backend tests cover the agent and matching workflow, auth and authorization controls, rate limits, file validation/encryption, quotation calculations, and dataset validation/import. The frontend test verifies quotation amounts with missing values and formatting.
There is not yet a browser-driven end-to-end test suite; Docker-based PostgreSQL tests also require a Docker-capable environment.

## Security boundaries and remaining limitations

- HTTPS/TLS, PostgreSQL volume encryption, encrypted backups, key rotation, antivirus scanning, and disaster-recovery infrastructure are deployment responsibilities and are not provisioned by this application.
- Uploaded files are size/type/signature checked and stored privately with encryption, but PDF/OCR parsing runs in the API process; an isolated parser worker and antivirus scanner are not implemented.
- Dataset and quotation parsing are bounded but depend on deployment resource limits. OCR requires a working Tesseract installation.
- Account deletion/export and configurable retention are implemented, but operators remain responsible for legal review and a retention schedule that meets applicable Indian data-protection obligations.
- Dealer inventory, quotation authenticity verification, and notification delivery require real partner integrations. The application does not fabricate current dealer prices or guarantee savings.
- Dockerfiles and Compose configuration are present, but Docker/PostgreSQL deployment must be exercised in an environment where those services are available.
