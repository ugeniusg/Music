# Cloudflare delivery boundary

## Intended route
GitHub `ugeniusg/Music` → isolated Cloudflare Pages preview → QA → owner review → separately approved production-domain migration.

## Current state
The Cloudflare connection was previously inspected as Read-only. No Pages Git integration, deployment or working preview URL has been verified. The earlier `alimpiev-preview.pages.dev` project was empty and must not be represented as a deployed website.

## Isolation rules
- Do not bind `alimpiev.com` to the preview project.
- Do not change DNS, the existing `gravityflow` Worker, other Workers, D1 databases or R2 buckets.
- Do not delete or repurpose existing resources.
- Use a dedicated preview Pages project and explicit authorization with Pages write access before configuring deployment.
- Production cutover requires a separate plan, backup/rollback procedure, verification and explicit owner approval.
