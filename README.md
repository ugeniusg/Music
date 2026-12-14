# EVGENY ALIMPIEV — Music Label

**Repository:** `ugeniusg/Music`  
**Website target:** `alimpiev.com`  
**Project type:** independent music production label / creative production.

This repository is the canonical working source for the label website and its project documentation. The public-facing label name is exactly **Evgeny Alimpiev**. This is a label and production project, not a conventional personal résumé or personal-brand portfolio.

## Canon
Read [CANON.md](CANON.md) before changing brand language, visuals, audio behaviour, or site scope. The philosophy is in [docs/PHILOSOPHY.md](docs/PHILOSOPHY.md).

## Current implementation
A minimal, mobile-first landing page with supplied portrait artwork, a black/violet luminous atmosphere, one Play/Stop control, and a singing-bowl sound recording. Autoplay is attempted but never relied upon; browsers may block audible autoplay, so manual playback remains available.

## Structure
- `index.html` — static landing page, no framework or runtime dependency.
- `assets/hero-reference.png` — user-supplied visual.
- `assets/still-water.wav` — original user-supplied audio master.
- `assets/still-water.mp3` — playback derivative; WAV remains preserved.
- `docs/` — architecture, decisions, asset manifest, delivery, roadmap and status.

## Local preview
Run `python -m http.server 8000` from the repository root and open `http://localhost:8000`.

## Delivery boundary
First publish only to an isolated Cloudflare Pages preview. Do not change production DNS, `alimpiev.com` routing, existing Workers, D1 or R2 during preview work. Domain cutover requires a separate verified plan and explicit owner approval.
