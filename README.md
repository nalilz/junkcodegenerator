# JunkForge — Vercel deployment package

This is a static website. It has no backend, API routes, database, build step, or npm dependencies. All code generation runs in the visitor's browser.

## Deploy with Vercel (no CLI)
1. Extract this ZIP.
2. In Vercel, choose **Add New → Project** and import a Git repository containing these files, or use Vercel's supported CLI deployment flow.
3. Set **Framework Preset** to **Other**.
4. Leave **Build Command** and **Output Directory** empty (the site is at the project root).
5. Deploy.

## Deploy with Vercel CLI
From this extracted folder:

```bash
npm i -g vercel
vercel
```

Follow the prompts. For production deployment:

```bash
vercel --prod
```

## Local preview
You can open `index.html` directly, or run:

```bash
py -m http.server 8000
```

Then visit http://127.0.0.1:8000.

## Notes
- `index.html` is the complete app.
- `vercel.json` supplies minimal static-site URL settings.
- `favicon.svg` prevents a missing-favicon request.
- `/health` is intentionally not an API route; this is a static frontend and does not need a health endpoint.
- Every generation happens client-side. No generated code is uploaded to a server.
