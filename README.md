# Dabble — GitHub Pages mini-site

This folder is the public, static GitHub Pages site for the **Dabble** mobile app (hobby-streaks; Android first, iOS later; India, 18+). It holds the landing page plus the legal/compliance pages that Google Play requires: `index.html`, `privacy.html`, `terms.html`, `delete-account.html`, `support.html`, and `waitlist.html` (dark, app-themed combined Android+iOS waitlist; `ios.html` is a redirect to it kept for old links). Plain HTML with inline CSS/JS — no build step, no frameworks.

The waitlist and deletion forms are custom-styled and submit to the existing Google Forms through the `dabble-forms` Cloudflare Worker relay (`../worker-forms/` — real success/failure), falling back to a direct `no-cors` POST to Google if the worker is unreachable. If the Google Form questions change, re-sync the `entry.*` IDs in `waitlist.html`, `delete-account.html`, and the worker.

## How to publish

1. Push this repo (with the `site/` folder) to a **public** GitHub repository.
2. In the repo, go to **Settings → Pages**.
3. Under "Build and deployment", choose **Deploy from a branch**, select your branch (e.g. `main`), and set the folder to **`/site`** (or move these files to the repo root / `/docs` if you prefer). Save.
4. GitHub gives you a `https://<user>.github.io/<repo>/` URL. Your pages are then at `.../index.html`, `.../privacy.html`, `.../delete-account.html`, etc. Links between pages are relative, so they work under any base URL.

## Placeholder tokens — REPLACE BEFORE PUBLISHING

Search-and-replace every one of these across all files before you submit any URL to Google Play:

| Token | Replace with |
| --- | --- |
| `{{SUPPORT_EMAIL}}` | Your support / grievance email address |
| `{{GRIEVANCE_OFFICER_NAME}}` | The named Grievance Officer (a real person) |
| `{{EFFECTIVE_DATE}}` | The policy effective / last-updated date (used in privacy.html and terms.html) |


## Google Play notes

- Use `delete-account.html` as your **Data deletion URL** in the Play Console — it names the app and developer and describes both in-app and web deletion, as Google requires.
- Use `privacy.html` as your **Privacy policy URL**.
