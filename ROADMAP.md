# Roadmap — MatchVictorious

Victorious Framework · 2026-12-12. One PR per item. Draft PRs only; no release or Supabase deploy without the owner's word.

| # | Item | Why | Done when |
|---|---|---|---|
| V1 | Remove fleet ties | The app is standalone (owner, 2026-12-12) but still ships a fleet API, the `FLEET_CONTROL` permission and a VictorLaunch theme client. | `fleet/`, `theme/FleetTheme*`, `FleetThemeReceiver`, the `OPEN_SCREEN` filter and `FLEET_CONTROL` are gone with their tests; README and manual have no fleet sections; the app keeps its own neon theme. Whether `fdroid-ping.yml` (distribution through fleet-fdroid) stays is the owner's call. |
| V2 | CI for Supabase | Migrations and functions are unchecked. | CI starts a local Supabase, applies all migrations, runs RLS tests (a user cannot read others' private rows or change `verification_status`), and type-checks the functions. Nothing deployed. |
| V3 | Device pass | No hardware testing. | Sign-up, discovery, match, chat, liveness, delete account checked on a phone against a test project. |
| V4 | Release 0.11.0 | Releases lag the source. | Signed build from CI, only when the owner asks. |

Later: a liveness vendor in production (`docs/setup/liveness-vendor.md`), more import providers as platforms publish export formats.
