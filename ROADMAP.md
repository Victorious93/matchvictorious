# Roadmap — MatchVictorious

Victorious Framework · 2026-12-12. One PR per item. Draft PRs only; no release or Supabase deploy without the owner's word.

| # | Item | Why | Done when |
|---|---|---|---|
| V1 | Fleet API reachable by the controller | `FLEET_CONTROL` is signature-level and the controller has a different key (ARCHITECTURE §4.1). | `FleetReceiver` and the open-screen activity authorize by caller package plus pinned droidcommand-AI certificate (as other fleet apps do), the signature permission is dropped or kept only as an extra gate, tests cover allowed and refused callers, and the manual's Fleet API section is updated. |
| V2 | CI for Supabase | Migrations and functions are unchecked. | CI starts a local Supabase, applies all migrations, runs RLS tests (a user cannot read others' private rows or change `verification_status`), and type-checks the functions. Nothing deployed. |
| V3 | Device pass | No hardware testing. | Sign-up, discovery, match, chat, liveness, delete account checked on a phone against a test project. |
| V4 | Release 0.11.0 | Releases lag the source. | Signed build from CI, only when the owner asks. |

Later: a liveness vendor in production (`docs/setup/liveness-vendor.md`), more import providers as platforms publish export formats.
