# Gelecek Psikoloji — WhatsApp Appointment Automation

**Production case study.** A fully autonomous scheduling assistant built for a psychology clinic in Ankara, Turkey. Live since June 2026.

---

## The Problem

A practicing psychologist was losing 1–2 hours daily to appointment logistics: confirming bookings over phone calls, manually adding sessions to Google Calendar, sending reminder messages, and tracking no-shows. Missed reminders led to no-shows. No-shows meant lost revenue with no documentation. There was no single source of truth for the clinic's schedule.

## The Solution

A WhatsApp-native scheduling system where patients book, view, and cancel their own appointments using Meta Cloud API interactive elements (quick-reply buttons, list pickers). No app downloads. No learning curve. The same channel patients were already using.

The system handles the full appointment lifecycle autonomously:

- Patient sends any message → receives an interactive menu
- Books an appointment through a guided conversation flow
- Receives an SMS confirmation via Netgsm within seconds
- Receives an SMS reminder 24 hours before the session
- Admin manages everything through a web panel (randevu tablosu, calendar sync status, SMS logs)
- Psychologist receives a WhatsApp digest every morning and evening with the day's schedule

---

## Impact

| Metric | Before | After |
|--------|--------|-------|
| Time spent on booking logistics | ~90 min/day | ~5 min/day |
| Appointment no-show tracking | Manual, inconsistent | Automated (NO_SHOW status + cron) |
| SMS reminders sent | 0 | Every confirmed appointment, 24h prior |
| Double-bookings | Occasional (phone overlap) | Zero (DB-level constraint) |
| Calendar sync | Manual copy-paste | Real-time, automatic |

System has been live in production since June 2026 and has processed bookings across all appointment states: CONFIRMED, COMPLETED, CANCELLED, NO_SHOW.

---

## Tech Stack

| Layer | Technology | Why |
|-------|-----------|-----|
| Runtime | Node.js 20+ (ES modules) | Long-term LTS, native async |
| Framework | Express.js | Lightweight, flexible |
| Database | PostgreSQL on Railway | ACID guarantees for booking constraints |
| ORM | Prisma | Type-safe queries, migration history |
| WhatsApp | Meta Cloud API (official) | Interactive messages, 24h window compliance |
| SMS | Netgsm REST API | Turkish carrier, reliable delivery |
| Calendar | Google Calendar API + Service Account | Non-expiring credentials, no OAuth flow |
| Queue | p-queue | Per-user concurrency:1 webhook protection |
| Cron | node-cron | In-process scheduler (3 jobs) |
| Auth | JWT + bcrypt | Admin panel session management |
| Timezone | date-fns-tz (Europe/Istanbul) | All date math Istanbul-aware |
| Logging | Winston | Structured logs, production stdout mode |
| Frontend | React 18 + Vite + Tailwind CSS | Fast admin panel |
| UI Data | TanStack Table v8, Recharts | Appointment table, stats charts |
| Deploy | Railway (backend + DB), Vercel (admin panel) | Push-to-deploy |

---

## Key Engineering Features

### Booking Integrity
- **Sentinel Pattern** on `deletedAt` field eliminates the PostgreSQL `NULL` uniqueness gap — active appointments share one sentinel date, cancelled appointments use real timestamps, composite unique index enforces the constraint at the database engine level
- **P2002 handling** in controllers: conflicting bookings return a user-friendly `DOUBLE_BOOKING` 409 rather than a 500

### Webhook Reliability
- **Immediate 200 OK** before any processing — Meta's 3-second timeout never triggers
- **Per-user p-queue** (concurrency: 1) ensures sequential processing per chat ID even under rapid message bursts
- **Memory-safe queue cleanup** — idle queues are evicted from the in-memory Map automatically

### SMS Guarantees
- **3-layer storm protection**: daily per-number limit → cron volume alarm → PENDING idempotency pattern
- **Idempotency check** on reminders: cron queries `SmsLog` for an existing `REMINDER_24H + SENT` record before sending — running the job N times sends exactly 1 message
- **Netgsm safe parser**: the API returns raw strings, not JSON — the adapter handles both formats without crashing

### Calendar Reliability
- **Retry cron** (hourly): failed syncs are retried up to 3 times, then surfaced on the admin dashboard with the error detail and retry count visible

### Observability
- **Dashboard sync card**: shows every appointment with `googleCalendarSynced: false`, error message, and retry count
- **Morning/evening WhatsApp digests** to the psychologist with day summary, upcoming sessions, and form-completion reminders
- **Structured Winston logs** — production mode writes to stdout only (Railway persists this); file transports disabled to avoid ephemeral filesystem loss on redeploy

