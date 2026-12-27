<div align="center">

<img src="https://raw.githubusercontent.com/adllmrrc/adllmrrc/main/assets/brand/fitopro.jpg" width="100%" alt="FitoPro — Local-first fitness tracker with Supabase sync"/>

# FitoPro

**An installable fitness tracker with workout planning, session logging, progress views, and optional Supabase synchronization.**

[![Live Demo](https://img.shields.io/badge/🌐_Live_Demo-fitopro.vercel.app-5eead4?style=for-the-badge&logo=vercel)](https://fitopro.vercel.app/)
[![PWA Ready](https://img.shields.io/badge/PWA-Installable-080c19?style=for-the-badge&logo=pwa&logoColor=5eead4)](https://fitopro.vercel.app/)
[![Supabase](https://img.shields.io/badge/Supabase-Auth_%2B_DB_%2B_Realtime-3ECF8E?style=for-the-badge&logo=supabase)](https://supabase.com/)

[Overview](#-overview) · [Screenshots](#-screenshots) · [Quick start](#-quick-start) · [Testing checklist](#-testing-checklist)

</div>

---

## 🎯 Overview

FitoPro is a **Progressive Web App** built for serious athletes who want complete control over their training data. No forced accounts, no cloud dependency — your workouts live on your device first, with optional Supabase synchronization across devices when you choose.

### Why FitoPro?

- **🏠 Local-First** — Works fully offline; data stored in IndexedDB
- **☁️ Optional Sync** — Supabase auth + database + realtime when you sign in
- **📱 Installable PWA** — Add to home screen, native feel, background sync
- **🔒 Privacy by Design** — No analytics, no tracking, your data = your data
- **Lightweight frontend** — Vanilla JS with a bundled Supabase client

---

## ✨ Features

### 🏋️ Workout Builder
- **Custom Builder** — Create programs from scratch: choose vibe, add exercises, tune work/rest blocks
- **Starter Packs** — Load proven templates (PPL, Upper/Lower, Full Body) and customize
- **Exercise Library** — Search by movement pattern, equipment, or muscle group
- **Set/Rep/Weight Prescription** — Full control over volume and intensity

### ⏱️ Live Session Timer
- **Smart Timer** — Auto-rest countdowns, set tracking, exercise progression
- **Heart Rate Zones** — Live BPM monitoring with zone visualization (simulated or CSV import)
- **Session Logging** — One-tap set logging with weight, reps, RPE, notes
- **Progress Tracking** — Real-time session progress bar, time elapsed, sets remaining

### 📊 Analytics & Progress
- **Weekly Activity** — Sessions, volume, calories, streak tracking
- **Personal Records** — Automatic PR detection per exercise (weight, reps, volume)
- **Workout History** — Filterable, searchable session log with export
- **Body Metrics** — Weight, measurements, progress photos (local storage)

### 👤 Profile & Goals
- **Custom Goals** — Weekly frequency, body composition, strength targets
- **Experience Levels** — Beginner → Elite progression with XP system
- **Equipment Preferences** — Tailors starter packs and exercise suggestions
- **Avatar & Bio** — Personalize your space

### 🔄 Cloud Sync (Optional)
- **Supabase Auth** — Email/password + OAuth (Google)
- **Realtime Sync** — Instant updates across devices
- **Conflict Resolution** — Last-write-wins with local backup
- **Guest Mode** — Full functionality without account

---

## 🖥️ Screenshots

<div align="center">

| Home / Dashboard | Workout Builder | Live Session |
|:---:|:---:|:---:|
| ![Home dashboard](assets/screenshots/fitopro-home.webp) | ![Workout builder](assets/screenshots/fitopro-workout-builder.webp) | ![Live session timer](assets/screenshots/fitopro-live-session.webp) |

| Workout Picker | Progress Analytics | Profile (Guest Mode) |
|:---:|:---:|:---:|
| ![Workout picker](assets/screenshots/fitopro-workout-picker.webp) | ![Progress analytics](assets/screenshots/fitopro-progress.webp) | ![Guest profile](assets/screenshots/fitopro-profile.webp) |

*Real application screenshots captured from [fitopro.vercel.app](https://fitopro.vercel.app/) in guest mode.*

</div>

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| **Core** | Vanilla JavaScript (ES Modules) |
| **Styling** | CSS Variables, CSS Grid, Flexbox, Fluid Typography |
| **PWA** | Service Worker (Workbox-style), Web App Manifest, Install Prompt |
| **Storage** | IndexedDB (idb) + localStorage fallback |
| **Backend** | Supabase (PostgreSQL, Auth, Realtime, Storage) |
| **Charts** | Custom SVG/Canvas (no charting lib) |
| **Deploy** | Vercel (static) + Supabase (backend) |
| **Icons** | Lucide (inline SVG) + custom |

---

## 📁 Project Structure

```
Fitopro/
├── index.html              # App shell + all modals (auth, builder, timer, HR, profile)
├── manifest.webmanifest    # PWA manifest
├── sw.js                   # Service worker (offline, cache, background sync)
├── vercel.json             # Vercel deployment config
├── css/
│   └── styles.css          # Complete styling (CSS variables, responsive)
├── js/
│   ├── app/
│   │   ├── App.js          # Primary app wiring (auth, workouts, timer, stats, HR, sync)
│   │   ├── appData.js      # Default workouts, exercises, starter packs
│   │   ├── appStats.js     # Stats computations (PRs, volume, streaks)
│   │   └── appUi.js        # Modal, toast, nav, form helpers
│   └── core/
│       ├── authPages.js    # Auth UI (login, register, password reset)
│       ├── cache.js        # IndexedDB wrapper (idb)
│       ├── config.js       # Public config (Supabase URL/key)
│       ├── dataLoader.js   # Initial data seeding
│       ├── dataService.js  # CRUD for workouts, exercises, sessions
│       ├── pwa.js          # Install prompt, update notification
│       ├── state.js        # Reactive local state + persistence
│       ├── supabaseClient.js # Supabase client init
│       └── sync.js         # Offline queue + background sync
├── auth/
│   ├── confirm/            # Email confirmation page
│   └── reset-password/     # Password reset page
├── assets/
│   ├── icons/              # PWA icons (72-512px, maskable)
│   └── screenshots/        # App screenshots for documentation
├── vendor/supabase.js      # Bundled Supabase JS client (offline-capable)
└── supabase/
    └── schema.sql          # Database schema (tables, RLS, functions)
```

---

## 🚀 Quick Start

### Prerequisites
- Node.js 18+ (for local dev server)
- Supabase account (optional, for cloud sync)

### Local Development

```bash
# Clone
git clone https://github.com/adllmrrc/Fitopro.git
cd Fitopro

# Serve locally (any static server)
python -m http.server 8080
# Open http://localhost:8080
```

### Supabase Setup (Optional)

1. Create project at [supabase.com](https://supabase.com)
2. Run `supabase/schema.sql` in SQL Editor
3. Enable Email auth + Google OAuth in Authentication → Providers
4. Copy **Project URL** and **Anon Key** to `js/core/config.js`:

```js
// js/core/config.js
export const SUPABASE_URL = 'https://your-project.supabase.co'
export const SUPABASE_ANON_KEY = 'your-anon-key'
```

5. For deployment, configure the public project URL and client key in the application configuration. Never include a service-role key or private credentials in client-side code.

### PWA Testing

```bash
# Must serve over HTTPS for PWA features
# Use Vercel preview deployments or:
npx serve --ssl-cert localhost.pem --ssl-key localhost-key.pem
```

---

## 📱 PWA Features

| Feature | Implementation |
|---------|----------------|
| **Install Prompt** | Custom `beforeinstallprompt` handler with dismissible banner |
| **Offline Support** | Service worker caches app shell + assets; IndexedDB for data |
| **Background Sync** | Queued mutations sync when connection restored |
| **Update Notification** | `controllerchange` detection → toast with refresh button |
| **Icons** | 72, 96, 128, 144, 152, 192, 384, 512px + maskable |
| **Shortcuts** | App shortcuts: New Workout, Timer, Stats |

---

## 🔐 Privacy & Security

- **No Analytics** — Zero tracking, no Google Analytics, no Mixpanel
- **Local-First** — All data in IndexedDB until you explicitly enable sync
- **Supabase RLS** — Row Level Security policies on all tables
- **No Third-Party Scripts** — All code self-hosted
- **CSP Ready** — Content Security Policy compatible

---

## 🧪 Testing Checklist

- [ ] Fresh install (no data) → onboarding → create workout → log session
- [ ] Guest mode full flow (no auth)
- [ ] Sign up → email confirm → sync → sign in on second device
- [ ] Offline: create workout, log sets → reconnect → verify sync
- [ ] PWA install prompt appears → install → standalone launch
- [ ] Update notification appears after deploy → refresh works
- [ ] CSV HR import → session replay → zone analysis
- [ ] PR detection: new max weight/reps/volume flags correctly

---

## 📄 License

No license file is currently included in this repository; public visibility alone does not grant permission to reuse the code.

---

<div align="center">

**Built by [Chahine Dahabi](https://github.com/adllmrrc)**

[🌐 Live Demo](https://fitopro.vercel.app/) · [📦 Repository](https://github.com/adllmrrc/Fitopro) · [🐛 Issues](https://github.com/adllmrrc/Fitopro/issues) · [Portfolio](https://portfolio-dahabi.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/chahine-dahabi-7a86431b0/)

</div>