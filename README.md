<div align="center">

<sub>ADLLMRRC / FITNESS / LOCAL-FIRST</sub>

# FitoPro

**Track workouts, monitor progress and sync fitness data.**

`HTML · CSS · JavaScript · Supabase`

</div>

---

FitoPro is a static fitness tracker app built with plain HTML, CSS, and browser-side JavaScript. It supports local-first usage, Supabase authentication, cloud sync for user data, workout logging, stats, and profile management.

## Project structure

- `index.html`: main app shell
- `css/styles.css`: UI styling
- `js/app/App.js`: primary feature wiring and app flow
- `js/app/appUi.js`: shared modal, toast, loading, and navigation helpers
- `js/app/appData.js`: default workouts and static exercise data
- `js/app/appStats.js`: computed stats helpers
- `js/core/config.js`: client-safe public app configuration
- `js/core/state.js`: local app state and persistence helpers
- `js/core/supabaseClient.js`: Supabase client bootstrap
- `js/core/sync.js`: offline queue syncing
- `js/core/dataLoader.js`: cloud-to-local loading helpers
- `js/core/dataService.js`: local/cloud mutation helpers
- `vendor/supabase.js`: local copy of Supabase browser client
- `supabase/schema.sql`: clean install schema for Supabase

## Local usage

This app is designed to run as a static site.

Options:

1. Open `index.html` directly from disk.
2. Serve the folder with any static server.
3. Deploy to Vercel or GitHub Pages.

## iPhone install

1. Deploy the app to an `https://` URL.
2. Open it in Safari on iPhone.
3. Tap `Share`.
4. Tap `Add to Home Screen`.
5. Enable `Open as Web App` if iOS shows that option.

Notes:

- Service workers and full install behavior work on `https://` or `localhost`, not `file://`.
- Once installed, the app can reopen from the Home Screen and reuse cached static assets offline.

## Supabase setup

1. Create a Supabase project.
2. Open SQL Editor.
3. Run `supabase/schema.sql`.
4. Update `js/core/config.js` with your project URL and public anon key.

Important:

- Only public anon keys belong in `js/core/config.js`.
- Never commit a service role key to the repo.

## Deployment

### Vercel

1. Import the GitHub repo into Vercel.
2. Set the framework preset to `Other`.
3. Deploy as a static site.

The included `vercel.json` keeps deployment minimal and static-host friendly.

### GitHub Pages

1. Push the repo to GitHub.
2. Enable Pages for the branch you want to publish.
3. Use the repository root as the published folder.

The included `.nojekyll` file helps GitHub Pages treat the repo as a plain static site.

## Notes

- The app currently uses browser-global scripts for compatibility with `file://`.
- `App.js` has been cleaned up, and common data, UI, and stats concerns have been extracted.
- Further refactoring can continue by splitting timer, workout-flow, and profile logic into dedicated files.
- PWA files now include `manifest.webmanifest`, `sw.js`, and install icons under `assets/icons/`.
