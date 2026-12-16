# Legalize — Backend API

REST API for **Legalize**, a legal-services platform that connects clients with lawyers: legal-aid conversations, lawyer profiles, case assignment, appointments, documents, payments and notifications, with AI-assisted case analysis running in background workers.

Frontend: [Legalize-Frontend](https://github.com/yashchandak101/Legalize-Frontend)

## Stack

| Layer | Tech |
|---|---|
| API | Flask 3, Flask-JWT-Extended, Marshmallow |
| Data | PostgreSQL, SQLAlchemy 2, Alembic migrations |
| Async | Celery + Redis |
| Payments | Stripe (incl. webhooks) |
| AI | OpenAI / Anthropic SDKs |
| Deploy | Gunicorn on Render (`render.yaml`) |
| Tests | pytest (unit, service and integration suites) |

## Architecture

The code is layered so that business rules don't depend on Flask or the database:

```
app/
├── api/routes/     # HTTP layer: Flask blueprints, request/response only
├── schemas/        # Marshmallow validation and serialization
├── services/       # Use cases (auth, appointments, assignments, payments, AI…)
├── domain/         # Pure business rules: status lifecycles, permissions, enums
├── repositories/   # Data access, one repository per aggregate
├── models/         # SQLAlchemy models (UUID primary keys)
├── tasks/          # Celery tasks: AI analysis, notifications, cleanup
└── core/           # Config, extensions, logging, security, Celery app
```

Key design points:
- **Role-based access** (user / lawyer / admin), enforced in `domain/permissions.py` rather than scattered across routes.
- **Explicit state machines.** Appointment and case status transitions are validated in `domain/*_rules.py`.
- **Slow work off the request path.** AI suggestions, document analysis and notifications run as Celery tasks.
- **Audit log** for sensitive actions.

## API overview

| Prefix | Purpose |
|---|---|
| `/api/auth` | Register, login (JWT) |
| `/api/users` | User profile |
| `/api/lawyer-profiles` | Lawyer directory and profiles |
| `/api/assignments` | Assigning lawyers to cases |
| `/api/appointments` | Booking and status lifecycle |
| `/api/legal-aid/...` | Legal-aid conversations, messages, documents, sharing |
| `/api/cases/<id>/comments`, `/api/cases/<id>/documents` | Case collaboration |
| `/api/payments` | Stripe payment intents and webhooks |
| `/api/notifications` | In-app notifications, unread count, mark-read |
| `/health` | Health check |

## Running locally

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

export DATABASE_URL=postgresql://user:password@localhost:5432/legalize
export JWT_SECRET_KEY=change-me
export REDIS_URL=redis://localhost:6379/0
# optional: STRIPE_SECRET_KEY, STRIPE_WEBHOOK_SECRET, OPENAI_API_KEY, ANTHROPIC_API_KEY

flask --app run db upgrade      # apply migrations
python run.py                   # API on :5000
celery -A app.core.celery_app worker -l info   # background worker
```

## Tests

```bash
pytest                    # all
pytest tests/unit         # domain + service logic
pytest tests/integration  # API endpoints
```

## Deployment

Deployed on Render with a managed PostgreSQL database. `render.yaml` defines the web service, database and generated secrets. See [RENDER_DEPLOYMENT.md](RENDER_DEPLOYMENT.md).
