# CLAUDE.md — Edu-Data Nigeria

Edu-Data Nigeria is an open education data repository and intelligence platform covering Nigeria's 36 states and FCT. Its users are state planners and SUBEB officers, LGEA officers, NGOs, funders and researchers. They should be able to find, trust and cite education figures, and decide "where should the next naira, teacher or programme go?"

Built by DO Take Action / SPPG Endgame Technology Office. Live prototype: dotakeaction.org/edudatarepo.

## Read these first, every session

| File | What it is | When to update it |
|---|---|---|
| `HANDOFF.md` | What changed last session, what is pending, known issues | **End of every session** (required) |
| `ROADMAP.md` | Phases, gates, build status | When a milestone moves or scope changes |
| `ARCHITECTURE.md` | How the code and data are structured now, and the target architecture | Whenever files, data structures, sections or dependencies change |
| `DEPLOYMENT.md` | Older deploy and stack notes (partly superseded; see ARCHITECTURE.md) | When the deploy process changes |

Source documents (in the repo or Downloads, not code): the AI-agent PRD (Dec 2026), `EduData_Architecture_Documentation.pdf`, `EduData_Pilot_Design.pdf` and `EduData_User_Metrics_Framework.pdf`.

**Public launch target: Q2 2027 (end of June 2027).** The plan is worked backward from that date: Foundations (Dec 2026 – mid-Jan 2027) → Build (mid-Jan – mid-Mar) → 4-state pilot (mid-Mar – early Jun) → launch. The in-app roadmap modal (`#rm`) and `LAUNCH_DATE` must stay in step with ROADMAP.md.

## Current stack (Phase 1). Do not migrate yet

- **One static file: `index.html`.** HTML, CSS and vanilla JS together, about 1,560 lines and 140 KB. There is no build step, package manager, backend or tests.
- CDN dependencies: Chart.js 4.4.0, Leaflet 1.9.4, Google Fonts. Analytics: GA4 (`G-18R1ZHTQ1C`) and PostHog (the key is still a placeholder).
- Auth is a client-side demo check in `doLogin()`, so it is **not real security**. Do not repeat the demo credentials in docs or chat.
- Run locally by opening `index.html` directly or serving it with any static server.

**Stack change is planned but on hold.** A single HTML file will not carry the product to production: the PRD needs individual accounts with roles, an audit log, a versioned verified data store, read-only agent tools, an evaluation suite, and PDF/Word/CSV export. The target stack is in `ARCHITECTURE.md` under "Target architecture". **Do not start the migration until the user explicitly says so.** Until then:
- Keep everything in `index.html`. Do not add frameworks, bundlers or new files the page depends on at runtime.
- Write new code so it ports cleanly. Keep data in clearly named top-level constants (`STATE_BUDGETS`, `SOURCES`, `NAT`, `FED_EDU`) shaped like future DB tables, and keep render functions separate from data.

## Data rules (non-negotiable; from the PRD)

1. **Every figure needs a source.** A number shown as fact must have a source, a publication date and a retrieval date. Verified figures carry a key into the `SOURCES` object.
2. **Never invent or "estimate" figures.** If data is missing, show "—" or "not covered" and say so. Derived values (such as share × total) must be marked `≈` and explained.
3. **Label everything.** Verified figures get `<span class="vbadge">VERIFIED</span>`. Values Edu-Data calculates from cited data (such as the UBE Standards Score) get `<span class="dbadge">DERIVED</span>`, with the method shown. Phase 1 seeded values get `<span class="ibadge">ILLUSTRATIVE</span>`. Never remove an ILLUSTRATIVE label unless the value has been replaced with sourced data.
4. **Show conflicts; do not hide them.** When sources disagree, show both, say which one is used and why (row `note`, `conflict: true`, and the "Known conflicts" list in the Sources section).
5. **Prefer approved and actual figures over proposals.** Label budget status (Proposed / Approved / Signed).
6. **Benchmark:** UNESCO Education 2030 recommends 15–20% of public expenditure (4–6% of GDP). The "26%" figure is not a UNESCO or Abuja Declaration target; the Abuja Declaration's 15% target is for health. Do not reintroduce that error.
7. **Aggregate data only.** No pupil- or teacher-level personal data, ever.
8. Downloaded source files (PDFs and similar) go in the session scratchpad, not the repo, unless the user asks to keep them.

## Code conventions

- Sections are numbered `01 — …` in `.slbl`, with ids linked from `<nav>`. When a section is added, update the nav and `ARCHITECTURE.md`.
- **Mobile-first.** About 80% of test users are on phones. Check breakpoints at 900px, 600px and 480px. Wide tables go in `.twrap` (horizontal scroll).
- Fire analytics for new interactions through `gaEvent(name, params)` and `phEvent(name, props)`, reusing existing event names where possible.
- Function names are global (no modules). Before adding one, grep to make sure the name isn't already defined, because a later duplicate silently overrides an earlier one.
- Keep the existing dark-green design tokens (`:root` CSS variables).

## Git & deploy

- Branch `main`, remote `origin` → github.com/Clickshift-Founder/edudata.
- **Standing instruction from the user (2026-12-18): when a build task is done, always commit and push to `origin/main`.** Update HANDOFF.md (and ARCHITECTURE/ROADMAP if affected) before the commit. End commit messages with the attribution line from the harness. Never force-push.
- The deploy target is not confirmed in this repo (DEPLOYMENT.md lists Vercel, Netlify and a VPS). Ask before deploying.
