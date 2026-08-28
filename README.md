# Eye Drop Tracker

A simple, mobile-first web app for tracking post-operative eye drop doses. Open it, see today's schedule, tap a checkmark after each dose is given. Works in English and Marathi, with light and dark mode.

## Features

- **Today view** — shows the current treatment day, today's date, and every dose that needs to be given, calculated automatically from the treatment start date
- **One-tap dose tracking** — large checkmark buttons, saved instantly to your browser so ticks survive closing the app or refreshing
- **Date picker** — step back and forth by day, or jump to any date, to log or review doses for a specific day
- **Automatic taper handling** — Pred Forte's dose frequency (4× → 3× → 2× → 1× per day) changes on its own as the days pass, with the current stage highlighted
- **Auto-expiring medications** — each drop stops appearing once its treatment duration ends (e.g. Vigat HS after 14 days)
- **History** — a day-by-day log of what was given, kept permanently, never deleted
- **English / Marathi toggle** — switch the entire interface with one tap
- **Light / dark mode**
- **Editable dose times** — set the usual time for each dose in Settings

## How it works

Everything is computed from a single treatment start date (27 August 2026 = Day 1). No dates are hardcoded beyond that — the app always calculates today's actual treatment day from your device's clock.

| Medication | Frequency | Duration |
|---|---|---|
| Maxmoist | 2×/day | 30 days |
| Pred Forte | Tapered: 4× (days 1–7) → 3× (8–14) → 2× (15–21) → 1× (22–28) | 28 days |
| Vigat HS | 2×/day | 14 days |
| Micronac PF | 4×/day | 45 days |

## Tech

Plain HTML, CSS, and JavaScript — no build step, no dependencies, no server. All data (ticked doses, dose times, language, theme) is stored locally in the browser via `localStorage`, so it stays private to whichever device and browser you use it on.

## Running it

Just open `index.html` in any browser, or visit the live deployment:

- **Live app:** _add your Vercel/GitHub Pages link here_

For daily use on a phone: open the link in Safari or Chrome → **Add to Home Screen**. It'll behave like a standalone app.

## Updating the app

To make changes (e.g. adjust a default dose time), edit `index.html` directly in this repo and commit. If the repo is connected to Vercel, the live link redeploys automatically within about a minute.

## A note on privacy

This repo is public, which means the code (including the patient's name inside `index.html`) is visible to anyone with the link. The tracked dose data itself is never uploaded anywhere — it lives only in the browser's local storage on your device. If you'd prefer the patient's name not appear in a public repository, you can either make the repo private (GitHub's free plan supports private repos) or replace the name with a placeholder in the file.

---

Built for personal use — not a medical device, and not a substitute for your doctor's instructions.
