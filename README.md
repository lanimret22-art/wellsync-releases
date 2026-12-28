# wellsync-releases
# WellSync

A personal N-of-1 health correlation and automation platform that ingests biometrics from **Android Health Connect**, sleep signals from **ResMed myAir** (CPAP) and **Sleeptracker-AI** (Tempur-Pedic), and daily manual check-ins (joint pain, IBS, food tags, medication changes) into a local **Synology NAS** store for lagged trend analysis, digest emails, and push alerts.

> **Disclaimer:** Software architecture and personal tracking only—not a medical device or medical advice. Treat correlations and AI summaries as hypotheses to discuss with a clinician before changing medications or therapy settings.

## Architecture & Data Flow

- **Primary store (Synology NAS):** Keeps raw immutable exports, time-series observations, and report artifacts on `/volume1/health` (accessed privately over Tailscale/WireGuard, with encrypted backups).
- **Push & pull ingestion:**
  - **Android → NAS:** Authenticated batch pushes (`POST /v1/ingest`) with `X-Ingest-Token`, idempotent `batch_id` + SHA-256 deduplication, and an offline outbox queue.
  - **Drop-folder / scheduled watchers:** Watches raw exports for Sleeptracker-AI JSON, CPAP/myAir summaries, and manual CSV/JSON logs, running a 48-hour grace re-run for late sleep uploads.
- **Analytics & reporting:** Computes lagged cross-correlations (e.g., `t-1d` to `t-3d` with sample sizes `n` and data-quality flags like `missing_cpap`, `partial_sync`, `split_session`), then delivers digests via SMTP and alerts via `ntfy`.

## Repository Layout

```text
/volume1/health/
├── compose/
│   ├── docker-compose.yml
│   └── .env                # chmod 600, gitignored
├── raw/                    # append-only exports + SHA-256 manifest
│   ├── sleeptracker/
│   ├── cpap/
│   └── health_connect/
├── db/                     # PostgreSQL + TimescaleDB volume
├── reports/
├── assets/brand/           # exported WellSync mark, icon, and lockup assets
└── app/
    ├── api/main.py         # FastAPI push receiver
    ├── worker/
    │   ├── watcher.py
    │   ├── connectors/
    │   │   ├── sleeptracker.py
    │   │   ├── myair.py
    │   │   └── health_connect.py
    │   ├── analytics.py
    │   └── notifier.py
    └── sql/001_init.sql
