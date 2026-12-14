# Public schema inventory

Inspected from the live Supabase project on 2026-12-14. This is a structural inventory, not a data export.

## Identity and account

- `profiles`: `id`, `user_id`, `email`, `full_name`, `display_name`, `dob`, `phone`, `avatar_url`, onboarding state, favorite genres, timestamps.
- `user_profile_details`: `user_id`, email/name/username/country/phone, mailing address JSON, avatar/cover URLs, gallery JSON, updated timestamp.
- `user_roles`: `id`, `user_id`, role, created timestamp.
- `apple_profiles`: `id`, `user_id`, display name, avatar URL, created timestamp.
- `user_passkeys`: `id`, `user_id`, email, label, public-key SPKI, algorithm, counter, transports, created/last-used timestamps.

## Authentication, KYC, and audit

- `auth_audit_logs`: client/app, action, user email, IP/country, status, details JSON, created timestamp.
- `kyc_verifications`: verification identity/status fields, masked identity references, photo/address fields, and timestamps. Treat as highly restricted.
- `kyc_verification_links`: session, recipient/client, redirect, status, verified user, creator, expiry.

## People and clubs

- `employees`: slug, name, photo URL, position, department, location, chapter, hierarchy, founder flag, bio/social links, phone/email fields, joined date, skills, pronouns, tagline, created timestamp. Existing rows predate opt-in ownership; do not infer consent from presence in this table.
- `clubs`: leader, contact fields, school/city/grade, proposed name, status, teacher approval, slug/join code, timestamps.
- `club_members`: club, user, role, joined timestamp.

## Events and workshops

- `events`: slug, club, title/summary, date, venue/city, capacity, INR ticket price, banner color, status, creator, timestamp.
- `event_rsvps`: event/user, attendee contact, optional Aadhaar last four, pass code, payment status/session, created timestamp.
- `event_stations`: event, station name/type, volunteer emails, active flag, timestamp.
- `event_checkins`: station, RSVP, scanner, scan timestamp.
- `workshops`: title/description/banner, start/end, mode/location/venue, creator, slug, timestamp.

## Payments and referrals

- `payment_links`: link id, amount/currency, description, customer fields, short URL, status, metadata, timestamp.
- `payments`: payment/order/session IDs, amount/currency/status, customer fields, client name, metadata, timestamp.
- `referrers`: user-owned email/code and created timestamp.
- `referral_clicks`: referrer and created timestamp.
- `submissions`: referrer, platform, URL, ticket count, status, created timestamp.

## Product and operations

- `code_projects`: user, name/description/language, files JSON, public flag, timestamps.
- `watch_history`: user, media identifiers/title/poster/backdrop, progress/duration/season/episode, watch/create timestamps.
- `validate`: certificate-style code/name/email/issued-for/date, created timestamp.
- `certificates`: certificate code, recipient, title, club/event/issuer, signature hash, issued timestamp.
- `jobs`: job title/slug/description, tags, location, salary, type, application link, created timestamp.
- `moza_data`: type/content/metadata/embedding, created timestamp.
- `zuup_work_master`: organization/entity/user identifiers, payload JSON, status/version, created/updated timestamps.

## Relationship notes

- User-facing records generally use UUIDs for users and entities.
- Club and event records form the main community graph: clubs can own events; RSVPs belong to events; stations and check-ins operate on event RSVPs.
- Payment sessions may be referenced by event registrations and payment records.
- Public people directory records currently have no required account ownership column. A future opt-in migration should add ownership and moderation fields without rewriting existing rows.
- JSON/array fields are intentionally summarized here; use the live schema and migration files for exact types and constraints.

## Privacy and retention

This repository intentionally omits row counts and row contents. Production data must stay in Supabase. KYC, account, audit, payment, referral, and event-contact fields require least-privilege access, retention limits, and deletion/export paths documented in the relevant service policy.
