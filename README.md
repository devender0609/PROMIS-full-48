# PROMIS Health Snapshot (Adaptive Short Form) — Deployable Bundle

## What this is
Static, self-contained app: 14 core items → up to 16 with SR routing. Scores are crosswalked to PROMIS using the calibrated `assets/crosswalk.json`.

## Files
- `survey.html` — survey UI, randomized items, adaptive SR router, progress ring.
- `results.html` — PROMIS T-scores, MCID band, trends over time (hover dots).
- `assets/crosswalk.json` — calibrated crosswalk (update this to improve accuracy).
- `index.html` — redirect to `/survey.html` so root URL works.
- `vercel.json` — rewrites for Vercel static hosting.

## Local usage
Just open `survey.html` in a modern browser. (For best results, host via a simple HTTP server to avoid CORS on `assets/crosswalk.json`.)

## Quick deploy (Vercel)
1. Push this folder as a GitHub repo.
2. In Vercel: New Project → Import repo.
   - Framework: “Other”
   - Build Command: *(leave blank)*
   - Output Directory: `./`
3. Visit your URL (root will redirect to `/survey.html`).

## Updating accuracy
Replace `assets/crosswalk.json` with a newly calibrated file (from your paired CSV). No code changes needed.
