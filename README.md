# Multi Lighthouse Analyzer

**Run Google Lighthouse against a whole batch of websites at once, then track how their scores change over time.**

[![Platform](https://img.shields.io/badge/platform-Next.js%2016-000000)](https://nextjs.org/)
[![Node](https://img.shields.io/badge/node-20%2B-339933)](https://nodejs.org/)
[![Lighthouse](https://img.shields.io/badge/Lighthouse-13.x-f44b21)](https://developer.chrome.com/docs/lighthouse/)
[![Database](https://img.shields.io/badge/database-SQLite%20%2B%20Prisma-2d3748)](https://www.prisma.io/)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

[![Buy me a coffee](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/ialias)

🇮🇹 [Leggi in italiano](README.it.md)

Multi Lighthouse Analyzer is a self-hosted web application that queues up to ten
URLs at a time and audits every one of them with [Google Lighthouse](https://developer.chrome.com/docs/lighthouse/),
reporting Performance, Accessibility, Best Practices and SEO scores in a single
dashboard. Sites can be put under periodic monitoring so that their scores are
re-measured automatically and plotted as a trend line, with each new report
compared against the previous one.

---

## Contents

- [Features](#features)
- [Tech stack](#tech-stack)
- [Architecture](#architecture)
- [Getting started](#getting-started)
- [Running with Docker](#running-with-docker)
- [API reference](#api-reference)
- [Data model](#data-model)
- [Security](#security)
- [Testing](#testing)
- [Project structure](#project-structure)
- [License](#license)

---

## Features

### Multi-site analysis

- **Batch auditing** — analyze up to 10 URLs in a single request
- **Score dashboard** — Performance, Accessibility, Best Practices and SEO,
  color-coded by status
- **Audit details** — the full Lighthouse audit breakdown per report, not just
  the headline scores
- **Mobile / Desktop** — choose which Lighthouse device profile to run
- **Results table** — sortable, color-coded score badges

### Monitoring & history

- **Per-site monitoring** — toggle periodic re-analysis for any tracked site
- **Flexible scheduling** — every 6 hours, daily, or weekly, powered by
  [`node-cron`](https://www.npmjs.com/package/node-cron)
- **Historical charts** — Recharts line charts showing how each score category
  trends over time
- **Delta tracking** — every new report is compared against the previous one so
  regressions and improvements stand out

---

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 16 (App Router), React 19, Tailwind CSS 4, Recharts |
| Backend | Next.js API Routes, Lighthouse, chrome-launcher |
| Database | SQLite via Prisma ORM |
| Scheduling | node-cron |
| Testing | Jest + ts-jest, Testing Library |

---

## Architecture

```mermaid
graph TD
    UI["Dashboard (React / Next.js)"] -->|POST /api/analyze| API[API Routes]
    API --> Runner["lighthouse-runner.ts"]
    Runner -->|launches| Chrome["chrome-launcher + Chromium"]
    Chrome --> Runner
    Runner --> DB[(SQLite via Prisma)]
    Cron["monitor.ts (node-cron)"] -->|scheduled re-analysis| Runner
    UI -->|GET /api/sites, /api/site/:id/reports| DB
```

- `lib/lighthouse-runner.ts` runs Lighthouse against a URL through a headless
  Chrome instance launched with `chrome-launcher`, with a concurrency cap so at
  most **3** Chrome instances run at once.
- `lib/monitor.ts` drives the `node-cron` scheduler that re-runs the analysis
  for any site with monitoring enabled, on the configured frequency.
- `lib/url-utils.ts` validates and normalizes every submitted URL before it is
  ever handed to Chrome (see [Security](#security)).
- `lib/prisma.ts` exposes a singleton Prisma client shared by the API routes.

---

## Getting started

### Prerequisites

- **Node.js 20+**
- A **Chromium/Chrome** browser available on `PATH` (or pointed to via
  `CHROME_PATH`), since Lighthouse drives it through `chrome-launcher`

### Installation

```bash
npm install
```

`postinstall` automatically runs `prisma generate`.

### Database setup

The project uses SQLite through Prisma. Create the local database and apply
migrations with:

```bash
npx prisma migrate dev
```

Useful companions during development:

```bash
npx prisma studio       # visual browser for the local database
npm run db:push         # push the schema without creating a migration
```

### Development

```bash
npm run dev
```

The app starts on `http://localhost:3000`.

### Production build

```bash
npm run build   # runs `prisma generate` then `next build`
npm start
```

---

## Running with Docker

A `Dockerfile` is provided that bundles a headless Chromium alongside the app:

```bash
docker build -t multilighthouse .
docker run -p 3000:3000 multilighthouse
```

The container installs Chromium and its runtime libraries, sets
`CHROME_PATH=/usr/bin/chromium`, generates the Prisma client, builds the Next.js
app, and on startup runs `prisma migrate deploy` before starting the server. The
database defaults to a SQLite file at `./prisma/dev.db` inside the container —
mount a volume over `/app/prisma` if the data needs to survive container
restarts.

---

## API reference

### `POST /api/analyze`

Analyze one or more URLs with Lighthouse.

```json
{
  "urls": ["https://example.com", "https://google.com"],
  "device": "mobile"
}
```

`device` is either `"mobile"` or `"desktop"`. Up to 10 URLs per request.

### `GET /api/sites`

List every tracked site along with its latest report.

### `GET /api/site/:id/reports`

Return the historical reports recorded for a given site, used to render the
trend charts.

### `POST /api/site/:id/monitor`

Enable or disable periodic monitoring for a site.

```json
{
  "enabled": true,
  "frequency": "24h"
}
```

`frequency` accepts `"6h"`, `"24h"` or `"7d"`.

### `GET /api/report/:id`

Return the full details of a single report, including the raw Lighthouse JSON.

---

## Data model

The Prisma schema (`prisma/schema.prisma`) defines two models on SQLite:

```prisma
model Site {
  id                  String   @id @default(cuid())
  url                 String   @unique
  createdAt           DateTime @default(now())
  monitoringEnabled   Boolean  @default(false)
  monitoringFrequency String   @default("24h") // "6h" | "24h" | "7d"
  reports             Report[]
}

model Report {
  id            String   @id @default(cuid())
  siteId        String
  performance   Float
  accessibility Float
  bestPractices Float
  seo           Float
  device        String   @default("mobile") // "mobile" | "desktop"
  rawJson       String   // Full Lighthouse JSON
  createdAt     DateTime @default(now())
  site          Site     @relation(fields: [siteId], references: [id], onDelete: Cascade)
}
```

Each `Report` stores the complete raw Lighthouse JSON payload as well as the
four headline scores, so historical audits remain fully inspectable even after
the summary is rendered.

---

## Security

Because the app fetches and renders arbitrary user-submitted URLs through a
real browser, several protections are built into `lib/url-utils.ts` and the API
layer:

- **SSRF protection** — requests to `localhost`, private/internal IP ranges,
  and other internal hostnames are rejected before Lighthouse ever launches
- **Input sanitization** — every submitted URL is validated and normalized
- **Rate limiting** — in-memory limiting via `express-rate-limit`, capped at
  5 requests per minute
- **Concurrency control** — at most 3 Chrome instances run in parallel,
  bounding CPU and memory usage on the host

---

## Testing

```bash
npm test          # run the Jest suite once
npm run test:watch  # re-run on change
```

Tests live under `__tests__/` and run through Jest with `ts-jest` and
`jest-environment-jsdom` for component tests.

---

## Project structure

```
src/
├── app/
│   ├── api/
│   │   ├── analyze/          # Multi-site analysis endpoint
│   │   ├── report/[id]/      # Single report details
│   │   ├── site/[id]/
│   │   │   ├── monitor/      # Monitoring toggle
│   │   │   └── reports/      # Site report history
│   │   └── sites/            # List all sites
│   ├── site/[id]/            # Site detail page
│   ├── layout.tsx
│   └── page.tsx              # Dashboard
├── components/
│   ├── HistoryChart.tsx      # Line chart for trends
│   ├── ScoreBadge.tsx        # Color-coded score badges
│   └── ScoreCircle.tsx       # Circular score gauges
└── lib/
    ├── lighthouse-runner.ts  # Lighthouse with concurrency control
    ├── monitor.ts            # Cron-based monitoring scheduler
    ├── prisma.ts             # Database client singleton
    └── url-utils.ts          # URL validation & SSRF protection
```

---

## License

[MIT](LICENSE) © 2026 Antonio
