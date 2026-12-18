# ARCHITECTURE.md — Edu-Data Nigeria

> Living document. Update it whenever files, data structures, page sections or dependencies change.
> Last updated: **2026-12-18** (verified data layer and budget table added).

## 1. Current architecture (Phase 1: single-file prototype)

### Repository layout

| Path | Purpose |
|---|---|
| `index.html` | The entire app: CSS, markup and JS (~1,560 lines, ~140 KB) |
| `CLAUDE.md` | Working rules for Claude / contributors |
| `ARCHITECTURE.md` | This file |
| `ROADMAP.md` | Build phases, gates and status |
| `HANDOFF.md` | Session-by-session log of changes and pending work |
| `DEPLOYMENT.md` | Early deploy and stack notes (partly superseded; see §3) |
| `VIDEO_SCRIPT.md` | Demo video script |
| `EduData_*.pdf` | Funder due-diligence documents (architecture, pilot design, metrics framework) |

### Runtime dependencies (CDN)
Chart.js 4.4.0 · Leaflet 1.9.4 (Esri dark-grey tiles) · Google Fonts (Plus Jakarta Sans, DM Sans, DM Mono) · GA4 `G-18R1ZHTQ1C` · PostHog (key placeholder).

### Page structure (`index.html`; line numbers approximate)

| Block | Anchor | Notes |
|---|---|---|
| Landing | `#landing` (~680) | Hero and "Login to Dashboard" |
| Login modal | `#login-overlay` (~706) | Client-side demo check in `doLogin()`; sets `sessionStorage.edu_ok` |
| Dashboard shell | `#dashboard` (~737) | Fixed nav, Year and Region filters |
| 01 Overview | `#overview` | **Verified** KPI strip (DNEMIS, OOSC, LGAs); metric cards (literacy and federal budget verified, the rest illustrative); charts ch1–ch4 (illustrative) |
| 02 States map | `#mapsec` | Leaflet markers from `SD`; popup shows the verified 2026 education share and amount |
| 03 Compliance | `#compliance` | Leaderboard from `SD` (illustrative scores) plus the verified `Edu % 2026` column |
| 04 Financing | `#financing` | **Verified**: budget KPIs (`#bud-kpis`), ch5 state shares, ch6 federal split, ch7 federal series, ch8 zone totals, 37-row budget table `#tb4`, CSV export |
| 05 Infrastructure | `#infrastructure` | Verified DNEMIS/UBEC counts; percentage cards and ch9 illustrative |
| 06 Reports | `#reports` | 6 briefs in `ARTICLES`; drawer shows a verified or illustrative disclaimer per article |
| 07 Sources | `#sources` | Source registry table `#tb-src` and the known-conflicts list |
| Roadmap modal | `#rm` | Launch plan planned backward from Q2 2027; "You are here" and countdown computed from `LAUNCH_DATE` |

### Data layer (JS constants; each will map to a future DB table)

| Constant | Status | Shape | Future table |
|---|---|---|---|
| `SOURCES` | Verified registry | `{KEY:{name,date,url}}` | `data_sources` |
| `STATE_BUDGETS` | **Verified** (37 rows) | `{state,zone,total,edu,share,src,status,act25,note?,conflict?,partial?}`, ₦bn | `budget_allocations` |
| `FED_EDU` | **Verified** | federal education allocation 2016–2026, ₦bn | `budget_allocations` (federal) |
| `NAT` | **Verified** | national headline figures | `indicators` |
| `RETRIEVED` | n/a | retrieval date string | per-load `data_versions.retrieved_at` |
| `SD` | Illustrative | per-state enrollment, compliance, infra, trend, lat/lng | `states` + `compliance_scores` |
| `YR_DATA` | Illustrative | 2022–2024 metric cards | `indicators` |
| `ARTICLES` | Mixed (`verified:true` on the 2026 budget note only) | brief objects with an HTML body | `briefs` |

Helpers: `eduAmt(b)` (reported amount, or derived share × total), `budgetOf(name)`, `fmtBn(v)`.

