# HANDOFF.md — Edu-Data Nigeria

> Update at the end of **every** session: what changed, what is pending, what the next person must know.
> Newest session first.

---

## Session 2026-12-18 (c): illustrative data replaced with sourced data

### Done
- **Per-state data (`SD`) is now verified** for all 37 states, from two sources:
  - **FME DNEMIS portal, Annual School Census 2024:** schools, reporting rate, learners, teachers, classrooms, toilets, the three ratios and female %.
  - **MICS 2021 snapshot (NBS/UNICEF):** primary completion and adjusted net attendance.
- **Removed:** the old seeded enrolment, compliance, infra and trend fields; `YR_DATA`; and `getSDForYear`, which added `Math.random()` noise. The Year filter is gone; the Region filter now drives the metric cards too.
- **National figures:** `NAT` now uses the DNEMIS portal (230,844 schools, 53.7% reporting, 39.83M learners), which replaces the July launch-release figures; the conflict is listed in Sources. Also added:
  - MICS 2021: attendance 68%, completion 73%, attendance GPI.
  - NDHS 2024: 49% attendance and 94 girls per 100 boys, shown as a conflict with a definitions note.
  - WASHNORM 2021: schools with basic water 37%, sanitation 30%, hygiene 35%.
  - World Bank/UIS: primary pupils 2010–2023.
- **Compliance score → UBE Standards Score.** This score is **DERIVED** and the method is shown on the page. It averages five components: reporting rate, 35/learners-per-teacher, 35/learners-per-classroom, 30/learners-per-toilet, and budget share ÷ 15%.
  - Each component is capped at 100. Ratios below 10 are treated as implausible and dropped.
  - Rivers, Cross River and Nasarawa (under 10% of schools reporting) are not scored.
  - Implausible published values are flagged ⚠ (Enugu toilets, Ebonyi teachers, Edo female %).
- **Charts:**
  - ch1: World Bank primary enrolment series.
  - ch2: DNEMIS learners by level.
  - ch3: MICS completion by state.
  - ch4: DNEMIS + MICS gender parity by level.
  - ch9: DNEMIS zone ratios (derived).
- **Infrastructure cards:** water, sanitation and classrooms are now verified.
- **Briefs 0, 1, 3, 5** rewritten from sources: ASC 2024 snapshot, out-of-school children, learners per teacher, gender parity.
- **New sources:** `DNEMIS_ASC`, `MICS21`, `WASHNORM21`, `WB_PRM`, `NDHS24`. New `.dbadge` (DERIVED). Five new conflict notes.
- **Browser-tested:** no console errors; 37 rows and 37 markers; the Region filter works.

### Still ILLUSTRATIVE (no reliable source found)
- School electricity, internet and textbook availability cards. Sources found were dated (Lawal 2017) or secondary and contradictory (internet estimates ranged 17–60%).
- Brief #4 (digital infrastructure / EdTech readiness).

### Pending / caveats
- **MICS state values were transcribed from the NBS PDF text.** The extracted columns were offset by one row; the first value was taken as national. This was checked against UNICEF's Katsina 62.5% completion figure. Re-check against the MICS Survey Findings Report tables before launch.
- **NDHS 2024 state tables** (attendance and GPI by state) would be newer than MICS 2021. Load them when the full report is retrieved.
- **The World Bank API was unresponsive** for the other indicators. Secondary enrolment and NER series are not loaded.
- **The DNEMIS portal is client-rendered.** Per-level state tables were read through the browser. A proper ETL is needed in Phase 1.

---

## Session 2026-12-18 (b): Q2 2027 launch plan + UI pass, committed & pushed

### Done
- **Roadmap modal rebuilt around a Q2 2027 public launch** (target 30 Jun 2027), planned backward from today:
  - Foundations: Dec 2026 – mid-Jan 2027 (marked NOW)
  - Build: mid-Jan – mid-Mar
  - 4-state pilot: mid-Mar – early Jun
  - Launch: June 2027
  - Scale: H2 2027 – 2028
  
  Each phase shows its gate. The header has a live "You are here" line and a countdown from `LAUNCH_DATE`.
- **Stats strip in the modal** now shows real or target figures: 37/37 budgets verified, 4 pilot states, 1,000 pilot users, ₦0. This replaces "37M+ students" and "58K+ school profiles".
- **Nav and footer buttons:** "Q4 2026 Roadmap" → "🚀 Launch Q2 2027" and "Q2 2027 Launch Plan".
- **Landing:** rewritten subtitle (removed the "real-time" claim) and a "NEW: verified 2026 budgets · launch Q2 2027" pill.
- **Footer:**
  - © 2026, retrieval date and launch date. Removed the unsourced "213M people".
  - All dead `#` links now go to real sections, the CSV download or mailto. Unbuilt features are tagged "2027".
- **Other links:** "Request Access" → mailto. "View All Reports" (dead) → "How we source & verify data".
- **Labels:** ILLUSTRATIVE badges on the 5 unverified brief cards; the Year filter is marked illustrative.
- **Budget table:** sortable by state, budget, education ₦, share or 2025 actual, with missing values always last. Zone, total and status columns are hidden under 600px.
- **Cleanup:** removed the unused `SD.funding` field.
- **Docs:**
  - `CLAUDE.md` records the launch date and the user's standing rule: **always commit and push when a build is done**.
  - `ROADMAP.md` has the dated, backward-planned schedule.
  - `ARCHITECTURE.md` change log updated.
