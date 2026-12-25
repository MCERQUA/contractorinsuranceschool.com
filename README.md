# contractorinsuranceschool.com

Contractor Insurance School — plain-English contractor insurance education and
quotes (general liability, workers' comp, commercial auto, umbrella, surety
bonds, tools & equipment). A division of Contractors Choice Agency.

## Package manager / lockfiles

This repo intentionally carries **two lockfiles**: `package-lock.json` (npm)
and `pnpm-lock.yaml` (pnpm). **Only `pnpm-lock.yaml` counts** — the build runs
`pnpm run build` (see `netlify.toml`). Neither file should be deleted; treat
`pnpm-lock.yaml` as the source of truth when changing dependencies.

## Stack

- Next.js (App Router), TypeScript, Tailwind CSS, framer-motion
- Forms POST to the tenant leads webhook (`site=contractorinsuranceschool.com`)
- Build notes and research live under `ai/`; the image-generation script under
  `scripts/` — neither is served publicly (only `public/` ships)

## Build

```bash
pnpm install
pnpm run build
```
