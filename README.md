# Le Petit Journal — Collège Ibn Al Abbar

Static React + Vite application configured for Vercel.

## Local development

```bash
npm install
npm run dev
```

## Production build

```bash
npm run build
npm run preview
```

The production site is generated in `dist/`. Vercel uses the same `npm run build`
command and publishes `dist/` as a static site. The SPA rewrite in `vercel.json`
keeps client-side routes working on direct visits and refreshes.

## Vercel deployment

1. Import the repository into Vercel.
2. Keep the project root at the repository root.
3. Use the Vite framework preset (detected automatically).
4. Confirm the build command is `npm run build`.
5. Confirm the output directory is `dist`.
6. Deploy a Preview first, inspect the build output, then promote/deploy to Production.

No server process or environment variable is required by the current application.
Do not add `GEMINI_API_KEY` to the frontend: browser-exposed variables are not secrets.
