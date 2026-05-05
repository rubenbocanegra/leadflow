# LeadFlow

**LeadFlow** is an AI-powered lead management and outreach platform for web design agencies. It ingests business lead data from CSV/XLSX exports, scores and qualifies each lead automatically, analyzes their websites, and generates personalized multi-touch outreach messages via email, Facebook, and Instagram — in both Spanish and English.

Built by **Ruben Bocanegra**.

---

## What it does

1. **Import leads** from [Outscraper](https://outscraper.com/) CSV/XLSX exports (Google Business Profile data).
2. **Score leads locally** using a fast, API-free algorithm that evaluates website platform, tracking pixels, Google rating, social presence, and contact quality.
3. **Analyze websites** — checks uptime, SSL status, PageSpeed scores, page content, HTML signals (Bootstrap version, table layouts, IE conditionals, viewport meta), and detects parked domains or bot protection.
4. **Run AI analysis** using Claude or Gemini to assign an opportunity score (1–10), describe the opportunity in 2–3 sentences, and tag key weaknesses (no-ssl, slow-site, outdated-design, template-site, etc.).
5. **Generate personalized outreach** — 3 sequential touches (day 0, 4, 9) across email, Facebook DM, and Instagram DM. Bilingual output, conversational tone, specific to each business's observed problems.
6. **Track the sales funnel** from NEW → CONTACTED → FOLLOW2 → FOLLOW3 → RESPONDED → CONVERTED.

---

## Tech stack

| Layer | Technology |
|---|---|
| Framework | Next.js 14 (App Router, TypeScript) |
| UI | React 18 + Tailwind CSS |
| Database | PostgreSQL via Prisma ORM |
| Auth | NextAuth.js (credentials + JWT) |
| Container | Docker (PostgreSQL) |
| File parsing | ExcelJS (XLSX/CSV) |

---

## APIs used

### AI models (at least one required)

| API | Purpose | Docs |
|---|---|---|
| **Anthropic Claude** (`claude-haiku-4-5`) | Opportunity scoring, tag generation, outreach copywriting | [console.anthropic.com](https://console.anthropic.com/) |
| **Google Gemini** (`gemini-2.5-flash`) | Alternative to Claude for the same analysis tasks | [aistudio.google.com](https://aistudio.google.com/app/apikey) |

Both models receive the same structured prompt. You can switch between them per batch or globally via `DEFAULT_AI_MODEL`.

### Website analysis

| API | Purpose | Docs |
|---|---|---|
| **Google PageSpeed Insights** | Mobile/desktop performance scores, SSL validation | [developers.google.com/speed](https://developers.google.com/speed/docs/insights/v5/get-started) |
| **Jina.ai Reader** | Extracts page content as Markdown for AI context | [jina.ai/reader](https://jina.ai/reader/) |

PageSpeed and Jina are automatically skipped when bot protection (Cloudflare, Sucuri, etc.) is detected, to avoid polluted scores.

### Data source

Leads are imported from **Outscraper** exports — CSV or XLSX files containing Google Business Profile data (name, address, phone, email, website, social links, rating, review count, HTML meta signals). The parser handles both legacy and 2025+ Outscraper column formats.

---

## Lead scoring

### Local score (0–10, no API calls)

Computed instantly at import time:

| Signal | Points |
|---|---|
| Website built on a template platform (Wix, Squarespace, Weebly, GoDaddy, etc.) | +2 |
| No tracking pixels at all (no FB Pixel AND no Google Tag) | +2 |
| Missing only one tracking pixel | +1 |
| Google rating ≥ 4.0 | +1 |
| Google-verified listing | +1 |
| Fewer than 15 Google photos | +1 |
| Decision-maker email (Owner, CEO, Founder, Director, Manager) | +1 |
| Has Facebook or Instagram | +1 |
| Has a website | +1 |

Leads with no validated email or a non-operational business status are automatically disqualified before scoring.

### AI opportunity score (1–10)

After web analysis, Claude or Gemini assigns a score based on 12+ signals: site uptime, SSL expiry, mobile-friendliness, page speed, design modernity (HTML signal analysis), tracking presence, social media gaps, contact availability, and Google reputation vs. web presence contrast.

Special handling:
- **Parked domains** → pitch is "build" not "redesign".
- **Bot-protected sites** → analysis skips PageSpeed/Jina, uses available signals only.
- **Manual operator feedback** → images and notes uploaded by the operator feed directly into the AI prompt and take high priority.

---

## Outreach generation

LeadFlow generates **3 sequential touches** per lead, each across 3 channels:

| Touch | Timing | Tone |
|---|---|---|
| Touch 1 | Day 0 | Specific problem → free preview CTA |
| Touch 2 | Day 4 | Different angle — what they're losing |
| Touch 3 | Day 9 | Short, low-pressure, leave door open |

Each touch includes: email subject, email body, Facebook DM, and Instagram DM.

Output language is configurable per lead (Spanish or English). Spanish defaults to conversational Latin American Spanish — not formal.

---

## Setup

### Prerequisites

- Node.js 18+
- Docker (for PostgreSQL) or an existing PostgreSQL instance

### 1. Clone and install

```bash
git clone https://github.com/your-username/leadflow.git
cd leadflow
npm install
```

### 2. Configure environment

```bash
cp .env.example .env
```

Edit `.env` and fill in your API keys. You need at least one AI model key (Claude or Gemini). See [`.env.example`](.env.example) for all options and instructions.

### 3. Start the database

```bash
docker-compose up -d
```

### 4. Run database migrations

```bash
npx prisma migrate dev
```

### 5. Generate the app password hash

```bash
node -e "const b=require('bcryptjs');b.hash('yourpassword',10).then(console.log)"
```

Paste the output into `APP_PASSWORD_HASH` in your `.env`.

### 6. Start the development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) and log in with the credentials you configured.

---

## Project structure

```
src/
├── app/
│   ├── (app)/           # Protected routes: dashboard, batches, settings
│   ├── (auth)/          # Login page
│   └── api/             # API routes (upload, analyze, generate-dms, mark-sent, ...)
├── lib/
│   ├── analysis/
│   │   ├── ai-analyzer.ts      # Claude + Gemini integration, prompt engineering
│   │   ├── web-checker.ts      # HTTP/TLS checks, HTML signal extraction
│   │   ├── pagespeed.ts        # Google PageSpeed Insights integration
│   │   ├── jina.ts             # Jina.ai page content extraction
│   │   ├── scorer.ts           # Local scoring algorithm
│   │   └── batch-web-analyzer.ts  # Async batch processing orchestration
│   └── parsers/
│       └── outscraper.ts       # CSV/XLSX parser with deduplication
└── components/
    ├── ui/              # Badge, Modal, ScoreBar, CopyButton
    └── panels/          # LeadDetailPanel, UploadModal
prisma/
└── schema.prisma        # Database schema
docker-compose.yml       # PostgreSQL container
```

---

## Workflow overview

```
CSV/XLSX upload
      │
      ▼
Parse + deduplicate leads
      │
      ▼
Local score (instant, no APIs)
      │
      ▼
Web analysis (async, fire-and-forget)
  ├── HTTP/TLS check
  ├── HTML signal extraction
  ├── PageSpeed API
  └── Jina content extraction
      │
      ▼
AI analysis (on demand or automatic)
  ├── Claude or Gemini
  ├── Opportunity score (1–10)
  ├── Opportunity tags
  └── 3-touch bilingual outreach (email + FB + IG)
      │
      ▼
Dashboard — outreach pipeline
  ├── Contact 1 ready
  ├── Follow-up 2 due (day 4)
  └── Follow-up 3 due (day 9)
```

---

## License

MIT