- **Browser-tested** locally: landing, roadmap countdown (194 days), sorting, region filter.

### Pending / next
- **Critical path:** for the Q2 2027 launch to hold, the stack migration must start by **mid-January 2027** (8-week build + 12-week pilot). Raise this with the user.
- The remaining items from the previous session below are unchanged, except #5 (roadmap dates) and #7 (`SD.funding`), which are done.

---

## Session 2026-12-18: docs set-up + verified statistics & state budgets

### Done
- **Docs created:** `CLAUDE.md`, `ARCHITECTURE.md`, `ROADMAP.md`, `HANDOFF.md`.
- **Read:** the AI-agent PRD (Downloads), the funder architecture PDF, the pilot design PDF and the user-metrics PDF. Key requirements are captured in CLAUDE.md, ARCHITECTURE.md §3 and ROADMAP.md.
- **All 36 state + FCT 2026 education budgets captured** in `STATE_BUDGETS` (`index.html`): total budget, education ₦, share, status, source, plus 2025 actual education spend (BudgIT State of States 2026) for 35 states.
  - Combined: ₦5.63tn of ₦39.62tn (14.2%). 20 of 36 states are at ≥15%, 5 at ≥20%, and only Enugu and Kano are above 26%.
- **Verified national figures replaced invented ones:**
  - DNEMIS: 213,235 schools; 124,548 captured; 40M+ learners; 1.19M teachers; 730K classrooms; 607K sanitation facilities
  - Out-of-school children: 15M (FG), with 18.3M (UBEC) shown as a conflict
  - Adult literacy: 70.4% (2024)
  - Federal education budget 2026: ₦2.73tn ≈4.0%; UBEC ₦441.92bn (−31.4%)
  - Federal series 2016–2025 (Budget Office via UNICEF)
  - UBEC teacher shortfall 194K+ and 234K classrooms in poor condition
- **Financing section rebuilt:** verified charts ch5–ch8, the 37-row table, and CSV export with source URLs.
- **New Sources section (07):** source registry and known-conflicts list.
- **Every remaining seeded value is labelled ILLUSTRATIVE.** That covers the NER, completion and GPI cards, the compliance scores, charts ch1–ch4 and ch9, the infrastructure % cards, and 5 of 6 briefs (the drawer now shows a disclaimer).
- **Budget brief rewritten** with verified 2026 data (`verified:true`).
- **Factual error fixed:** the "26% Abuja Declaration education target". UNESCO's benchmark is 15–20%; the Abuja 15% target is for health.
- **Removed:** the fake "real-terms" budget line, "58,841 schools" counts in the infrastructure cards, "LIVE DATA" badge, and the duplicate `switchTab`.
- **Bug fix:** the GA4 ID `G-18R1ZHTQ1C` (added in efd6e6e) had been reverted to the `G-XXXXXXXXXX` placeholder by a later commit. Restored.
- **Verified in browser:** served locally; all 37 rows render; KPIs, charts and the sources table populate; no JS syntax errors.

### Pending / next
1. ~~Commit and deploy~~ Committed and pushed in session (b). Deploy target is still unconfirmed.
2. **Data conflicts to resolve:**
   - Kogi: 17.1% stated vs 20.7% computed.
   - FCT: education is capital only (₦162bn); find the recurrent figure.
   - Kano and Jigawa 2025 actuals: the BudgIT infographic prints "m"; the narrative values are used.
3. **H1 2026 per-state actual spending:** only partly captured (22 states in press coverage). The BudgIT infographic image holds the full table; add it as an `h1_26` field.
4. **Still illustrative:** per-state enrollment, compliance score methodology, NER, completion, GPI, infrastructure %, TPR, and briefs 1, 2, 4, 5, 6. Next candidates: the DNEMIS public portal (per-state schools and learners), the UBEC national personnel audit, and NBS/UNICEF MICS for GPI and completion.
5. ~~Roadmap modal stale dates~~ Done in session (b): launch Q2 2027.
6. The PostHog key is still a placeholder (`phc_REPLACE_WITH_YOUR_POSTHOG_KEY`).
7. ~~`SD.funding` unused~~ Removed in session (b).
8. `DEPLOYMENT.md` is outdated in places, including an old Claude model id in the brief-generator sample. Refresh it when the stack change starts.
9. PRD open questions still unanswered: pilot states, data owner and product owner, model/hosting/budget, languages, priority channel.

### Stack note
The user knows the single-HTML stack will not reach production. **Do not migrate until the user says so.** The target is in ARCHITECTURE.md §3.

### Source caveats to remember
- The state 2026 figures come from Premium Times' zonal analyses of approved budget documents (Apr 2026; North-east Oct 2026), Rivers from TheCitizen (signed 3 Sep 2026), and FCT from TheCable. They are press analyses, not the gazetted appropriation laws. Verify against the laws before using them in official briefs.
- Large source PDFs (BudgIT State of States 2026, FG 2026 budget analysis, UNICEF public finance 2026) were downloaded to the session scratchpad only; they are not stored in the repo.
