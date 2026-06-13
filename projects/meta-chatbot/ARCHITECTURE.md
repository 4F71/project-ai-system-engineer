# Architecture Deep Dive

Engineering decisions behind the Gelecek Psikoloji appointment system.

---

## 1. Webhook Concurrency & The 3-Second Rule

### The Constraint

Meta Cloud API imposes a strict 3-second response window on webhook deliveries. If the server does not return `200 OK` within 3 seconds, Meta marks the delivery as failed and retries — which re-triggers the same message through the bot's state machine, causing duplicate processing, state corruption, and potentially an infinite retry loop that pegs CPU at 100%.

### The Architecture

The webhook handler is split into two phases:

**Phase 1 — Acknowledge** *(synchronous, <10ms)*
- Verify Meta HMAC-SHA256 signature
- Return `200 OK` immediately
- Extract message payload

**Phase 2 — Process** *(asynchronous, background)*
- Enqueue message into a per-user p-queue (concurrency: 1)
- Queue processes: state machine, DB writes, calendar API, SMS

The HTTP response is completely decoupled from business logic execution time. Meta never times out.

### Per-User Queue Design

Each WhatsApp chat ID gets its own queue instance stored in a `Map`. This means:
- Two different users are processed in parallel (no global bottleneck)
- Two rapid messages from the same user are processed sequentially (no state corruption)
- Completed queues are evicted on `idle` event (no memory growth with scale)

### Why concurrency: 1 Per User?

Consider a user who taps "Confirm" twice in rapid succession. Without serialization, both messages enter the state machine simultaneously. Both read `state = WAITING_CONFIRMATION`. Both attempt to create an appointment. The database constraint would catch the duplicate, but the user would receive two different bot responses. With concurrency:1, the second message waits until the first completes — by which time the state has advanced and the second tap is handled gracefully.

---

## 2. Database Sentinel Pattern — Solving the NULL Uniqueness Gap

### The Problem with NULL

PostgreSQL's uniqueness constraint has a documented behavior: `NULL != NULL`. If a nullable column is part of a composite unique index, any two rows where that column is `NULL` are considered distinct — even if all other columns match. This means:

```
appointmentDate=2026-06-15T10:00:00Z, therapistId=DEFAULT, deletedAt=NULL  ← Row A
appointmentDate=2026-06-15T10:00:00Z, therapistId=DEFAULT, deletedAt=NULL  ← Row B

Unique constraint: NO VIOLATION (because NULL ≠ NULL)
```

Two patients could book the exact same slot. The database would not stop it.

### The Sentinel Solution

`deletedAt` is declared **non-nullable** with a default of the Unix epoch (`1970-01-01T00:00:00Z`). Active appointments all share this sentinel value. Cancelled appointments receive a real current timestamp.

```
State        | deletedAt value
-------------|------------------------------------------
Active       | 1970-01-01T00:00:00Z  (sentinel, constant)
Cancelled    | 2026-06-10T14:32:00Z  (real timestamp)
```

The composite unique index `(appointmentDate, therapistId, deletedAt)` now works correctly:
- Two active bookings for the same slot → same sentinel → **unique violation → rejected**
- An active booking and its cancelled predecessor → sentinel vs real timestamp → **no conflict → slot reusable**

When the database raises a P2002 (unique constraint) error, the controller translates it into a `409 DOUBLE_BOOKING` response with a patient-friendly message. No 500 errors surface for this class of conflict.

### Multi-Therapist Readiness

`therapistId` defaults to `"DEFAULT_THERAPIST"`. The composite index covers it from day one. Adding a second therapist requires no schema migration — just providing a different therapist identifier when creating appointments.

---

## 3. PrismaClient Singleton — Preventing Connection Pool Exhaustion

### The Discovery

During the pre-production audit (Day 7), every service and controller file was found to instantiate its own `new PrismaClient()`. Prisma opens a connection pool per client instance, defaulting to 10 connections. The project had 8 service/controller files × 10 connections = **80 simultaneous database connections** on every request.

Railway's free-tier PostgreSQL allows a maximum of 25 connections. Under any real traffic, the database would return `too many connections` and the entire system would halt.

### The Fix

A single `database.js` module creates one `PrismaClient` instance at process start. All services import from this module. The connection pool collapses from a theoretical 80 to a real 1 (managed pool).

This fix was categorized as a **BLOCKER** in the audit — the system would have crashed on its first busy day.

---

## 4. SMS Idempotency — Three-Layer Storm Protection

Sending duplicate SMS messages is the worst outcome for a reminder system. A patient receiving six "reminder" messages for tomorrow's appointment is a support incident.

### Layer 1: PENDING Pattern

Before the SMS API call is made, a `SmsLog` record is inserted with `status: PENDING`. If the server crashes or network drops mid-send, the log exists. On next run, the idempotency check finds the PENDING record and skips — the message is never sent twice just because the process restarted.

After API response: update to `SENT` or `FAILED`.

### Layer 2: Cron Idempotency Check

The daily reminder cron does not simply query "who has an appointment tomorrow?" It queries: "who has a confirmed appointment tomorrow **and has no REMINDER_24H + SENT record in SmsLog**?"

Running this cron 10 times on the same day sends exactly 1 SMS per patient. Running it after a server restart on the same day sends 0 duplicates.

