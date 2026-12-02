# Ordered tasks
Read SCOPE and ARCHITECTURE once at kickoff; thereafter only relevant sections. Each task is a separate chat and commit after human review. All tasks inherit AGENTS.md. Do not implement future tasks.

## Week 1 — validate + foundation
- T01 (manual): interview 10–20 cleaning owners; confirm missed calls, booking workflow, travel constraints, willingness to pay. Seek 3 pilots; record actual findings; no fictional evidence. Stop/revise target if no demand.
- T02: inspect repository; scaffold only if empty; establish Next.js/TS, package lock, lint, typecheck, test scripts, env.example and CI. Acceptance: clean install, build and checks pass; no business pages yet.
- T03: create initial migrations for orgs, memberships, locations; auth and owner onboarding. Acceptance: sign-up creates tenant atomically; unauthenticated denied; cross-tenant read/write tests fail safely.
- T04: app shell and design tokens; responsive nav, reusable form/table/state components, accessible sign-in/onboarding. Acceptance: keyboard navigation, mobile viewport, real routes only; no dummy pages.

## Week 2 — operating data
- T05: customer CRUD/search and archive, scoped roles. Acceptance: validation, duplicate handling, staff permission tests, no cross-tenant leakage.
- T06: service CRUD, price/duration, staff profiles and service eligibility. Acceptance: valid money/duration, owner-only writes, archive protects existing bookings.
- T07: weekly availability and time-off editor. Acceptance: reject invalid intervals, timezone/DST tests, overlapping time-off handling.

## Week 3 — booking
- T08: availability query and transactional booking creation with migration constraints. Acceptance: two concurrent requests for same staff/time yield one success; invalid hours/time-off rejected; replay returns same booking.
- T09: calendar/list and booking form using T08. Acceptance: real data, day/week views, loading/error/empty states, mobile list, no conflicting booking.
- T10: reschedule, cancel, complete, no-show and audit. Acceptance: transition matrix tested, reschedule atomic, cancellation releases capacity; staff permissions tested.
- T11: public booking link with service/availability and customer details; rate limit. Acceptance: tenant derived from slug, no private customer/staff data exposure, confirmation from committed booking, duplicate requests safe. For cleaning pilot use owner-defined service areas and fixed service duration; route optimization deferred.

## Week 4 — voice
- T12: Retell sandbox adapter, authenticated webhook and server-side agent/number mapping. Acceptance: invalid signature rejected, duplicate events safe, unknown tenant rejected; no real calls yet.
- T13: tools for availability and booking with explicit confirmation; same service as web. Acceptance: tool schema validated, idempotent writes, no invented success, sandbox call creates real test booking.
- T14: verified caller reschedule/cancel, business FAQ and transfer/message fallback. Acceptance: unverified caller cannot read or change existing booking; failures return safe response; no prompt injection changes tool permissions.
- T15: voice settings and call history; configure business hours, number, fallback. Acceptance: owner-only config, redacted logs, recording off, actual sandbox call test and failure simulation.

## Week 5 — money
- T16: invoices for completed bookings, integer money and invoice status. Acceptance: correct totals, duplicate invoice prevented, tenant scoped; no tax claims beyond configured pilot rules.
- T17: Stripe Connect sandbox onboarding and hosted checkout. Acceptance: merchant scoped, verified webhook, replay/out-of-order tests, amount/currency mismatch rejected, no card data stored.
- T18: invoice payment UI and receipt status, refund initiated by authorized owner with confirmation if supported by approved pilot policy. Acceptance: status from webhook, failure/retry behavior, duplicate refund safe; otherwise explicitly defer refund UI and document manual process.

## Week 6 — communications and dashboard
- T19: durable notification jobs and Resend sandbox email confirmations/reminders. Acceptance: deduplication, cancellation invalidates reminder, bounded retries, opt-out rules where applicable, no send on rollback.
- T20: Twilio SMS adapter only after consent and registration requirements verified. Acceptance: opt-in recorded, STOP honored, failure and duplicate handling; if blocked keep SMS disabled and email functional.
- T21: owner dashboard: today's appointments, completed jobs, unpaid invoices, call outcomes. Acceptance: computed from scoped records, correct time range, empty state and no fake metrics.

## Week 7 — hardening
- T22: end-to-end flows from web and voice booking to completion/payment; role and tenant regression tests. Acceptance: deterministic Playwright and database checks pass; sandbox call/payment evidence recorded separately.
- T23: security/privacy review and fixes in scoped patches: RLS, IDOR, webhook auth, secrets, rate limits, retention, audit, backups/restore. Acceptance: critical/high findings resolved or release blocked.
- T24: accessibility/responsive polish and performance; fix measured problems only. Acceptance: keyboard, screen reader labels, mobile booking, no placeholder controls; CI green.

## Week 8 — pilot
- T25: staging deploy configuration, monitoring, rollback and operational runbook. Acceptance: explicit approval before deployment; migrations tested; health check and restore drill.
- T26 (manual): onboard consenting pilot customers; confirm policies, phone/SMS consent, payment ownership, support process and pricing; no live rollout before approvals.
- T27: fix only reproducible pilot blockers with regression tests; no feature expansion. Acceptance: observed workflows succeed; unresolved blockers documented.
- T28: release review and go/no-go checklist: isolation, booking concurrency, voice fallback, payments, communications, backups, support, privacy, accessibility, actual pilot acceptance. No production release if critical checks fail.
