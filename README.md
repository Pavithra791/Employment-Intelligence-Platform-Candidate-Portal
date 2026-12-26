# Project Nightfall — Candidate Career Intelligence Platform

A full-stack, privacy-first **Candidate Career Intelligence Platform** built with **FastAPI**, **SQLAlchemy 2.0**, **Alembic**, and a zero-dependency **Linear + Stripe–inspired Light/Dark vanilla JS & CSS design system**.

Project Nightfall integrates **7 career intelligence capabilities** seamlessly inside **10 main candidate navigation features** — designed for deterministic, evidence-backed career guidance with strict candidate data ownership and zero mandatory external AI/cloud dependencies.

---

## Problem Statement & Objectives

Candidates often juggle disconnected spreadsheets, generic job boards, and opaque resume tools that either fabricate proficiency claims or automate submissions without consent. **Project Nightfall** solves this by providing:

- **One connected, candidate-owned workspace** for profile, resume, skills, jobs, applications, and career growth.
- **Deterministic, evidence-backed intelligence** that clearly distinguishes verified skills from self-assessed mentions and never invents salary or hiring-probability claims.
- **Explicit human-in-the-loop control** over every external application action — no automatic third-party submissions, no CAPTCHA bypass, and no hidden external integrations.
- **Enterprise-grade security & UX**: JWT + refresh rotation, MFA/TOTP, strict IDOR isolation, private validated PDF/DOCX storage, WCAG 2.2 AA contrast & heading hierarchy, Light/Dark themes, and zero external CDN requests.

---

## Screenshots

### Public Experience (Light & Dark Themes — Phase 18)
![Public Home Light Mode](reports/integrated_career_intelligence/phase_18/screenshots/public_home_light_1440.png)
![Public Home Dark Mode](reports/integrated_career_intelligence/phase_18/screenshots/public_home_dark_1440.png)
![Sign In Light Mode](reports/integrated_career_intelligence/phase_18/screenshots/signin_light_1440.png)
![Register Dark Mode](reports/integrated_career_intelligence/phase_18/screenshots/register_dark_1440.png)

### Dashboard (Light & Dark Themes)
![Dashboard Light Mode](docs/screenshots/dashboard-light.png)
![Dashboard Dark Mode](docs/screenshots/dashboard-dark.png)

### Skill Analysis (Light & Dark Themes)
![Skill Analysis Light Mode](docs/screenshots/skill-analysis-light.png)
![Skill Analysis Dark Mode](docs/screenshots/skill-analysis-dark.png)

### Career Development & Responsive Mobile
![Career Development Light Mode](docs/screenshots/career-development-light.png)
![Career Development Dark Mobile](docs/screenshots/career-development-mobile-dark.png)

### Settings (Dark Mode)
![Settings Dark Mode](docs/screenshots/settings-dark.png)

*(All screenshots are captured using synthetic demo data `qa.p15@example.com` on a disposable local SQLite database — zero real candidate records are included.)*

---

## Ten Main Navigation Features

1. **Dashboard** — Career adaptability score meter, risk indicators, Career Twin snapshot, KPI metric grid, next actions, and recommended jobs.
2. **My Profile** — Personal info, professional profile, education, experience, skills, additional details, and Career Twin summary with provenance.
3. **My Resume** — Versioned PDF/DOCX uploads, readability preview, primary resume selection, and Career Evidence Vault management.
4. **Skill Analysis** — Verified vs self-assessed skill inventory, duplicate detection, market skill demand bars, role mappings, resilience factors, and Skill Evolution activity logging.
5. **Find Jobs** — Multi-filter search over stored postings, inline Opportunity Value Analysis, Opportunity Radar, readiness checklist with explicit manual approval, saved jobs, and search alerts.
6. **My Applications** — Application history, contact-sharing controls, interviews, offers, and manual application preparation history.
7. **Career Development** — Target role readiness, adaptability assessment & history, FuturePath scenario comparison, alternative pathways, saved plans, and milestone tracking.
8. **AI Career Assistant** — Candidate-scoped deterministic grounded chat assistant with expandable evidence citations and clear-history control.
9. **Notifications** — Unified in-app notification feed, mark read / mark all read, and email delivery status panel.
10. **Settings** — MFA enrollment/disable, Light/Dark/System appearance selector, employer discovery consent, notification preferences, password change, JSON data export, deletion scope preview, and session management.

