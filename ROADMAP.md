# ROADMAP.md — Edu-Data Nigeria

> Tracks the build. Update it when a milestone moves, a gate is passed or scope changes.
> Last updated: **2026-12-18**. Status key: ✅ done · 🟡 in progress · ⬜ not started · ⏸ blocked / awaiting decision

The plan follows the **AI-agent PRD (Dec 2026)**: four phases, each released only through a gate.

**Public launch: Q2 2027 (target 30 June 2027), set by the user on 2026-12-18.** The schedule is planned backward from that date:

| Window | Phase | Gate at end |
|---|---|---|
| 18 Dec 2026 – mid-Jan 2027 (≈4 wks) | Phase 0: Foundations / verified data | Gate 1: data-owner sign-off, access terms |
| Mid-Jan – mid-Mar 2027 (8 wks) | Phase 1: Build (stack migration + Insights Agent) | Gate 2: evaluation passed, zero unsupported figures |
| Mid-Mar – early Jun 2027 (12 wks) | Phase 2: Pilot, 4 states | Gate 3: pilot targets met, impact review |
| June 2027 | **Public launch** | — |
| H2 2027 – 2028 | Phase 3: Scale | — |

The schedule has no slack. **The stack migration must start by mid-January 2027** for the build window to hold. If Gate 1 slips, launch slips unless the pilot is shortened (the PRD says 12 weeks). The in-app roadmap modal (`#rm`) and `LAUNCH_DATE` in `index.html` reflect this table; older funder documents' dates (launch "Q4 2026") are superseded.

## Phase 1 prototype (pre-PRD): ✅ done
- ✅ Single-file dashboard: map, leaderboard, charts, briefs, login gate, GA4/PostHog
- ✅ Mobile-responsive pass (Jun 2026)
- ✅ Stakeholder testing (12 testers)

## Phase 0: Foundations (18 Dec 2026 – mid-Jan 2027): 🟡 in progress
| Item | Status | Notes |
|---|---|---|
| Reconcile dashboard figures with official ones | 🟡 | 2026-12-18: national KPIs, federal series, all 36+FCT state education budgets verified and cited. Session (c): state indicators (DNEMIS 2024), attendance/completion/GPI (MICS 2021), WASH (WASHNORM 2021) and 4 more briefs verified. Still illustrative: school electricity, internet, textbooks, brief #4 |
| Verified/illustrative labelling on every figure | ✅ | Badges plus the Sources section |
| Source registry with retrieval dates | ✅ | `SOURCES` constant, Sources section |
| Confirm DNEMIS public-portal access and licence terms | ⬜ | PRD dependency; DNEMIS launched 2 Jul 2026 |
| Confirm budget-data source and licence (BudgIT / state gazettes) | ⬜ | Currently cited via press and BudgIT reports |
| Named data owner and product owner | ⏸ | Awaiting user decision |
| Privacy notice, DPO, NDPC registration (NDPA 2023 / GAID 2025) | ⬜ | |
| Individual accounts to replace the shared demo login | ⬜ | Needs backend → depends on the stack change |
| **Gate 1:** data-owner sign-off; access terms confirmed | ⬜ | |

## Phase 1: Build (mid-Jan – mid-Mar 2027): ⏸ waiting for the user's stack go-ahead (needed by mid-Jan)
| Item | PRD ref | Status |
|---|---|---|
| Stack migration (see ARCHITECTURE §3) | — | ⏸ user will call it; must start by mid-Jan 2027 to hold the Q2 launch |
| Versioned verified data store + ETL with owner sign-off | §7, §8 | ⬜ |
| Accounts with roles, audit log | FR10 (P0) | ⬜ |
| Agent: natural-language Q&A with citations, "cannot answer" | FR1–FR3 (P0) | ⬜ |
| Rankings and comparisons, charts and tables in chat | FR4–FR5 (P0) | ⬜ |
| Feedback control on every answer | FR11 (P0) | ⬜ |
| Evaluation set (100–200 questions) and release gate | §10 | ⬜ |
| One-page brief generator | FR6 (P1) | ⬜ |
| Export PDF / Word / CSV | FR7 (P1) | 🟡 CSV export of state budgets done in the prototype |
| Indicator explanations | FR8 (P1) | ⬜ |
| Saved preferences, admin view, low-bandwidth mode | FR9, FR12, FR13 (P1) | ⬜ |
| **Gate 2:** evaluation passed; zero unsupported figures | §10 | ⬜ |

## Phase 2: Pilot (mid-Mar – early Jun 2027, 12 weeks, 4 states): ⬜
- Pilot states proposed in the pilot design: FCT, Lagos, Kano, Bauchi (the PRD leaves this open; to confirm)
- Named users, weekly answer review, enrolment impact measurement
- Pilot targets: 1,000 registered users, ≥60% MAU, 500+ brief downloads, ≥70% mobile, NPS ≥7
- **Gate 3 (early Jun 2027):** pilot targets met; impact review done

## Public launch: June 2027 (Q2): ⬜
- All 36 states + FCT: verified repository, Insights Agent, budget tracker, briefs; mobile-first PWA

## Phase 3: Scale (H2 2027 – 2028): ⬜
- More states and LGA-level coverage (774 LGAs)
- Local languages (Hausa, Yoruba, Igbo): FR14
- WhatsApp / SMS channel: FR15
- Institutional API, government white-label

## Data coverage tracker
| Dataset | Coverage | Status |
|---|---|---|
| State education budgets 2026 (approved) | 36 states + FCT | ✅ verified (FCT capital only; Kogi conflict flagged) |
| State education actual spend 2025 | 35 states (no Rivers, FCT) | ✅ verified (BudgIT) |
| State education actual spend H1 2026 | 34 states, national total only | 🟡 per-state table not yet loaded |
| Federal education allocation 2016–2026 | National | ✅ verified |
| Schools, learners, teachers (DNEMIS) | National + all 37 states (ASC 2024) | ✅ verified; Rivers not reported |
| Out-of-school children | National (conflicting estimates shown) | ✅; per-state ⬜ |
| Enrolment, attendance, completion, GPI by state | DNEMIS 2024, MICS 2021 | ✅ verified (MICS is 2021; refresh when MICS 7 / NDHS state tables are loaded) |
| Infrastructure: classrooms, toilets, water, sanitation | DNEMIS 2024, WASHNORM 2021 | ✅ verified · electricity, internet, textbooks ⬜ illustrative (no reliable source) |
| Learner-teacher ratios by state and level | DNEMIS 2024 | ✅ verified (teacher totals by level not published) |
| LGA-level anything | — | ⬜ |
