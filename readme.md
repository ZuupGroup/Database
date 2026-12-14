# Zuup Database

Schema documentation for the shared Supabase/Postgres project used by the Zuup ecosystem.

> This repository contains documentation and migration intent only. It must never contain production rows, credentials, access tokens, private keys, or exported personal data.

## Source of truth

- Supabase project: `zuup`
- Project ref: `qnapwukqhybziduhzpow`
- Region: `ap-northeast-2`
- Schema documented here: `public`
- Last inspected: 2026-12-14 (Asia/Kolkata)
- Current migration history includes:
  - `20260930092012 remove_legacy_auth_profile_triggers`
  - `20260930093445 restore_legacy_auth_triggers`

The live database remains authoritative. Every structural change must be represented by a reviewed, forward-only migration and then documented here.

## Domain map

| Area | Tables | Purpose |
| --- | --- | --- |
| Identity and account | `profiles`, `user_profile_details`, `user_roles`, `apple_profiles`, `user_passkeys` | Account profile, identity details, roles, Apple profile linkage, and passkey credentials |
| Authentication and compliance | `auth_audit_logs`, `kyc_verifications`, `kyc_verification_links` | Login/security audit history and KYC verification workflow |
| People and community | `employees`, `clubs`, `club_members` | Public people directory and club membership |
| Events | `events`, `event_rsvps`, `event_stations`, `event_checkins`, `workshops` | Event publishing, registrations, station operations, check-ins, and workshops |
| Payments | `payment_links`, `payments` | Payment link records and payment/session state |
| Referrals | `referrers`, `referral_clicks`, `submissions` | Referral ownership, click tracking, and submitted referrals |
| Product data | `code_projects`, `watch_history`, `validate`, `certificates`, `jobs`, `moza_data`, `zuup_work_master` | Code projects, media history, validation records, certificates, jobs, semantic content, and work records |

## Security baseline

1. Enable RLS on every public table that contains account, payment, KYC, referral, or operational data.
2. Public reads must be limited to intentionally public records, such as published events or approved directory entries.
3. Writes must be tied to `auth.uid()`, an explicit service role, or a narrowly scoped admin/leader policy.
4. Never expose Aadhaar data, payment metadata, passkey public-key material, audit IPs, or private profile fields through public APIs.
5. Use the smallest possible select projection in client applications. Do not use `select('*')` for sensitive tables.
6. Do not store access tokens, refresh tokens, or raw identity-provider responses in this repository.
7. Add indexes for every foreign key and for frequent public filters such as event status/date and employee slug.
8. Document any policy change beside the migration that introduced it.

## Change workflow

1. Inspect the live table, constraints, indexes, and policies.
2. Write a named migration in UTC timestamp order.
3. Review the migration for privacy, rollback, and RLS impact.
4. Apply it through the approved Supabase migration path.
5. Run type generation and application tests.
6. Update `schema/tables.md` and this README.
7. Deploy the affected Cloudflare service only after the database check passes.

## Planned next migrations

- Add nullable ownership to public people listings so a signed-in member can opt in to the people map without changing existing directory rows.
- Add explicit public-listing consent and moderation state rather than making every authenticated profile public.
- Add or verify indexes and RLS coverage for event and club workflows.
- Keep any deprecated service in maintenance mode until its data consumers and redirects are verified.

See [schema/tables.md](schema/tables.md) for the inspected table inventory and key columns.
