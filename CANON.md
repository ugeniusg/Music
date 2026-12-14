# CANON — EVGENY ALIMPIEV MUSIC LABEL

**Version:** 1.0-draft · **Date:** 2026-12-14 · **Status:** initial owner-direction draft; approval pending.

## 1. Identity
- Canonical public name: **Evgeny Alimpiev**.
- Project identity: independent music production label.
- Primary domain: `alimpiev.com`.
- Working repository: `ugeniusg/Music`.
- This is a label and production project, not a conventional personal portfolio.

## 2. Purpose
Create, produce, shape and present original music and sound works under the Evgeny Alimpiev label identity. The website is the label's minimal digital entrance: it communicates atmosphere and authorship immediately, then lets the visitor hear the sound.

## 3. Creative philosophy
Sound comes first. A work is experienced before it is explained. Space, silence, resonance, texture and emotional clarity are creative materials. Technology is a production instrument, not the identity of the work. The label values intentional sound, coherent presentation and authored creative decisions over volume, trend-chasing or decorative complexity.

## 4. Brand expression
- Dark, immersive black-to-violet visual field; luminous purple accents.
- Confident, minimal and cinematic; not gloomy, funeral-like or overloaded.
- Public-facing name is written exactly **Evgeny Alimpiev**.
- Do not invent sub-labels, artist rosters, genre claims, release catalogues or service promises until confirmed by the owner.

## 5. First website experience
- One-screen, mobile-first landing page.
- Supplied portrait artwork as the hero visual.
- One clear circular Play/Stop button controls the supplied bowl-resonance recording.
- Attempt audible autoplay on page load, while treating browser blocking as normal; manual playback must always work.
- No forms, analytics, trackers, payment flows or backend in the first version.

## 6. Asset integrity
- Preserve user-provided originals byte-for-byte.
- `still-water.wav` is the original audio master; `still-water.mp3` is a playback derivative, never a replacement for the WAV.
- Do not substitute, regenerate, crop destructively or silently retouch the supplied hero image.
- Verify SHA-256 checksums before replacement or restoration; see [asset manifest](docs/ASSET_MANIFEST.md).

## 7. Technical principles
- Static-first, low-dependency implementation.
- GitHub `ugeniusg/Music` is the canonical source for code and documentation.
- Preview must be isolated from production infrastructure.
- No production DNS, Worker, D1, R2 or domain changes during preview.
- Accessibility: semantic button, accessible name, reduced-motion respect and readable status.

## 8. Authority and change control
The owner is final authority on label identity, creative direction, assets, releases and domain launch. Material changes to name, purpose, philosophy, asset provenance, audio behaviour, production infrastructure or launch scope require an explicit decision in [docs/DECISIONS.md](docs/DECISIONS.md).

## 9. Open questions — intentionally not assumed
Genre positioning, catalogue strategy, artist roster, distribution partners, commercial model and future content structure remain owner decisions.
