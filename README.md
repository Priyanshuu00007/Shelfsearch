# Open Library – Next.js App

A modern discovery layer that helps users find free books from trusted third‑party sources. We do not host files; we link to verified open resources.

## Tech Stack

- Next.js 15 (App Router, TypeScript)
- Tailwind CSS (via CDN for inline config; can be migrated to local config)

## Project Structure

- `nextjs-app/`
  - `app/`
    - `layout.tsx` – global `<head>` + fonts, Tailwind CDN config, metadata
    - `page.tsx` – landing page, hero search, client‑side behavior
    - `globals.css` – global CSS (animations and fixed social styles)
  - `public/` – static assets
  - `next.config.ts` – Next.js config (remote image domains)

## Requirements

- Node.js LTS (v18+ recommended)

## Getting Started

1) Install dependencies

```powershell
cd "nextjs-app"
npm install
```

2) Run the dev server

```powershell
npm run dev
# http://localhost:3000
```

3) Build and start production

```powershell
npm run build
npm run start
```

## Tailwind CSS

Currently loaded via CDN in `app/layout.tsx` with an inline `tailwind.config` (to preserve the original prototype’s theme and `important: '#webcrumbs'`). If you prefer a local config:

- Add `tailwind.config.ts`, move the inline theme there, import Tailwind directives in `app/globals.css`, and remove the CDN `<script>` from `layout.tsx`.

## Notes

- We do not host files. All links point to trusted third‑party sources (Project Gutenberg, Open Library, Internet Archive, etc.).
- External images are allowed via `next.config.ts` (`covers.openlibrary.org`, `archive.org`, `www.gutenberg.org`).

## Deploy

- Vercel (recommended): import `nextjs-app` and deploy.
- Any Node host: run `npm run build` then `npm run start`.
