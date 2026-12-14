# Site Manager — Music project foundation

**Project:** Evgeny Alimpiev — Music Label  
**Repository:** `ugeniusg/Music`  
**Pages project:** `alimpiev-preview`  
**Status:** architecture foundation; no production changes

## 1. Purpose

Site Manager is the controlled workflow for making visual and content changes to the label website from natural-language or voice instructions while preserving approved source assets and keeping a verifiable history.

The assistant translates an instruction into a small, reviewable change set. It does not regenerate, redraw, recompress, crop, or replace an approved original image unless the owner explicitly requests an image edit.

## 2. Sources of truth

| Concern | Canonical source |
|---|---|
| Website code and project documentation | GitHub repository `ugeniusg/Music` |
| Original media masters | Dedicated asset storage, with exact object keys and SHA-256 recorded in the repository manifest |
| Design and brand decisions | `CANON.md` and `docs/DECISIONS.md` |
| Change history | Git commits and pull requests / preview branches |
| Public preview | Cloudflare Pages project `alimpiev-preview` |
| Production domain | Out of scope until a separately approved launch plan |

Cloudflare Pages is connected to the GitHub repository. The currently inspected Pages project is isolated on `alimpiev-preview.pages.dev`; do not change production DNS or `alimpiev.com` routing during preview work.

## 3. Asset integrity contract

1. Keep each owner-supplied master byte-for-byte.
2. Record file name, MIME type, byte size, dimensions/duration where relevant, SHA-256, and intended use in `docs/ASSET_MANIFEST.md`.
3. Use the original file as the browser source where practical. CSS controls display size; it must not create a new raster master.
4. Do not use destructive `cover` cropping for the approved hero composition. Keep the complete artwork visible with `object-fit: contain` and a matching stage aspect ratio.
5. If responsive variants are ever needed for performance, create explicitly named derivatives from the master, preserve the master, and verify the derivative visually and by dimensions.
6. A changed asset must be a separately approved version, never a silent overwrite.

## 4. Change workflow

For every request:

1. **Interpret** the requested change and identify the exact project, page, component, asset, and target device.
2. **Inspect** the current source and relevant manifest entries before editing.
3. **Protect** the current approved version by creating a branch named `preview/<short-change-name>`.
4. **Implement** the smallest possible change. Avoid unrelated formatting or redesign.
5. **Verify** the diff, asset hashes, image dimensions, responsive layout, keyboard access, and console/network errors where available.
6. **Preview** through the isolated Cloudflare Pages preview deployment.
7. **Report** the preview URL, commit, files changed, tests performed, and anything not verified.
8. **Promote** to `main` only after the owner explicitly approves the preview.

No direct edits to production DNS, production domain routing, Workers, D1, or existing R2 objects as part of ordinary visual changes.

## 5. Voice-command contract

Natural-language requests should be converted into explicit, bounded changes. Examples:

- "Make the background slightly darker" → adjust only the relevant CSS colour token.
- "Move Play down a little" → adjust only the Play control position.
- "Keep the image original" → do not modify the image bytes or source path.
- "Show me the mobile version" → inspect or produce a preview; do not publish to production.

If a request could mean either changing the image itself or changing how it is displayed, ask one concise clarification before editing.

## 6. Current implementation observations (2026-12-14)

- The Pages project `alimpiev-preview` is connected to `ugeniusg/Music`, branch `main`.
- The latest inspected Pages deployment completed successfully.
- `index.html` currently references `assets/hero-reference.webp?v=20261214-2`.
- The current Play click handler only updates the accessible status to "Music will be added soon"; it does not play audio yet.
- The project documentation and the current page implementation must be reconciled before claiming the audio control is functional.
- The asset manifest currently lists `assets/hero-reference.png`, while the page references a WebP file. Verify the actual committed object, MIME type, dimensions and SHA-256 before changing this path.
- The asset manifest lists a WAV master and MP3 derivative; confirm exact files and hashes before wiring playback.

## 7. Initial acceptance criteria

A change is ready for owner review only when:

- the approved hero source remains byte-identical;
- the full artwork is visible on narrow mobile and wide desktop viewports without distortion;
- no unintended crop or enlargement occurs;
- the Play control's visual hit area matches its artwork position and is keyboard accessible;
- any audio behaviour is tested with a real committed audio asset;
- the preview deployment is successful and isolated from the production domain;
- the owner can inspect the exact preview before promotion.

## 8. Explicit non-goals for this foundation

This document does not create a new backend, database, CMS, public asset bucket, or production deployment. It defines the governed workflow first. Additional infrastructure should be added only when a concrete requirement cannot be met safely by GitHub, the existing Pages integration, and a controlled asset store.
