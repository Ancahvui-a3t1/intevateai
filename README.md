# INTEVATE AI

**INTEVATE AI** is a hackathon project built by a three-person team for automated telemetry ingestion, anomaly detection, human-approved allow-listed recovery, and independent recovery verification.

## Team Responsibilities
- **Member A**: FastAPI server, database (SQLite locally / PostgreSQL in cloud), telemetry ingestion, anomaly detection, incident management, approval endpoints, command handling, recovery verification, and deployment.
- **Member B**: SDK, ShopDemo application, and AI analysis modules (`server/ai/`).
- **Member C**: Monitoring and approval dashboard.

## Repository Structure
- `server/` — Backend API and core application modules
- `server/ai/` — AI modules and `replay/` fixtures
- `server/static/` — Static frontend assets
- `tests/` — Automated `pytest` test suite (synthetic data only)
- `scripts/` — Helper and seeding scripts
- `fixtures/` — Synthetic test payloads
- `docs/` — Project documentation and `docs/CONTRACT.md` (contract source of truth)
- `eval/` — Evaluation tools and `scenarios/`

## Local Setup (Windows PowerShell)

1. Create a virtual environment:
   ```powershell
   python -m venv .venv
   ```
2. Activate the virtual environment:
   ```powershell
   .\.venv\Scripts\Activate.ps1
   ```
3. Upgrade `pip` and install dependencies:
   ```powershell
   python -m pip install --upgrade pip
   pip install -r requirements.txt
   ```
4. Create your local `.env` file from the example template:
   ```powershell
   Copy-Item .env.example .env
   ```
5. Run tests:
   ```powershell
   pytest
   ```

> **Note**: Place your team's `docs/CONTRACT.md` and blueprint in `docs/` before implementing backend endpoints, database models, or state transitions.
