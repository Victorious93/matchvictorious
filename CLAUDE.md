# CLAUDE.md — MatchVictorious

Victorious Framework app. **Standalone: no ties to any fleet application** (owner, 2026-12-12). Read this first, then [ARCHITECTURE.md](ARCHITECTURE.md) and [ROADMAP.md](ROADMAP.md). Next build item: ROADMAP V1.

## What it is

A privacy-first dating app (`com.victorious.match`, version 0.11.0, minSdk 26) with two parts: a platform on Supabase (email accounts, profiles, discovery, matches, realtime chat, moderation, liveness verification, safety tools, optional LiveKit calls, FCM push and Play Billing) and an on-device import hub for data exports the user requests from other dating apps.

## Build and test

```bash
./gradlew testDebugUnitTest assembleDebug
```

- CI (`.github/workflows/android.yml`) runs both. `fdroid-ping.yml` still pings fleet-fdroid on release; see ROADMAP V1.
- The app needs `MV_SUPABASE_URL` and `MV_SUPABASE_PUBLISHABLE_KEY` (Gradle property or env). The build refuses a `service_role` or `sb_secret_` key. Never commit one.
- `app/debug.keystore` is the standard public debug key. Release signing reads `MV_RELEASE_*` from the environment.
- Supabase migrations and Edge Functions are not deployed by CI.

## Where things live

- `app/src/main/java/com/victorious/match/`: `backend/` (Supabase client code), `ui/`, `providers/` (import parsers), `data/`, `match/`, `safety/`, `push/`, plus `fleet/` and `theme/` (fleet ties slated for removal, ROADMAP V1).
- `supabase/migrations/` (schema, RLS, definer RPCs) and `supabase/functions/` (`delete-account`, `liveness`, `livekit-token`, `play-verify`, `send-push`, `date-share`).
- `docs/MANUAL.md` (also in-app), `docs/setup/` for push, calls, billing and liveness vendor, `PRIVACY.md`.

## Rules for working here

- Standalone app: add nothing that talks to, depends on or is controlled by another fleet app (droidcommand-AI, VictorLaunch or others).

- Access control lives in RLS and definer RPCs. Every new table gets RLS on, explicit grants, and writes through RPCs or service-role functions.
- Clients must never be able to set `verification_status` or `is_banned`; the `fix_profile_protect` trigger enforces this. Keep it.
- Location stays approximate (0.01° grid on device and by trigger). Imports stay on the device, encrypted.
- Never ask for other apps' passwords, automate other apps, use an accessibility service or read notifications.
- New migrations get a new timestamped file; do not edit applied ones.
- Keep docs true to the code; label claims [Certain], [Likely] or [Guessing].
- Open draft PRs. No releases or Supabase deploys unless the owner asks.

---
Victorious Framework · written 2026-12-12 from the code at 5b07888