---

## Seven Integrated Career Intelligence Capabilities

All seven capabilities live inside their existing parent pages (no standalone navigation items):

| Capability | Integrated Into | What It Does |
|---|---|---|
| **FuturePath Simulator** | Career Development, Find Jobs, Dashboard | Persistent career scenario creation, comparison (up to 5 roles), alternative pathways by skill overlap, saved plans, and milestone status tracking. |
| **Career Resilience Index** | Dashboard, Skill Analysis, Career Development | Explainable weighted adaptability score with missing-data renormalization, risk indicators, recommendations, and historical snapshots. |
| **AutoApply Intelligence** | My Applications, Find Jobs, My Resume | Job-specific readiness checklist, eligibility checks, draft saving, explicit candidate approval (`422` without confirmation), and manual tracking. **No auto-submission.** |
| **Skill Evolution Navigator** | Skill Analysis, Career Development | Distinguishes verified vs self-assessed skills, recommends missing role skills, and records self-reported learning/correction events. |
| **Career Evidence Vault** | My Resume, My Profile | Versioned resumes, projects, certificates, achievements, validated PDF/DOCX uploads, downloads, categorization, updates, deletion, and skill ID linking. |
| **Opportunity Value Analyzer** | Find Jobs → Job Details | Inline skill, location, work-mode, and employment-type compatibility plus honest salary comparison (never invents missing salary data). |
| **Career Twin** | My Profile, Dashboard | Synchronized candidate snapshot with section-level provenance, timestamps, target-role coverage, and refresh controls. |

---

## Technology Stack

- **Backend:** Python 3.12, FastAPI `0.115.12`, SQLAlchemy `2.0.40`, Alembic `1.15.2`, Pydantic `2.11.4`, Uvicorn `0.34.2`
- **Database:** SQLite (local development / disposable testing) or PostgreSQL via `psycopg[binary]==3.2.6`
- **Security & Parsing:** PyJWT `2.10.1`, `pypdf==5.4.0`, `python-docx==1.1.2`, `python-multipart==0.0.20`
- **Frontend:** Zero-dependency vanilla JavaScript, semantic HTML5, CSS custom properties (Light + Dark design tokens, inline SVG icons, local system font stack)
- **Testing:** `pytest==8.3.5`, `httpx==0.28.1`, Node.js built-in test runner (`node --test`), local Chromium CDP E2E

---

## Architecture Overview

```text
Browser (candidate_portal.html + candidate-portal.js + candidate-portal.css)
        │  Bearer JWT + Refresh Rotation
        ▼
FastAPI Application (app/main.py — 363 /api/ routes)
  ├── app/candidate_intelligence.py   (Career Twin, Resilience, FuturePath, Radar, Opportunity Value, Evolution, Readiness, Assistant)
  ├── app/candidate_career.py         (Evidence Vault CRUD/Upload/Download, Career Paths, Milestones)
  ├── app/candidate_portal.py         (Profile details, Completeness, Learning Progress, Resume Versions, Notifications, Settings)
  ├── app/candidate_profile.py        (Education, Experience, Skills CRUD, Skill normalization)
  ├── app/auth_routes.py & security.py (JWT, Refresh Sessions, MFA/TOTP, Lockout, Rate Limiting)
  └── SQLAlchemy 2.0 ORM + Alembic (87 tables) → SQLite / PostgreSQL
```

