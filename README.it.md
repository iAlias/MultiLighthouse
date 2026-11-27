# Multi Lighthouse Analyzer

**Esegui Google Lighthouse su un intero gruppo di siti web contemporaneamente, poi tieni traccia di come cambiano i punteggi nel tempo.**

[![Piattaforma](https://img.shields.io/badge/piattaforma-Next.js%2016-000000)](https://nextjs.org/)
[![Node](https://img.shields.io/badge/node-20%2B-339933)](https://nodejs.org/)
[![Lighthouse](https://img.shields.io/badge/Lighthouse-13.x-f44b21)](https://developer.chrome.com/docs/lighthouse/)
[![Database](https://img.shields.io/badge/database-SQLite%20%2B%20Prisma-2d3748)](https://www.prisma.io/)
[![Licenza](https://img.shields.io/badge/licenza-MIT-green)](LICENSE)

[![Offrimi un caffè](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/ialias)

🇬🇧 [Read in English](README.md)

Multi Lighthouse Analyzer è un'applicazione web self-hosted che mette in coda
fino a dieci URL alla volta e li analizza tutti con [Google Lighthouse](https://developer.chrome.com/docs/lighthouse/),
riportando i punteggi di Performance, Accessibilità, Best Practices e SEO in
un'unica dashboard. I siti possono essere messi sotto monitoraggio periodico
in modo che i punteggi vengano ricalcolati automaticamente e rappresentati
come linea di tendenza, con ogni nuovo report confrontato con il precedente.

---

## Indice

- [Funzionalità](#funzionalità)
- [Stack tecnologico](#stack-tecnologico)
- [Architettura](#architettura)
- [Per iniziare](#per-iniziare)
- [Esecuzione con Docker](#esecuzione-con-docker)
- [Riferimento API](#riferimento-api)
- [Modello dati](#modello-dati)
- [Sicurezza](#sicurezza)
- [Test](#test)
- [Struttura del progetto](#struttura-del-progetto)
- [Licenza](#licenza)

---

## Funzionalità

### Analisi multi-sito

- **Analisi in batch** — analizza fino a 10 URL in un'unica richiesta
- **Dashboard punteggi** — Performance, Accessibilità, Best Practices e SEO,
  con codice colore in base allo stato
- **Dettagli dell'audit** — il dettaglio completo dell'audit Lighthouse per
  ogni report, non solo i punteggi principali
- **Mobile / Desktop** — scegli quale profilo dispositivo Lighthouse usare
- **Tabella risultati** — badge dei punteggi ordinabili e con codice colore

### Monitoraggio e storico

- **Monitoraggio per sito** — attiva/disattiva la ri-analisi periodica per
  ogni sito tracciato
- **Pianificazione flessibile** — ogni 6 ore, giornaliera o settimanale,
  tramite [`node-cron`](https://www.npmjs.com/package/node-cron)
- **Grafici storici** — grafici a linee Recharts che mostrano l'andamento di
  ogni categoria di punteggio nel tempo
- **Tracciamento delle variazioni** — ogni nuovo report viene confrontato con
  il precedente, in modo da far risaltare regressioni e miglioramenti

---

## Stack tecnologico

| Livello | Tecnologia |
|---|---|
| Frontend | Next.js 16 (App Router), React 19, Tailwind CSS 4, Recharts |
| Backend | Next.js API Routes, Lighthouse, chrome-launcher |
| Database | SQLite tramite Prisma ORM |
| Pianificazione | node-cron |
| Test | Jest + ts-jest, Testing Library |

---

## Architettura

```mermaid
graph TD
    UI["Dashboard (React / Next.js)"] -->|POST /api/analyze| API[API Routes]
    API --> Runner["lighthouse-runner.ts"]
    Runner -->|avvia| Chrome["chrome-launcher + Chromium"]
    Chrome --> Runner
    Runner --> DB[(SQLite via Prisma)]
    Cron["monitor.ts (node-cron)"] -->|ri-analisi pianificata| Runner
    UI -->|GET /api/sites, /api/site/:id/reports| DB
```

- `lib/lighthouse-runner.ts` esegue Lighthouse su un URL tramite un'istanza
  Chrome headless avviata con `chrome-launcher`, con un limite di concorrenza
  che consente al massimo **3** istanze Chrome contemporanee.
- `lib/monitor.ts` guida lo scheduler `node-cron` che riesegue l'analisi per
  ogni sito con il monitoraggio attivo, secondo la frequenza configurata.
- `lib/url-utils.ts` valida e normalizza ogni URL inviato prima che venga mai
  passato a Chrome (vedi [Sicurezza](#sicurezza)).
- `lib/prisma.ts` espone un client Prisma singleton condiviso dalle route API.

---

## Per iniziare

### Prerequisiti

- **Node.js 20+**
- Un browser **Chromium/Chrome** disponibile nel `PATH` (o indicato tramite
  `CHROME_PATH`), dato che Lighthouse lo guida tramite `chrome-launcher`

### Installazione

```bash
npm install
```

`postinstall` esegue automaticamente `prisma generate`.

### Configurazione del database

Il progetto usa SQLite tramite Prisma. Crea il database locale e applica le
migrazioni con:

```bash
npx prisma migrate dev
```

Comandi utili durante lo sviluppo:

```bash
npx prisma studio       # interfaccia visuale per il database locale
npm run db:push         # applica lo schema senza creare una migrazione
```

### Sviluppo

```bash
npm run dev
```

L'app parte su `http://localhost:3000`.

### Build di produzione

```bash
npm run build   # esegue `prisma generate` poi `next build`
npm start
```

---

## Esecuzione con Docker

È incluso un `Dockerfile` che include anche un Chromium headless:

```bash
docker build -t multilighthouse .
docker run -p 3000:3000 multilighthouse
```

Il container installa Chromium e le sue librerie di runtime, imposta
`CHROME_PATH=/usr/bin/chromium`, genera il client Prisma, compila l'app
Next.js e all'avvio esegue `prisma migrate deploy` prima di avviare il
server. Il database è per default un file SQLite in `./prisma/dev.db`
dentro il container — monta un volume su `/app/prisma` se i dati devono
sopravvivere ai riavvii del container.

---

## Riferimento API

### `POST /api/analyze`

Analizza uno o più URL con Lighthouse.

```json
{
  "urls": ["https://example.com", "https://google.com"],
  "device": "mobile"
}
```

`device` vale `"mobile"` oppure `"desktop"`. Fino a 10 URL per richiesta.

### `GET /api/sites`

Elenca tutti i siti tracciati insieme al loro ultimo report.

### `GET /api/site/:id/reports`

Restituisce i report storici registrati per un dato sito, usati per
disegnare i grafici di tendenza.

### `POST /api/site/:id/monitor`

Attiva o disattiva il monitoraggio periodico per un sito.

```json
{
  "enabled": true,
  "frequency": "24h"
}
```

`frequency` accetta `"6h"`, `"24h"` oppure `"7d"`.

### `GET /api/report/:id`

Restituisce i dettagli completi di un singolo report, incluso il JSON
grezzo di Lighthouse.

---

## Modello dati

Lo schema Prisma (`prisma/schema.prisma`) definisce due modelli su SQLite:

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

Ogni `Report` memorizza il payload JSON grezzo completo di Lighthouse oltre
ai quattro punteggi principali, in modo che gli audit storici restino
completamente ispezionabili anche dopo che il riepilogo è stato mostrato.

---

## Sicurezza

Poiché l'app recupera e mostra URL arbitrari inviati dagli utenti tramite un
browser reale, in `lib/url-utils.ts` e nel livello API sono integrate diverse
protezioni:

- **Protezione SSRF** — le richieste verso `localhost`, intervalli IP
  privati/interni e altri hostname interni vengono rifiutate prima che
  Lighthouse venga mai avviato
- **Sanificazione dell'input** — ogni URL inviato viene validato e
  normalizzato
- **Limitazione della frequenza** — rate limiting in memoria tramite
  `express-rate-limit`, limitato a 5 richieste al minuto
- **Controllo della concorrenza** — al massimo 3 istanze Chrome in
  esecuzione in parallelo, per limitare l'uso di CPU e memoria sull'host

---

## Test

```bash
npm test             # esegue una volta la suite Jest
npm run test:watch   # riesegue ad ogni modifica
```

I test si trovano in `__tests__/` ed eseguono con Jest, `ts-jest` e
`jest-environment-jsdom` per i test dei componenti.

---

## Struttura del progetto

```
src/
├── app/
│   ├── api/
│   │   ├── analyze/          # Endpoint di analisi multi-sito
│   │   ├── report/[id]/      # Dettagli di un singolo report
│   │   ├── site/[id]/
│   │   │   ├── monitor/      # Toggle del monitoraggio
│   │   │   └── reports/      # Storico dei report del sito
│   │   └── sites/            # Elenco di tutti i siti
│   ├── site/[id]/            # Pagina di dettaglio sito
│   ├── layout.tsx
│   └── page.tsx              # Dashboard
├── components/
│   ├── HistoryChart.tsx      # Grafico a linee per le tendenze
│   ├── ScoreBadge.tsx        # Badge dei punteggi con codice colore
│   └── ScoreCircle.tsx       # Indicatori circolari dei punteggi
└── lib/
    ├── lighthouse-runner.ts  # Lighthouse con controllo della concorrenza
    ├── monitor.ts            # Scheduler di monitoraggio basato su cron
    ├── prisma.ts             # Singleton del client database
    └── url-utils.ts          # Validazione URL e protezione SSRF
```

---

## Licenza

[MIT](LICENSE) © 2026 Antonio
