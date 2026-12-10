# NIGHT WATCH — BYTE CITY AI Hackathon (RUET CSE Fest 2K27)

Deterministic, real-time banking fraud rule engine backend exposing `GET /health` and `POST /decide`, backed by Neon PostgreSQL and SQLAlchemy 2.x.

## Technology Stack
- **Language:** Python 3.11 or 3.12
- **Web Framework:** FastAPI + Uvicorn (single async worker)
- **Database:** Neon PostgreSQL (`SQLAlchemy 2.x` async + `asyncpg` runtime, `psycopg` + `Alembic` migrations)
- **Validation & Settings:** Pydantic v2 + `pydantic-settings`
- **Testing:** Pytest + `pytest-asyncio` + `httpx`

---

## Windows Local Setup & Execution Guide

### Prerequisites
- **Python 3.11 or 3.12** installed from [python.org](https://www.python.org/downloads/) with **"Add python.exe to PATH"** checked.
- A **Neon PostgreSQL** project (or local PostgreSQL 15+ server).

### Step 1 — Create and Activate a Virtual Environment
Open **PowerShell** inside the `night_watch` project folder:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

*(If PowerShell blocks script execution, run once: `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` — or use Command Prompt: `.venv\Scripts\activate.bat`.)*

### Step 2 — Install Dependencies
```powershell
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### Step 3 — Configure `.env` for Neon PostgreSQL
Copy the template file (never commit `.env` to Git):
```powershell
Copy-Item .env.example .env
```

In your **Neon Console** → **Connection Details**:
1. Copy the **Pooled connection** string (hostname contains `-pooler`) and set it as `DATABASE_URL` in `.env`.
   - You can paste Neon's `postgresql://...` URL directly or prefix it with `postgresql+asyncpg://...`; `app/core/config.py` automatically normalizes `postgresql://` and `sslmode=require` into `postgresql+asyncpg://...?ssl=require` for `asyncpg`.
2. Copy the **Direct connection** string (without `-pooler`) and set it as `DATABASE_DIRECT_URL` in `.env` (used by Alembic migrations).
3. Create a separate **Neon branch** (recommended) or local PostgreSQL database `night_watch_test`, and set its URL as `TEST_DATABASE_URL` in `.env` (tests truncate/recreate tables, so **never** point `TEST_DATABASE_URL` at a production database).

### Step 4 — Initialize the Database (Run Migrations)
```powershell
python -m alembic upgrade head
```

Verify the current revision:
```powershell
python -m alembic current
# Expected: 0001_initial_schema (head)
```

### Step 5 — Run the FastAPI Server Locally
```powershell
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000 --workers 1
```

In a second PowerShell window, verify `GET /health`:
```powershell
Invoke-RestMethod -Uri http://127.0.0.1:8000/health
# Expected: status : ok
```

### Step 6 — Run the Full Automated Test Suite
Load `TEST_DATABASE_URL` (or pass it in PowerShell) and run all 241 tests:
```powershell
$env:TEST_DATABASE_URL = (Get-Content .env | Where-Object { $_ -match '^TEST_DATABASE_URL=' }) -replace '^TEST_DATABASE_URL=', ''
python -m pytest -v
```

Run individual suites if needed:
```powershell
# Unit tests only (no DB required)
python -m pytest tests/unit/ -v

# Concurrency tests
python -m pytest tests/concurrency/ -v
```

### Step 7 — Run the Official Night 0 JSON Test
The official `Night_Watch_Night_0.json` fixture is bundled at `tests/fixtures/Night_Watch_Night_0.json`.

**Option A — Via Pytest (end-to-end HTTP + OOO wave + duplicate replay):**
```powershell
python -m pytest tests/regression/test_night_0_end_to_end.py -v
```

**Option B — Standalone Field-by-Field Audit Report (prints JSON timing & per-field checks):**
```powershell
$env:PYTHONPATH = "."
python scripts/audit_night_0.py
```
Expected summary: `"total_deliveries": 7`, `"passed_deliveries": 7`, `"first_failure": null`.

---

## API Reference

### `GET /health`
Returns HTTP `200` with exact JSON:
```json
{"status": "ok"}
```

### `POST /decide`
Accepts one JSON event from the 15 official event types (`SESSION_START`, `SESSION_END`, `RULES_UPDATE`, `ANALYST_VERDICT`, `BENEFICIARY_ADD`, `DEVICE_CHANGE`, `LOGIN`, `PASSWORD_RESET`, `SIM_SWAP`, `SALARY_CREDIT`, `REMITTANCE_IN`, `BILL_PAY`, `CARD_TXN`, `MFS_CASHOUT`, `TRANSFER`).
- Completes synchronously within the 8-second request timeout.
- Enforces strict ascending `seq = 1..N` per `session_id`, out-of-order buffering (`config.gap_timeout_ms`), exact idempotent duplicate replay, `409 PAYLOAD_MISMATCH`, and `409 STALE_SEQ`.
- Non-money events return `{"decision": "ACK", "reason_codes": ["NONE"], "matched_rules": [], "actions": []}`.
- Money events return `decision`, `reason_codes`, `matched_rules`, `actions`, `balance_after`, `facts`, and `explanation`.

---

## Production Deployment

- **Start command (Linux/Container/Render):** `./scripts/start_prod.sh`
- **Configs included:** `Dockerfile`, `Procfile`, `render.yaml`
- **Live deployment smoke & restart-persistence check:**
  ```powershell
  python scripts/verify_live_deployment.py --base-url https://<your-public-host> --session-id S-LIVE-001
  # After restarting the service:
  python scripts/verify_live_deployment.py --base-url https://<your-public-host> --session-id S-LIVE-001 --verify-restart
  ```

## Architecture Documentation
- `docs/ARCHITECTURE.md` — Module boundaries, dependency direction, and execution pipeline.
- `docs/DATABASE.md` — 12-table PostgreSQL schema, locking strategy, and indexing design.