For full details see [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

---

## Quick Start (Windows)

```powershell
# 1. Create and activate virtual environment
python -m venv .venv
.venv\Scripts\activate

# 2. Install pinned dependencies
pip install -r requirements.txt

# 3. Configure environment (copy placeholders and set SECRET_KEY + DATABASE_URL)
Copy-Item .env.example .env
# Generate a secret key:
python -c "import secrets; print(secrets.token_urlsafe(48))"

# 4. Run database migrations (example using a local SQLite database)
$env:DATABASE_URL="sqlite:///./local_demo.db"
alembic upgrade head

# 5. Start the server
uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Open **`http://127.0.0.1:8000/`** for the Public Home Page, **`/login`** to sign in, **`/register`** to create a candidate account, or **`/candidate`** for the authenticated Candidate Portal workspace. See [docs/INSTALLATION_WINDOWS.md](docs/INSTALLATION_WINDOWS.md) for full instructions.

---

## Testing Summary

Verified locally against isolated disposable SQLite databases:

- **Backend test suite (`313` collected):** **`306` passed, `0` failed, `7` skipped** (`test_postgresql_compatibility.py` awaiting disposable PostgreSQL credentials).
- **Frontend unit tests (`npm run test:frontend`):** **`2` passed, `0` failed**.
- **JavaScript syntax (`node --check`):** **PASS**.
- **Static security & lint (`ruff check --select S,F,E9`):** **PASS** across candidate modules.
- **Live headless Chromium CDP E2E:** **`19 / 19` checks passed**, `0` JS exceptions, `0` API 4xx/5xx.
- **WCAG 2.2 AA live DOM audit (Phase 15, `20/20` theme × page):** **`0` low-contrast issues, `0` heading skips, `0` unlabeled buttons/inputs, `0` small mobile touch targets**.
- **6-viewport responsive matrix (`1440×900` → `360×800`):** **`0 / 60` overflow failures**.

See [docs/TESTING_GUIDE.md](docs/TESTING_GUIDE.md).

---

## Documentation Index

- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)
- [docs/DATABASE_DESIGN.md](docs/DATABASE_DESIGN.md)
- [docs/API_DOCUMENTATION.md](docs/API_DOCUMENTATION.md)
- [docs/FEATURE_GUIDE.md](docs/FEATURE_GUIDE.md)
- [docs/INSTALLATION_WINDOWS.md](docs/INSTALLATION_WINDOWS.md)
- [docs/TESTING_GUIDE.md](docs/TESTING_GUIDE.md)
- [docs/SECURITY.md](docs/SECURITY.md)
- [docs/PROJECT_STRUCTURE.md](docs/PROJECT_STRUCTURE.md)
- [reports/integrated_career_intelligence/phase_16/](reports/integrated_career_intelligence/phase_16/)
- [reports/integrated_career_intelligence/phase_18/](reports/integrated_career_intelligence/phase_18/)
- [reports/github_readiness/FINAL_GITHUB_READINESS_REPORT.md](reports/github_readiness/FINAL_GITHUB_READINESS_REPORT.md)

---

## Security & Privacy

- All candidate routes enforce strict bearer JWT authentication and `user.id` ownership checks (IDOR returns `404` / `403`).
- `app/candidate_automation.py` is **not** mounted in `app/main.py`; automatic external job submission is disabled.
- Uploaded resumes and evidence documents accept only readable **PDF/DOCX** files stored under candidate-prefixed private paths outside static web roots.
- External AI/LLM (`LLM_ENABLED=false`), SMTP, and external job-provider feeds are disabled by default.
- `.gitignore` excludes `.env`, `*.db`, `*.sqlite*`, `private_uploads/`, `backups/`, `*.zip`, `.venv/`, `node_modules/`, and test caches.

---

## Known Limitations

- **Live PostgreSQL compatibility (7 skipped tests):** requires a disposable PostgreSQL database with credentials.
- **Historical SQLite downgrade (`2c7e9f31a640_normalized_taxonomy.py`):** `alembic upgrade head` passes cleanly, but full downgrade past `2c7e9f31a640` fails on SQLite because named foreign keys on `jobs` are not dropped inside `op.batch_alter_table("jobs")`. Left unmodified pending explicit approval.
- **Third-party `axe-core` scan & online CVE feed (`pip-audit`):** not executed under offline restrictions.
- **Independent third-party penetration testing:** not performed.

---

## Future Improvements

- Execute the 7 live PostgreSQL compatibility tests in CI with an ephemeral Postgres service container.
- Remediate historical SQLite downgrade inside `op.batch_alter_table("jobs")` after review.
- Add automated `axe-core` and `pip-audit` gates in GitHub Actions.
- Optional read-only local/partner LLM wording adapter (currently disabled by default).

---

## Author

- **Project:** Project Nightfall — Candidate Career Intelligence Platform
- **Author:** `[Your Name]` *(placeholder — add your name before publishing)*
- **Contact:** `[your.email@example.com]` | `[GitHub URL]` | `[LinkedIn URL]`
