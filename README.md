# 🧠 MemoryOS

**A decision intelligence platform for companies.**
MemoryOS turns a company's documents, decisions, and history into evidence-backed organizational understanding: what happened, why it happened, what changed, and what leadership should do next.

**Live demo:** https://memorysaas-qjg3.vercel.app

> Not a chatbot. Most "chat with your documents" tools answer a question and stop. MemoryOS connects decisions to their outcomes, explains root causes with evidence, detects changes automatically, and surfaces risks before they become expensive.

---

## Try the Live Demo

No setup needed. Open **https://memorysaas-qjg3.vercel.app** and:

1. Sign in with Google or with an email one-time code.
2. Choose **Individual** (just you) or **Company** (team workspace).
3. Go to **Documents** and upload a PDF, DOCX, TXT, or spreadsheet.
4. Go to **Ask Memory** and ask a question about it. The answer comes with sources.
5. Try **Decisions**, **Root Cause**, **What Changed**, and **Executive Intelligence** to see the analysis features.

The demo runs on free-tier services, so the first request after a quiet period can be slow.

---

## Features

| Area | Feature | What it does |
|---|---|---|
| Intelligence | **Ask Memory (RAG)** | Semantic search over company documents. Answers come with source citations. |
| Intelligence | **Executive Intelligence** | Company health scores, risks, opportunities, recommendations, and insights. |
| Intelligence | **Root Cause Engine** | "Why did X happen?" returns immediate cause, root causes, chain of events, and prevention steps, grounded in company data. |
| Intelligence | **What Changed Engine** | Detects meaningful changes, trends, and anomalies across the company. |
| Intelligence | **Weekly Briefing** | Short executive summary with priorities and next-week focus. |
| Operations | **Decision Graph** | Record decisions with reasoning. AI analyzes risks and raises an alert automatically. |
| Operations | **Alerts** | Severity-tagged alerts with a notification bell and resolve flow. |
| Operations | **KPI Tracker** | Track metrics with previous-value comparison and % change. |
| Operations | **Timeline** | Events extracted automatically from uploaded documents. |
| Operations | **Documents** | Upload PDF, DOCX, TXT, XLSX, CSV, and source code, with search. |
| Management | **Teams and roles** | Invite codes with `owner`, `dept_head`, and `employee` roles. |
| Management | **Workspaces** | Company workspace or individual workspace. |
| UX | **Bilingual** | English and Arabic, with full RTL layout. |
| UX | **Responsive** | Sidebar layout on desktop, hamburger menu on mobile. |

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js (App Router), React, TypeScript |
| Backend | Next.js API routes (serverless functions) |
| Database | PostgreSQL via Supabase |
| Vector search | Qdrant Cloud (cosine similarity, 3072-dim vectors) |
| AI | Google Gemini: `gemini-embedding-001` for embeddings, Gemini Flash for generation |
| Auth | Supabase Auth: Google OAuth and email OTP |
| Hosting | Vercel (auto-deploy from `main`) |

---

## Architecture

```mermaid
flowchart LR
    B[Browser<br/>React / Next.js] -->|fetch| API[Next.js API routes<br/>serverless]
    API --> PG[(Supabase<br/>PostgreSQL)]
    API --> QD[(Qdrant<br/>vector index)]
    API --> GM[Gemini API<br/>embeddings + generation]
```

**RAG pipeline**

1. A document is uploaded and its text is extracted by file type.
2. The text is split into chunks. Each chunk is stored in PostgreSQL (`memories`).
3. Each chunk is embedded with Gemini and indexed in Qdrant with `company_id` in the payload.
4. A question is embedded, and Qdrant returns the nearest chunks for that company.
5. The chunks are passed to Gemini as context. The answer is constrained to that context and returned with citations.

PostgreSQL is the source of truth. The Qdrant index can be rebuilt from it at any time.

---

## Data Model

Multi-tenant by design: every business table carries a `company_id`.

| Table | Purpose |
|---|---|
| `companies` | One row per tenant |
| `profiles` | Users, with `company_id` and `role` |
| `departments` | Company departments |
| `invite_codes` | Codes used to join a company with a given role |
| `documents` | Uploaded files and processing status |
| `memories` | Text chunks extracted from documents |
| `conversations` | Question and answer history |
| `timeline_events` | Events extracted from documents |
| `decisions` | Recorded decisions with status and outcome |
| `decision_actions` | Follow-up actions linked to a decision |
| `alerts` | Risk alerts with severity and status |
| `briefings` | Generated briefings and the cached intelligence result (`JSONB`) |
| `company_kpis` | KPI values with previous-value comparison |

