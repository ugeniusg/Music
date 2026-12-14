# EVGENY ALIMPIEV — Music Production

**Repository:** `ugeniusg/Music`  
**Website target:** `alimpiev.com`  
**Preview:** Cloudflare Pages project `alimpiev-preview`  
**Canonical media origin:** `https://assets.alimpiev.com/`

This repository is the canonical source for website code, design decisions, and asset metadata. The public-facing label name is exactly **EVGENY ALIMPIEV — MUSIC PRODUCTION**.

## Canon

Read [CANON.md](CANON.md) before changing brand language, visuals, audio behaviour, or site scope. Read [docs/ASSET_MANIFEST.md](docs/ASSET_MANIFEST.md) before touching any image or audio.

## Asset architecture

- **R2 bucket:** `alimpiev-media` (dedicated to this website and label assets).
- **Public asset domain:** `assets.alimpiev.com` (attached to the bucket; TLS minimum 1.2).
- **Website code:** this GitHub repository, deployed through Cloudflare Pages.
- **Asset metadata and integrity:** `docs/ASSET_MANIFEST.md`, including byte size, dimensions, and SHA-256 for approved masters.

### Non-negotiable asset rules

1. Preserve uploaded master files byte-for-byte. Never overwrite a master with a screenshot, thumbnail, re-encoded copy, or AI regeneration.
2. Keep originals and derivatives separate. Derivatives must have distinct filenames and be generated from the master.
3. For the hero artwork, use responsive CSS sizing with `object-fit: contain` (or a full-width image element with intrinsic aspect ratio); do not crop, stretch, or rebuild the artwork in HTML.
4. Before publishing a changed asset, verify its dimensions, byte size, MIME type, and SHA-256. Verify the remote object after upload.
5. Keep code changes independent of asset changes. Changing button colour, spacing, typography, or layout must not alter the master image.
6. Do not mark Play as working until the exact approved audio object is present in R2 and browser playback has been tested on mobile and desktop.

## Current verified state

- Dedicated R2 bucket `alimpiev-media` created in APAC.
- Custom domain `assets.alimpiev.com` attached and enabled with minimum TLS 1.2.
- The approved hero PNG is identified in the current working session and its metadata/hash are recorded in [docs/ASSET_MANIFEST.md](docs/ASSET_MANIFEST.md).
- The approved PNG and audio master have **not yet been uploaded and verified in R2**. Do not claim the live preview uses the master until that step is complete.
- Older `hero-reference.webp` in the repository is a low-size reference only, not the approved master.

## Local preview

Run `python -m http.server 8000` from the repository root and open `http://localhost:8000`.

## Delivery boundary

Publish experiments only to the isolated Cloudflare Pages preview. Do not change production DNS or `alimpiev.com` routing. The dedicated media subdomain is for static assets only. Production site cutover requires a separate verified plan.
