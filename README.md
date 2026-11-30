# Marrow

A novel writing app: multiple stories, rich text, story bible, PDF export and AI feedback.
Static page (`index.html`) plus one serverless function (`api/feedback.js`).

## Deploy
1. Push this folder to a new GitHub repo.
2. In Vercel: Add New > Project > import the repo. Framework preset: Other. No build command.
3. Add the environment variable `ANTHROPIC_API_KEY` (optional: `ANTHROPIC_MODEL`).
4. Deploy. Everything except AI feedback works without the key.

## Install on your phone
Open the deployed https:// address in Chrome (Android) or Safari (iPhone), then use
Install app / Add to Home Screen. It opens full-screen and works offline after the first visit.
(The preview inside claude.ai can't be installed; only the Vercel site can.)

## Local
`npx vercel dev` (needs a `.env.local` with ANTHROPIC_API_KEY for feedback).

## Notes
- Stories are saved in the browser (localStorage), per device. No accounts or cloud sync yet.
- Anyone who can open your site can use the feedback route and spend your API credits.
  Set a spend limit on the key, and consider Vercel Deployment Protection.
