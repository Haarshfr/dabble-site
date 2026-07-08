# Dabble — GitHub Pages mini-site

This folder is the public, static GitHub Pages site for the **Dabble** mobile app (hobby-streaks; Android first, iOS later; India, 18+). It holds the landing page plus the legal/compliance pages that Google Play requires: `index.html`, `privacy.html`, `terms.html`, `delete-account.html`, `support.html`, and `ios.html`. It is plain HTML with inline CSS — no build step, no frameworks, no JavaScript dependencies.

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
| `{{WAITLIST_FORM_URL}}` | The Google Form embed URL for the iOS waitlist |
| `{{DELETION_FORM_URL}}` | The Google Form embed URL for account-deletion requests |
| `{{EFFECTIVE_DATE}}` | The policy effective / last-updated date (used in privacy.html and terms.html) |

For the Google Form iframe embeds, use the form's **embed URL** (the `.../viewform?embedded=true` variant), otherwise the iframe may not render.

## Google Play notes

- Use `delete-account.html` as your **Data deletion URL** in the Play Console — it names the app and developer and describes both in-app and web deletion, as Google requires.
- Use `privacy.html` as your **Privacy policy URL**.