---

## Test Coverage — Edge Cases Verified

These scenarios were explicitly tested during development, with results documented in audit reports:

| Scenario | Method | Result |
|----------|--------|--------|
| Double-booking race condition | Two concurrent booking attempts for the same slot | Second request receives 409 `DOUBLE_BOOKING` |
| SMS duplicate reminder | Cron triggered twice in same day | Second run skips — `SmsLog` record exists |
| Session timeout | User left conversation mid-flow for 35 minutes | Next message resets to `START`, menu re-displayed |
| Google Calendar API outage | Simulated unavailability during booking | Appointment saved with `synced: false`; retry cron picked it up next hour |
| Webhook concurrency | 3 rapid messages from same user | Processed sequentially via p-queue, no state corruption |
| Cancellation ownership | Attempted cancel of another patient's appointment via crafted payload | Ownership check failed silently, "not found" returned |
| Rate limiter vs Meta CDN | All users share Meta's CDN IPs | Rate limiter removed from webhook route; only admin API rate-limited |
| SIGTERM during active request | Railway deploy during active webhook processing | Graceful shutdown handler waits for in-flight requests |

---

## System Architecture

```
┌─────────────────────────────────────────────────────┐
│                    Patient (WhatsApp)                │
└────────────────────┬────────────────────────────────┘
                     │ Meta Cloud API (webhook)
                     ▼
┌─────────────────────────────────────────────────────┐
│  Railway — Backend (Node.js / Express)              │
│                                                     │
│  ┌─────────────┐   ┌──────────────────────────┐    │
│  │  Webhook    │   │  Admin REST API           │    │
│  │  Handler    │   │  (JWT-protected)          │    │
│  └──────┬──────┘   └──────────────┬───────────┘    │
│         │ p-queue                 │                 │
│         ▼                         ▼                 │
│  ┌─────────────────────────────────────────────┐   │
│  │           Business Logic Services           │   │
│  │  appointment · conversation · availability  │   │
│  │  sms · calendar · validation                │   │
│  └─────────────────┬───────────────────────────┘   │
│                    │                               │
│  ┌─────────────────┼───────────────────────────┐   │
│  │ Cron Jobs       │                           │   │
│  │ reminders 09:00 │ noshow 20:00              │   │
│  │ calendarRetry   │ (hourly)                  │   │
│  └─────────────────┴───────────────────────────┘   │
└────────┬────────────────────────┬───────────────────┘
         │                        │
         ▼                        ▼
┌───────────────┐    ┌────────────────────────────────┐
│  PostgreSQL   │    │  External APIs                 │
│  (Railway)    │    │  Netgsm SMS                    │
│               │    │  Google Calendar               │
│  Appointment  │    │  Meta WhatsApp Cloud API       │
│  SmsLog       │    └────────────────────────────────┘
│  ConvState    │
│  Setting      │    ┌────────────────────────────────┐
│  AdminUser    │    │  Vercel — Admin Panel          │
└───────────────┘    │  React + Tailwind + TanStack   │
                     └────────────────────────────────┘
```

---

## Development Timeline

Built in 8 focused sessions over 8 days (May 20 – May 24, 2026), followed by deployment and post-launch hardening through June 2026.

- **Days 1–2:** Prisma schema, Express server, core services, input validation
- **Days 3–4:** WhatsApp state machine, p-queue webhook layer, SMS, Google Calendar, cron jobs
- **Day 5:** Integration testing — 6 test scenarios, all green
- **Day 6:** Admin panel (React) — auth, tables, modals, settings, charts
- **Day 7:** Production audit — 18 bugs identified and resolved in one session
- **Day 8:** Calendar integration test, security hardening (gitignore, env validation)
- **June:** Railway + Vercel deployment, DNS, Meta Business Verification, production debug

**39 commits · 32 backend source files · 12 admin panel source files · 5 database models**

---

## v2 Roadmap

The architecture was built multi-therapist-ready from day one (`therapistId` on every appointment, composite unique index). The following features are planned:

- Patient portal — web interface for patients to view and reschedule their own appointments
- Online payment — Iyzico payment integration at booking confirmation
- Video sessions — automatic Google Meet / Zoom link generation
- Waitlist — when a slot is cancelled, automatically notify queued patients
- Multi-therapist UI — the data model already supports it; the interface is next
