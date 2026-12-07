# SettlD

Split, prove, settle. Shared expenses without the group-chat math: scan a receipt, assign items, and everyone pays their share with the proof kept next to the bill.

**Live demo:** https://setld-chi.vercel.app/

![SettlD](docs/screenshot.png)

## What it does

- Receipt scanning: snap a photo, get an itemized bill (Groq vision models)
- Per-person shares with a colored split view, edits kept with the bill
- Payment tracking and settle-up through Stripe (virtual cards behind a feature flag)
- SMS payment links, OTP verification and unpaid reminders through Twilio
- Receipt, payment proof and every edit stored together, offline-first

## Stack

- Backend: FastAPI + PostgreSQL (SQLAlchemy + Alembic), Celery for async receipt parsing, Docker Compose
- Mobile: React Native
- Web: React + Vite
- Services: Stripe (payments), Twilio (SMS + Verify), Groq (receipt vision)

## Run it

```bash
cp .env.example .env   # local Postgres defaults work out of the box
docker compose up --build
```

API on :8000, web on :3000. See `.env.example` for the hosted-Postgres, Stripe, Twilio and Groq settings.

## License

MIT
