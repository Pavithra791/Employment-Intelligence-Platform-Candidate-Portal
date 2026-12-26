# Deployment Guide

## Local Development

```bash
python -m venv .venv
.venv\Scripts\activate  # Windows
pip install -r requirements.txt
cp .env.example .env
alembic upgrade head
uvicorn app.main:app --reload --port 8000
```

Background worker and scheduler (separate terminals):

```bash
python -m app.worker
python -m app.scheduler
```

## Docker Compose Deployment

```bash
cp .env.example .env
# Edit .env with strong SECRET_KEY, POSTGRES_PASSWORD, HTTPS CORS origin, SMTP credentials
docker compose up -d --build
```

Verify liveness and readiness:

- `GET http://localhost:8000/health` → `{"status": "ok", ...}`
- `GET http://localhost:8000/ready` → `{"status": "ready", "database": "available"}`

## Troubleshooting

- **Readiness returns 503**: Verify `DATABASE_URL` and PostgreSQL network access.
- **Email verification fails in production**: Set `SMTP_HOST`, `SMTP_FROM`, `SMTP_USE_TLS=true`, and credentials.
- **Partner API submission returns `blocked_by_credentials`**: Supply `PROVIDER_ALLOWED_HOSTS`, `PARTNER_APPLY_ENDPOINT`, and `PARTNER_APPLY_TOKEN`.
- **External boards show `manual_action_required`**: Expected behavior; external sites without authorized APIs require manual submission using exported PDF/DOCX resumes.

## Deployment Verification Boundary (22 Dec 2026)

The Dockerfile and Compose configuration were inspected but not built or started because Docker was unavailable. PostgreSQL runtime, SMTP delivery and hosted production startup were not verified. Use a verified database backup and rehearse migrations on a restorable copy before deployment.