### Layer 3: Daily Per-Number Cap

An additional check limits any single phone number to 3 sent SMS messages per 24 hours across all message types. If a software bug triggers runaway sending, the cap halts it before significant financial damage occurs.

A separate volume alarm in the cron logs an error-level alert if more than 50 SMS messages are dispatched in a single cron run — indicating something has gone wrong at scale.

---

## 5. Google Calendar — Service Account over OAuth

### Why Not OAuth?

The traditional OAuth 2.0 flow issues a `refresh_token` that Google rotates. Applications created in Google Cloud with "Testing" status have refresh tokens that expire after **7 days**. A production service using an OAuth flow would silently lose calendar write access every week, requiring the operator to manually re-authenticate through a browser flow — which is impossible for a headless server process.

Even "In Production" OAuth applications are subject to consent screen reviews, policy changes, and token revocation when user sessions are invalidated.

### Service Account Architecture

A Google Cloud service account is created with a JSON private key file. The key does not expire. The psychologist's personal Google Calendar grants the service account email "Can edit events" permission. The server authenticates using the key file at startup and maintains a long-lived auth client for the lifetime of the process.

No browser, no consent flow, no token rotation. The calendar integration has been uninterrupted since initial deployment.

---

## 6. Timezone Architecture

Railway servers run in UTC. The clinic is in Ankara, UTC+3 (Europe/Istanbul). Without explicit timezone handling, three classes of failure occur:

1. **Cron drift**: A cron scheduled at `0 9 * * *` fires at 09:00 UTC = 12:00 Istanbul. Reminder SMS arrives 3 hours late.

2. **Slot calculation errors**: "Today's available slots" computed from UTC midnight spans a different calendar day than Istanbul midnight.

3. **Calendar event times**: Events created with raw `new Date()` appear 3 hours off in the psychologist's calendar view.

### Solution Stack

- `TZ=Europe/Istanbul` environment variable set in Railway — aligns the Node.js process clock
- All cron jobs explicitly pass `{ timezone: 'Europe/Istanbul' }` to node-cron
- All date arithmetic uses `date-fns-tz` functions (`fromZonedTime`, `toZonedTime`, `format` with explicit timezone)
- `new Date()` is never used for business logic date construction
- PostgreSQL stores in UTC; the application layer always converts to/from Istanbul before display or comparison

---

## 7. Calendar Sync Retry Architecture

Google Calendar API calls are fire-and-forget after the appointment is saved. If the API is temporarily unavailable, the appointment still exists in the database — the calendar is the secondary record.

Two fields on each appointment track sync state:
- `googleCalendarSynced` (Boolean)
- `googleCalendarSyncRetries` (Integer, capped at 3)
- `googleCalendarSyncError` (String — last error message)

The hourly retry cron queries appointments where `synced = false AND retries < 3`. For each, it attempts the calendar write. On success: `synced = true`, error cleared. On failure: `retries++`, error message updated.

After 3 failures, the appointment remains in the database with `synced = false, retries = 3`. The admin dashboard surfaces these with the error detail visible, signaling that manual intervention is required.

This prevents the "ghost appointment" scenario — a session that exists in the database but is invisible on the psychologist's calendar.

---

## 8. Architectural Evolution — What Changed During Development

| Decision Point | Initial Approach | Evolved Approach | Trigger |
|---------------|-----------------|-----------------|---------|
| Calendar auth | OAuth refresh token | Google Service Account | Risk analysis: tokens expire every 7 days in test mode |
| DB uniqueness | Nullable `deletedAt` with partial index | Non-nullable sentinel value | NULL uniqueness gap discovered before schema finalized |
| Webhook handling | Synchronous handler | Immediate 200 + p-queue | Meta 3-second rule + concurrency concern |
| Prisma instances | One per service file | Global singleton | Pre-production audit: 80 connections vs 25-connection limit |
| Rate limiting | Applied to webhook route | Applied to admin API only | Meta CDN IPs shared across all users — rate limit blocked all traffic |
| Cron schedule | Fixed time (09:00 once) | Hourly idempotency check | Railway server restart risk; SMS deduplication requirement |
| Log transport | File (error.log, combined.log) | Stdout only in production | Railway filesystem is ephemeral; files destroyed on redeploy |
| Default password | Hardcoded `admin123` in seed | Env var with random fallback | Security audit — hardcoded credentials are a deployment risk |

---

## 9. Security Layers

| Layer | Mechanism |
|-------|-----------|
| Webhook authenticity | HMAC-SHA256 signature verification (Meta `x-hub-signature-256` header) |
| Admin session | JWT with configurable expiry; bcrypt password hashing (10 rounds) |
| Admin brute force | Rate limiter: 10 attempts per 15 minutes on login endpoint |
| Appointment ownership | Cancellation requests validated against the requesting user's phone number |
| SQL injection | Prisma ORM — parameterized queries, no string interpolation |
| XSS | HTTP security headers via Helmet.js middleware |
| CORS | Restricted to `FRONTEND_URL` environment variable value only |
| Secrets | No credentials in source; service account JSON base64-encoded as environment variable |
| Graceful shutdown | SIGTERM handler — in-flight requests complete before process exits |
