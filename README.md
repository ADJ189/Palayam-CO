# Palayam — Astro

A complete Astro rebuild of the original Palayam HTML site.

## Pages

- `/` — Palayam Fun Centre
- `/experience/` — Experience
- `/pay/` — Palayam Pay
- `/fibre/` — Palayam Fibre

## Run with Bun

```powershell
cd "PATH\TO\Palayam-Astro"
bun install
bun run dev
```

Then open the local URL Astro prints (normally `http://localhost:4321/`).

## Production build

```powershell
bun run build
bun run preview
```

The original visual system, animations, Tailwind utility classes, Lucide icons, remote Unsplash images, and page-specific styles are retained, while the project structure is now Astro-based and all internal `.html` links are converted to Astro routes.
