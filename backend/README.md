# Backend

This is the Django backend for Open-Source-Contribution-Atelier.

## Environment Variables

The backend is configured via environment variables, loaded from a `.env` file in this directory (see `.env.example` for a starting template). Below are the key variables used in `config/settings.py`.

| Variable | Description | Default |
|---|---|---|
| `SECRET_KEY` | Django secret key used for cryptographic signing | `django-insecure-dev-key-not-for-production-use-32bytes!!` |
| `DEBUG` | Enables Django debug mode | `False` |
| `DJANGO_ENV` | Explicit environment name (`development`/`production`) | `development` |
| `DATABASE_URL` | Primary database connection string | SQLite fallback |
| `REPLICA_DATABASE_URL` | Optional read-replica database connection string | Falls back to `DATABASE_URL` |
| `REDIS_URL` | Redis connection string for caching/channels | `redis://127.0.0.1:6379/0` |
| `ALLOWED_HOSTS` | Comma-separated list of allowed hostnames | `localhost,127.0.0.1` |
| `CORS_ALLOWED_ORIGINS` | Comma-separated list of allowed CORS origins | `http://localhost:5173,http://127.0.0.1:5173` |
| `FRONTEND_URL` | URL of the frontend app (used for CORS and password reset links) | `http://localhost:5173` |
| `FIELD_ENCRYPTION_KEY` | Base64-encoded 32-byte key for AES-GCM field encryption | Dev-only default provided |
| `STRIPE_PUBLISHABLE_KEY` | Stripe publishable API key | — |
| `STRIPE_SECRET_KEY` | Stripe secret API key | — |
| `STRIPE_WEBHOOK_SECRET` | Stripe webhook signing secret | — |
| `OPENAI_API_KEY` | OpenAI API key for the AI Tutor feature | — |
| `GITHUB_CLIENT_ID` / `GITHUB_CLIENT_SECRET` | GitHub OAuth credentials (user login) | — |
| `GITHUB_APP_ID` / `GITHUB_PRIVATE_KEY_PATH` / `GITHUB_WEBHOOK_SECRET` | GitHub App credentials (webhooks/API access) | — |
| `SENTRY_DSN` | Sentry error-tracking DSN | — |
| `EMAIL_BACKEND` | Django email backend | Console backend (dev-safe) |

For local development, copy `.env.example` to `.env` and fill in the values relevant to the features you're working on.
