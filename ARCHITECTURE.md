# Architecture — MatchVictorious

Victorious Framework · written 2026-12-12 from the code at 5b07888. Labels: [Certain] read in the code, [Likely] strong inference, [Guessing] assumption.

## 1. Shape

[Certain] One Android module (`:app`, about 43 Kotlin sources, 13 unit-test files) plus a Supabase backend in the same repo (12 migrations, 6 Edge Functions).

```
Android app ──publishable key + user JWT──▶ Supabase (Postgres + RLS + definer RPCs, Realtime, Storage)
                                         └─▶ Edge Functions (service role): delete-account, liveness (AWS Rekognition),
                                             livekit-token, play-verify, send-push, date-share
Import hub: user-requested exports (Tinder JSON/ZIP, generic ZIP/JSON/HTML) → parsed on device → AES-256-GCM store
```

## 2. Trust model

[Certain]
- The publishable key is public; RLS decides access. Writes to sensitive tables go through definer RPCs or service-role functions.
- `fix_profile_protect` forces `verification_status` and `is_banned` on insert and keeps them unchanged on update, so a client cannot verify or unban itself.
- Liveness: AWS Rekognition through the `liveness` function when configured (the function sets `verified`), otherwise an on-device ML Kit gesture challenge that only moves the profile to `pending`; a moderator approves through `mod_review_liveness_impl`. Five starts per 24 hours, 30-minute expiry.
- Location is snapped to a 0.01° grid on the device and again by a database trigger.

## 3. Android surfaces

[Certain] from `app/src/main/AndroidManifest.xml`:
- `MainActivity` (launcher); an activity for `OPEN_SCREEN` and `fleet.FleetReceiver` for `STATUS` and `PING`, both guarded by `com.victorious.match.permission.FLEET_CONTROL` with `protectionLevel="signature"`.
- `FleetThemeReceiver` (exported; refreshes the theme). `CheckinReceiver` and `MvMessagingService` are not exported.
- Permissions: internet, coarse location (optional), notifications, microphone, camera, and its own `FLEET_CONTROL`.

## 4. Known gaps

1. **[Certain] The app still carries fleet ties, but it is meant to be standalone** (owner, 2026-12-12): the `fleet/` API (`FleetApi`, `FleetReceiver`, the `OPEN_SCREEN` activity filter and the `FLEET_CONTROL` permission), the VictorLaunch theme client (`theme/`, `FleetThemeReceiver`), the README's fleet section and the manual's Fleet API section. [Certain] The fleet API was never reachable anyway: its signature permission needs the controller to share MatchVictorious's signing key, and droidcommand-AI's debug key differs. See ROADMAP V1.
2. **[Certain] No device testing is claimed.**
3. **[Certain] Latest GitHub release is `v0.1.0-debug`**, far behind the 0.11.0 source.
4. **[Certain] Supabase migrations and functions have no CI checks** (no lint, no `supabase db` test run, no function type-check).
5. **[Certain]** Without a liveness vendor, verification rests on moderators reviewing an on-device challenge; [Likely] that challenge can be fed a virtual camera, so moderator review is the real check.
