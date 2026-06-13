# Engineering Journey

A chronological record of real engineering decisions, bugs caught, and lessons learned while building this system. Written from internal development logs and audit reports.

---

## The Build — 8 Days

**May 20 — Day 1: Foundation**

The project started with architecture, not code. Two risk analysis documents were written before a single line of application logic was produced — one identifying production risks, one cataloguing assumptions that could fail. Nine architectural gaps were identified in the initial spec. The timeline was extended from 13 days to 22 to account for them.

The first decision that proved its worth: declaring `deletedAt` as non-nullable with a sentinel default instead of using a nullable soft-delete column. This was noted in the risk analysis as a potential PostgreSQL uniqueness trap. Getting it right in the schema on Day 1 prevented a class of bugs that would have been painful to migrate out of later.

**May 21 — Days 2, 3, 4: Core Services + Bot**

The WhatsApp state machine was built and tested against a live test number within 48 hours. The ngrok integration test scored 5/5 — new appointment, cancel, view, session timeout, and unsupported message type were all handled correctly.

The p-queue concurrency layer was implemented at this stage. The original draft had the queue processing synchronously (returning 200 only after business logic completed). This was caught during review and corrected: the 200 must be sent before any downstream API calls begin.

One bug was self-identified during this phase but not immediately reported in the review: the calendar retry cron was updating the retry counter in the database, then passing the original (pre-update) appointment object to the calendar API. If the API call failed, the catch block would write back the old retry count — effectively erasing the increment. The counter could never reach 3. Affected appointments would retry indefinitely. This was documented in the internal log and fixed before the next audit.

**May 22 — Days 5, 6: Testing + Admin Panel**

Day 5 was dedicated to integration testing. Six test scenarios were run:
1. Double-booking race condition (two concurrent requests, same slot)
2. SMS idempotency (cron triggered twice)
3. Session timeout (35-minute inactivity)
4. Google Calendar sync failure and recovery
5. Webhook concurrency (3 rapid messages)
6. Netgsm error code handling

All six passed. The admin panel was then built in a single session — login, randevu tablosu with filtering and pagination, detail modals with SMS history, calendar sync status, settings management, and Recharts statistics — and was functional by end of day.

**May 23 — Day 7: The Production Audit**

Before any deployment, the entire codebase was subjected to a systematic line-by-line audit. 31 files, approximately 2,000 lines of code. The findings:

- 4 BLOCKER-level issues (would prevent the system from functioning at all)
- 7 HIGH severity (security gaps, data integrity issues)
- 7 MEDIUM/LOW (behavioral edge cases, code hygiene)

All 18 were resolved in the same session. The most impactful blockers:

**The 8-Client Database Problem**: Every service file was instantiating its own Prisma client. 8 clients × 10 connections = 80 database connections. The production database limit was 25. The system would have crashed under any real traffic. Fixed by creating a singleton instance shared across all modules.

**The Rate Limiter Trap**: The webhook route had an IP-based rate limiter. Meta Cloud API delivers all WhatsApp messages from a small set of CDN IP addresses — meaning a single busy patient could exhaust the rate limit for the entire clinic. The rate limiter was removed from the webhook route and applied only to the admin API.

**The Invisible Cancelled Appointments**: The admin panel's appointment list always filtered by `deletedAt = sentinel`. Cancelled appointments have a real timestamp in that field — so they matched no rows. The "Cancelled" filter returned zero results. Always. The query logic was corrected to use `deletedAt: { not: sentinel }` for cancelled status queries.

**The Reconfirmation Double-Booking Window**: The appointment status endpoint accepted `CONFIRMED` as a target status. If an admin cancelled an appointment (moving `deletedAt` to a real timestamp, freeing the slot) and then changed the status back to `CONFIRMED`, the appointment record would have `status=CONFIRMED` but a non-sentinel `deletedAt` — invisible to the system, but the slot was now technically available for a second booking. `CONFIRMED` was removed from the allowed status transitions.

---

## War Story 1 — The "False-Positive Email" (Commit d81773d1)

During post-launch work on June 13, an email alert system was added to surface production errors in real time. The WhatsApp bot acknowledged: "Mail gönderildi" (message sent). But the email never arrived.

The failure mode was subtle. The nodemailer transport was invoked with a fire-and-forget pattern — errors in the async send chain were logged but not surfaced to the calling context. The success message was sent based on the API call being dispatched, not on confirmed delivery. This is a classic issue with fire-and-forget: the caller sees "I dispatched this" not "this succeeded."

The deeper problem was infrastructure: Railway blocks outbound SMTP ports (465 and 587). No SMTP-based email solution could work on this platform without a relay. HTTP-based transactional email APIs (Resend, Brevo) were evaluated but rejected for various practical reasons.