---

## Engineering Notes

Decisions worth calling out:

- **Deterministic scores.** Company health scores (knowledge, team, activity, overall) are computed from real data counts, not generated by the model. Early on, AI-generated scores changed on every refresh, which is unacceptable for a business metric. The model writes the narrative, and the numbers stay stable.
- **Caching.** The executive intelligence result is cached for one hour in a `JSONB` column to avoid repeated model calls. A `force_refresh` flag bypasses the cache.
- **Rebuildable vector index.** Because PostgreSQL holds the source of truth, a lapsed free-tier Qdrant cluster was recovered by creating a new cluster and re-embedding all chunks, with no data loss.
- **Implicit OAuth flow.** Supabase returns the session in the URL hash (`#access_token=...`) for this setup, so the callback page uses `onAuthStateChange` rather than a PKCE code exchange. Debugging this started with logging the full callback URL instead of guessing.
- **Hydration-safe responsive layout.** The mobile sidebar depends on `window.innerWidth`, which differs between server and client render. A `mounted` flag keeps the first client render identical to the server render.
- **Graceful degradation.** Optional AI steps are wrapped so that a failure in one does not break the whole request.

---

## Run It Locally (for developers)

You only need this section if you want to run your own copy. To just use the app, see **Try the Live Demo** above.

<details>
<summary>Show setup instructions</summary>

### Prerequisites

- Node.js 18+
- A Supabase project
- A Qdrant Cloud cluster (the free tier works)
- A Google AI (Gemini) API key

### Install

```bash
git clone https://github.com/eslam-ahmed43/memorysaas.git
cd memorysaas
npm install
```

### Environment variables

Create `.env.local` in the project root. Never commit this file.

```bash
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
QDRANT_URL=
QDRANT_API_KEY=
GEMINI_API_KEY=
```

`QDRANT_URL` includes the port, for example `https://<cluster-id>.<region>.aws.cloud.qdrant.io:6333`.

### Database

Create the tables listed under **Data Model** in your Supabase project. Create a Qdrant collection named `memories` with vector size `3072` and cosine distance.

### Run

```bash
npm run dev
```

Open http://localhost:3000 in your browser.

### Auth setup

In Supabase, enable the Google provider and add your site URL and `/auth/exchange` to the allowed redirect URLs. Email OTP uses Supabase's built-in email, whose template can be customized in the dashboard.

</details>

---

## Project Structure

```
app/
  landing/        marketing page
  login/          Google OAuth and email OTP
  auth/exchange/  OAuth session handler
  onboarding/     workspace setup (company or individual)
  join/           join a company with an invite code
  dashboard/      main application (13 tabs)
  api/            serverless API routes
    chat/ documents/ decisions/ alerts/ briefing/
    intelligence/ rootcause/ whatchanged/ kpis/
    team/ invite/ timeline/ company/ profile/ onboarding/
lib/
  supabase.js        browser client
  supabase-admin.js  server client
  gemini.js          embeddings and generation
  qdrant.js          vector search
  translations.ts    EN / AR strings
```

---

## Known Limitations and Roadmap

This is a solo-built project and some parts are still at demo stage. Listing them here on purpose.

- [ ] **Tenant isolation is enforced at the application layer.** API routes filter by `company_id`, but the value comes from the client and the routes use the service-role key. Next step: derive `company_id` from the verified user session on the server and enable real Row Level Security policies.
- [ ] **No automated tests yet.** Planned first: cross-tenant access tests and API contract tests.
- [ ] **In-memory rate limiting.** It does not hold across serverless instances. Planned: Redis-backed limiter.
- [ ] **Document processing runs inside the request.** Planned: move it to a background queue.
- [ ] **Structured logging and error tracking.** Currently relying on platform logs.
- [ ] **Custom email domain** so OTP emails are sent under the product name.
- [ ] Decision review (did a past decision actually work?), task and action engine, and PDF export of briefings.

---

## Author

Built by **Eslam Ahmed**, AI Engineering student at Cairo University.
GitHub: [@eslam-ahmed43](https://github.com/eslam-ahmed43)
