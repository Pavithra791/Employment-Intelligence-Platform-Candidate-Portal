# Environment Variables

Copy `.env.example` to `.env` and supply real values. Never commit `.env`.

| Variable | Required in Production | Description |
|---|---|---|
| `APP_NAME` | No | Application display name |
| `ENVIRONMENT` | Yes (`production`) | Runtime environment (`development` / `production`) |
| `SECRET_KEY` | Yes (≥32 chars) | JWT signing secret (`python -c "import secrets; print(secrets.token_urlsafe(48))"`) |
| `DATABASE_URL` | Yes | SQLite or PostgreSQL (`postgresql+psycopg://...`) URL |
| `UPLOAD_DIR` | Yes | Persistent private directory outside `frontend/static` |
| `MAX_UPLOAD_MB` | No | Max upload size (default `5`) |
| `CORS_ALLOWED_ORIGINS` | Yes (HTTPS in prod) | Exact comma-separated allowed origins |
| `SMTP_HOST` / `SMTP_PORT` / `SMTP_USERNAME` / `SMTP_PASSWORD` / `SMTP_FROM` / `SMTP_USE_TLS` | If email verification required | SMTP delivery settings |
| `PROVIDER_ALLOWED_HOSTS` | If partner feeds/apply used | Exact HTTPS host allow-list (SSRF protection) |
| `PARTNER_APPLY_ENDPOINT` | Optional | Authorized partner submission HTTPS endpoint |
| `PARTNER_APPLY_TOKEN` | Optional | Bearer token for authorized partner submission API |
| `ADMIN_BOOTSTRAP_TOKEN` | Optional (≥32 chars) | One-time admin bootstrap token |
| `LLM_ENABLED` | No (`false`) | Enable optional OpenAI-compatible candidate assistant adapter |
| `LLM_BASE_URL` | If `LLM_ENABLED=true` | HTTPS base URL (HTTP allowed only for localhost) |
| `LLM_API_KEY` | If `LLM_ENABLED=true` | Provider API key for the OpenAI-compatible endpoint |
| `LLM_MODEL` | If `LLM_ENABLED=true` | Model identifier sent in chat completion requests |
| `LLM_TIMEOUT_SECONDS` | No (`20`) | Request timeout in seconds (3–90) |
| `LLM_MAX_TOKENS` | No (`700`) | Maximum completion tokens (64–3000) |
| `LOG_LEVEL` | No | `DEBUG`, `INFO`, `WARNING`, `ERROR`, or `CRITICAL` |

## Verification Note (22 Dec 2026)

`.env.example` was inspected and is included as the environment template. No real credentials were supplied or tested. Keep `.env` out of source control and configure production secrets through the deployment secret manager. SMTP and authorized partner API settings require live configuration and separate verification.