The email system was removed entirely. The lesson: validate that a third-party integration can actually complete its network calls in the target environment before building application logic on top of it. "Works locally" and "works on Railway" are not the same thing.

---

## War Story 2 — The Netgsm Adapter

The Netgsm SMS API does not return JSON. It returns raw strings.

A successful send returns something like `"00 1234567890"` — the first two characters are the response code, the remainder is the message ID. An error returns just a code: `"30"` (bad credentials), `"40"` (unregistered sender header), `"70"` (invalid phone format).

Standard HTTP client response parsing assumes JSON. Calling `response.data.code` on a raw string yields `undefined`. Calling `JSON.parse("00 1234567890")` throws a SyntaxError. The first integration attempt crashed on the response parse step.

The fix: an adapter that checks `typeof response.data`. If it is a string, it splits on whitespace, interprets the first two characters as the response code, and returns a normalized success/error object. If it is an object (in case Netgsm ever updates their API), it passes through. Downstream code never sees the raw response.

This is a textbook case for the adapter pattern: isolate the weird third-party behavior behind an interface that returns consistent types.

A secondary issue: Netgsm's API requires phone numbers without a leading zero, in `905XXXXXXXXX` format. The bot normalized all input to this format during the conversation flow. But appointments created through the admin panel bypassed the bot's normalization step — a patient entering `0555...` through the admin form would have their phone stored differently, causing them to see no results when searching by phone number through the bot. The normalization function was added to all appointment creation paths, not just the WhatsApp flow.

---

## War Story 3 — Production Crisis: Two Bugs at Once (June 10)

Six days after the system went live, the bot stopped responding. The error code was `100` with subcode `33`: "Object does not exist or missing permissions."

The diagnosis was slow because two separate bugs were active simultaneously, and they shared symptom space.

**Bug A — Token and Portfolio Hierarchy**: The original system user had been restricted by Meta due to an advertising compliance issue. A new system user was created, assets were assigned, permissions were set. But the token continued to fail. The issue was structural: the WhatsApp Business Account sat inside a sub-portfolio, which was linked to a parent portfolio that had not completed business verification at the required level. Tokens generated from the sub-portfolio level were not inheriting the necessary permissions. The fix required generating the token from the top-level portfolio account.

**Bug B — Button Title Character Limit**: Once Bug A was resolved, a new error code appeared: `131009`. The main menu button title "🗓 Randevu Gör/Düzenle" was 22 characters long. Meta's limit for button titles is 20 characters. The emoji counted as 2. The button had been over-limit since the system launched, but the error was masked by Bug A — the request never reached the button validation layer while the token was invalid.

The title was shortened to 14 characters. Both bugs resolved.

Lesson: when two bugs are active, resolving the first one doesn't mean the root cause is found — it means the next bug is now visible. In a production debug session, solve the visible error, then immediately re-test from scratch rather than declaring resolution.

---

## Patterns That Proved Their Worth

**Pre-code risk analysis.** Writing down what could go wrong before touching the codebase forced several architectural decisions that would have been expensive to retrofit: the sentinel pattern, the service account auth, the timezone handling, the idempotency pattern.

**Audit before deploy.** The Day 7 audit caught 18 bugs — 4 of which would have prevented the system from operating at all. Running a systematic audit session produced a return impossible to achieve through ad hoc code review.

**Separation of concerns in the cron.** The reminder cron queries the database for "who hasn't received a reminder yet" rather than "who has an appointment tomorrow." This single design choice made the entire SMS layer resilient to server restarts, clock drift, and double-execution.

**Staging validation for external APIs.** The Google Calendar integration was tested end-to-end with a visible test event before production. The Netgsm adapter was tested with a real SMS send before the cron logic was built. External integrations that appear to work in isolation sometimes fail in composition — testing the full chain early surfaces this.

---

## What Would Be Done Differently

**The gitignore gap.** The Google Service Account JSON key file was placed in a directory that was not covered by the initial `.gitignore` patterns. A `git add .` at any point during development would have committed production credentials to the repository. The gap was caught during review, but it should have been verified at setup time as part of the security checklist.

**SMTP validation.** The email alert system was built, deployed, and only then discovered to be blocked at the infrastructure level. Five minutes of checking Railway's network policy documentation would have redirected the effort toward an HTTP-based email API from the start — or confirmed that the feature should be deferred.

**Hypothesis discipline in production debugging.** During the June 10 incident, the diagnosis anchored too long on one hypothesis (asset assignment) after the evidence had moved on. Production debugging benefits from explicit hypothesis states: "we are currently testing X because of evidence Y; if X is ruled out we move to Z." Without this structure, iteration cycles elongate.
