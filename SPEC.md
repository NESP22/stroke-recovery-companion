# SPEC: stroke-recovery-companion

Status: **UNKNOWN**. No deploy config, scheduled task, or Uptime Kuma monitor in the repo proves a live host. README says Cloudflare Pages, but that is not proven, so live status is unknown.

## What it does
A local-first, privacy-first PWA for stroke recovery support: short daily sessions across orientation, memory, attention, problem-solving, language, visual scanning, routines, mood/fatigue, and caregiver support. It is an adjunct to clinician-directed rehabilitation, never a replacement.
- App and module wiring: [`src/App.tsx`](src/App.tsx), [`src/modules/Dashboard.tsx`](src/modules/Dashboard.tsx)
- Evidence trail: [`docs/EVIDENCE.md`](docs/EVIDENCE.md), [`docs/RESEARCH_METHOD.md`](docs/RESEARCH_METHOD.md)

## Who relies on it
Intended users are people recovering from a stroke and their caregivers, on their own device. Unknown from the repo whether anyone relies on a live deployment; no user list or runtime analytics exist.

## Who maintains it
Unknown from the repo: no `CLAUDE.md` or maintainer guide. Development and release commands are defined in [`package.json`](package.json) and CI in [`.github/workflows/ci.yml`](.github/workflows/ci.yml).

## What starts it
A user opens the installed PWA or web app in a browser; there are no THEBOSS tasks, cron schedules, or deploy workflows in the repo. The only automation is GitHub Actions CI on push to `main` or pull requests: [`.github/workflows/ci.yml`](.github/workflows/ci.yml).

## What it reads
Only data the user enters or selects in the browser; no external data sources, no server-side datastore, and no telemetry.
- Local storage helpers: [`src/lib/storage.ts`](src/lib/storage.ts), [`src/hooks/useStored.ts`](src/hooks/useStored.ts)
- Onboarding/profile and baseline inputs: [`src/modules/Onboarding.tsx`](src/modules/Onboarding.tsx), [`src/modules/Baseline.tsx`](src/modules/Baseline.tsx)
- No PHI by design: [`PRIVACY.md`](PRIVACY.md), [`scripts/check-phi.mjs`](scripts/check-phi.mjs)

## What it produces
- On-device records in IndexedDB/localStorage, kept in the browser only: [`src/lib/storage.ts`](src/lib/storage.ts)
  - Baseline results: [`src/lib/baselineScoring.ts`](src/lib/baselineScoring.ts)
  - Practice session history: [`src/lib/functionalPractice.ts`](src/lib/functionalPractice.ts), [`src/modules/Session.tsx`](src/modules/Session.tsx)
  - Outcomes and personalization: [`src/lib/outcomeStorage.ts`](src/lib/outcomeStorage.ts), [`src/lib/personalizationStorage.ts`](src/lib/personalizationStorage.ts)
- A static PWA build from `npm run build` ([`package.json`](package.json)).
- CI artifacts on failure (Playwright report) via [`.github/workflows/ci.yml`](.github/workflows/ci.yml).

## What depends on it
Nothing automated. It has no backend or API consumers. If it stopped, a user would lose their local companion (unless a cached PWA version is installed). CI checks depend on the repo content only.

## How to know the main job worked
Main verifiable job is the CI suite: lint, typecheck, unit tests, PHI scan, production build, dependency audit, and iPhone/iPad WebKit plus offline Chromium e2e all pass on `main` ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)). No Uptime Kuma monitor in the provided list belongs to this repo.

## Limits and open gaps
- Not a medical device and not a validated clinical assessment; see [`docs/OUTCOME_MEASUREMENT.md`](docs/OUTCOME_MEASUREMENT.md) and [`PRIVACY.md`](PRIVACY.md).
- No backend, telemetry, or server by design; no central uptime or user monitoring.
- Deployment host is unproven in the repo; README claims Cloudflare Pages, but no `wrangler`/Pages config or monitor proves it live. **Treat live status as unknown.**
- Apple-first MVP documented limits: no Web Push, no native App Store distribution in v0.1; see [`docs/APPLE_PLATFORM.md`](docs/APPLE_PLATFORM.md).
- No scheduled task or deploy workflow; CI is not a deployment.

Diagram: [`docs/system.mmd`](docs/system.mmd).
