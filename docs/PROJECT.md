# Bl4ze.Reward — project, deployment and recreation guide

This repository is the export of a live Bl4ze.Reward instance: partner content,
categories, settings, analytics history and the deployment scaffolding. It is
meant to be enough to bring the site back up on a new machine without losing
functionality.

## What is in here

| Path | Contents |
| --- | --- |
| `data/*.json` | Every exported entity: partners, categories, Discord servers, system settings, translation overrides, ad placements, announcements, maintenance history, analytics records |
| `sites/<partner>/` | One folder per partner with `info.json`, its logo and its banner |
| `categories/<category>/` | Category records with their icon and banner |
| `discord/<server>/` | Discord server records with their icon |
| `manifest.json` | Export summary: timestamp, record counts, which lists were capped |
| `.env.example` | The environment variable names the project needs — names only, never values |
| `docs/PROJECT.md` | This document |
| `deploy/` (from the platform) | Dockerfile, docker-compose, Vercel and Netlify configs, CI workflow, database migration and seed script |

## The application itself

```
src/
  pages/          Home, Categories, CategoryDetail, SiteDetail, Leaderboards,
                  Trending, Flames, Favorites, Faq, NewlyAddedPartners, HowItWorks, Support,
                  Settings, Profile, PublicProfile, Onboarding, auth pages,
                  Admin, AdminSystem and its sub-panels
  components/
    layout/       header, navigation, global search, notifications, tab bar
    sites/        cards, visit button, ad gate, promo lock, share
    admin/        tables, forms, analyzer, ads, GitHub export, maintenance panels
    admin/analytics/  dashboard tiles, traffic chart, all-partner chart,
                  partner analytics table, category stats, top pages
    maintenance/  lock screen, feature guards, maintenance notices, countdown
    ui/           the design system
  lib/            i18n (10 locales, Arabic RTL), auth, themes, tracking,
                  link status, maintenance, ad gate
  hooks/          data hooks, analytics, maintenance, page tracking

base44/
  entities/       Site, Category, SiteVisit, PageView, SiteLike, SiteFavorite,
                  Referral, Notification, UserOnboarding, Announcement,
                  DiscordServer, AdPlacement, AdSession, ApiKey, ApiLog,
                  AnalyzedWebsite, ErrorLog, SystemCheck, SystemSetting,
                  SystemSnapshot, MaintenanceWindow, MaintenanceEvent,
                  AdminAuditLog, TranslationOverride, Ai*
  functions/      trackVisit, adminAnalytics, checkSiteLinks, maintenanceControl,
                  runHealthChecks, publicApi, publishToGithub, systemBackup,
                  exportAdminData, adSession, getAdPlacements, applyReferral,
                  updateUsername, getPublicProfile, sendBroadcast, …
  shared/         maintenance, adminAudit, systemSnapshots, deployScaffolding,
                  projectExport
```

## Recreate the site

1. Clone this repository.
2. `npm install`
3. `cp .env.example .env` and fill in real values. Secrets live in environment
   variables on the host — they are never in this repository and never in the
   frontend bundle.
4. Import the JSON from `data/` into the database (the platform's import tool, or
   the seed script shipped with the deployment files).
5. `npm run dev` locally, `npm run build` for production.
6. Reconnect the platform's two-way GitHub sync so later changes keep flowing.
7. Check that the routes the visitors use all answer: `/`, `/categories`,
   `/category/:id`, `/site/:slug`, `/leaderboards`, `/trending`, `/flames`,
   `/favorites`, `/faq`, `/new-partners`, `/how-it-works`, `/support`, `/settings`,
   `/profile`, `/u/:id`, `/admin`, `/admin/system`, `/admin/system/maintenance`.

## Redeploy a new version

- **Platform hosting**: publish from the app dashboard; the published URL serves
  the new build.
- **Vercel / Netlify**: import the repository, set the environment variables,
  deploy.
- **Docker**: `docker compose up --build -d` (serves on port 8080).
- **CI**: the included workflow builds the project on every push.

## Environment variables (names only)

`VITE_BASE44_APP_ID`, `BASE44_SERVICE_TOKEN`, `DISCORD_CLIENT_ID`,
`DISCORD_CLIENT_SECRET`, `DISCORD_WEBHOOK_URL`, `SUPABASE_URL`,
`SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`, `ADMIN_EMAIL`.

## Security

- No secret, token, service-role key or webhook URL is exported.
- API keys are exported as their stored hashes; the plaintext key cannot be
  recovered from this repository.
- Administrator-only pages are protected by the administrator check performed in
  the backend functions, not merely by the interface.