### Main functions
`initApp` → `ac()` counters, `updateKPIs`, `initCharts`, `initMap`, `renderTables`, `renderBudgets`, `renderSources`.
`applyFilters` re-renders tables and budgets by Region (the Year filter only drives the illustrative cards).
`exportBudgetsCSV` downloads the budget dataset with source URLs (PRD FR7, CSV only).
`openSrc(key)` opens a cited source.

### Data flow (now)
```
Published sources (BudgIT, Premium Times, FME, UNICEF…)
      │  manual research + verification by Claude/team
      ▼
JS constants in index.html (SOURCES, STATE_BUDGETS, NAT, FED_EDU)
      ▼
render functions → DOM / Chart.js / Leaflet
```

## 2. Known structural limits of Phase 1
- No real auth or roles (the PRD requires individual accounts, FR10, P0).
- Data is hard-coded, unversioned and manually refreshed; no audit trail.
- No server, so no agent, no feedback storage (FR11), no admin view.
- One large file is getting hard to edit safely; global functions can silently override each other.

## 3. Target architecture (production; migration NOT started)

Built on the PRD (§8) and the funder architecture document. The stack decision is pending the user's go-ahead and the hosting/model decisions (PRD open questions).

```
Users (planners, LGEA, NGOs, funders) ── mobile-first web (Next.js PWA, text-first, low-bandwidth mode)
      │
      ▼
API / Agent service (Node or Python) ── accounts + roles, audit log, feedback, rate/cost caps
      │  read-only, parameterised tools only (no model-written SQL)
      ├── Data query (indicators by state/LGA/year)
      ├── Indicator catalogue (definition, source, year, limits → citations)
      ├── Chart builder · Brief generator · Export (PDF/Word/CSV)
      ▼
Verified data store: PostgreSQL (versioned loads, data_sources, owner sign-off)
      ▲
Data pipeline: loaders/crawlers (DNEMIS portal, BudgIT, NBS, UBEC, UNICEF/World Bank, state budgets)
      validate → flag conflicts → data owner signs off → publish version
Around it: evaluation suite gating every release (accuracy, citation, hallucination = 0), GA4/PostHog, NDPA 2023 / GAID 2025 compliance
```

Indicative components: Next.js + TypeScript frontend; Node/Express or FastAPI API; PostgreSQL 15+ (Supabase/RDS); Redis cache; Python ETL; Claude API for the agent and briefs; object storage for exports. The core tables are listed in the funder architecture PDF §03.

### Migration notes (so Phase 1 work carries over)
- `STATE_BUDGETS` / `SOURCES` / `NAT` / `FED_EDU` → seed files (JSON/CSV) → DB seed migration. Keep field names stable.
- Each `render*` function → one component.
- The VERIFIED/ILLUSTRATIVE badges → a `quality` field on every indicator (coverage, freshness, consistency), as the PRD §7 requires.
- `ARTICLES` → `briefs` table with a `verified` flag and source references.

## 4. Change log (architecture-relevant)
| Date | Change |
|---|---|
| 2026-12-18 (b) | Roadmap modal rebuilt for a Q2 2027 launch, with `LAUNCH_DATE` and a live countdown in `openRM()`. Budget table is sortable (`sortBudgets`, `budSort`) and hides columns under 600px (`.hide-sm`). Footer links now go to real sections or mailto. Landing announcement pill. ILLUSTRATIVE badges on brief cards. Dropped `SD.funding`. |
| 2026-12-18 | Added the verified data layer (`SOURCES`, `STATE_BUDGETS`, `FED_EDU`, `NAT`), Financing rebuild (ch5–ch8 verified), budget table and CSV export, Sources section (07), provenance badges, verified/illustrative article disclaimer. Removed the duplicate `switchTab`. Restored the GA4 ID. |
| 2026-06 | Mobile-friendly pass; GA4 ID added (later lost; restored 2026-12-18). |
| 2025 | Phase 1 single-file prototype. |
