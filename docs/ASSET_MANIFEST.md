# Asset manifest — Evgeny Alimpiev Music Production

Updated: 2026-12-14
Repository: `ugeniusg/Music`
Working branch: `preview/site-manager-foundation`

## Approved hero master

| Field | Verified value |
|---|---|
| Working-session filename | `a_high_quality_vibrant_digital_poster_wallpaper_s.png` |
| Format | PNG |
| Dimensions | 1672 × 941 px |
| File size | 1,831,132 bytes |
| SHA-256 | `0cbc163e5f59dd651298fadfadc4002d74c53951d3793753dab19e7ea72a9781` |
| Intended use | Responsive website hero |
| Approved composition | No circular halo around the head; purple light waves, portrait, “EVGENY ALIMPIEV”, “MUSIC PRODUCTION”, integrated Play symbol. |

The PNG master is stored persistently in ChatGPT Library at `/Alimpiev/Music Production/Original Masters/evgeny-alimpiev-hero-master.png` and was materialized from the exact conversation upload for verification. It must remain byte-for-byte unchanged. CSS should scale it responsively without cropping or stretching. Any web-optimized derivative must be separately named, generated from this master, and visually checked. Never replace the master with a screenshot, regenerated image, or a chat thumbnail.

## Repository state verified

The current branch contains only `assets/hero-reference.webp` in `assets/`:
- 6,390 bytes according to GitHub directory metadata;
- Git blob SHA `fc6c33ed025455e55477b0c36bfcb8645f482c93`.

This small WebP is **not** the approved PNG master.

An older version of this manifest mentioned `assets/hero-reference.png`, `assets/still-water.wav`, and `assets/still-water.mp3`. Those entries are not present in the current branch's `assets/` directory and the audio paths were not found at the checked locations. Treat those earlier rows as stale, not as proof that the files are available.

## Audio / Play control

No approved audio master has yet been verified in the current repository. Do not show a fake success state or claim that Play works until the exact approved audio file is located, uploaded, and checked. Record its filename, MIME type, byte size, duration, sample rate, and SHA-256 before wiring the player.

## Publication state and limitation

The PNG is persistently archived in ChatGPT Library and its dimensions, byte size, and SHA-256 have been verified. A dedicated Cloudflare R2 bucket `alimpiev-media` and public asset domain `assets.alimpiev.com` have been provisioned, but the master has **not yet** been uploaded to R2. Do not claim the website is using the full-quality master until a remote R2 copy exists and its bytes/hash are verified.
