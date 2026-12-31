# AQ Metro — Phase 1 GTM Roadmap

Interactive delivery roadmap for the **Abu Qir (Alexandria) Metro** mobile app — a single self-contained `index.html` dashboard.

**Live:** https://aq-metro-phase-1-gtm-roadmap.vercel.app

_Last updated: 31 Dec 2026_

## What's inside
- **Home** — KPIs, release status and dates, Release 4 priorities and open items
- **Releases Breakdown** — the 5 releases and their sub-releases, with planned and delivered dates
- **Epics Breakdown** — 9 epics · 55 stories, linked to the METRO Jira project
- **Final UI** — the finalized design in Figma, plus the key app flows (PDF)
- **Archive → Detailed Gantt** — the pre-development plan, kept for reference

## Scope
- Agreed scope (RSD v1.3): **8 epics, 43 stories**, delivered in Releases 1–3. The Map View story moved from Epic 2 to Release 4.
- Epic 9 — Injected Modules: **12 new stories**, plus the Map View
- BE kickoff **24 Jun 2026** · Mobile & QC kickoff **4 Aug 2026**

## Releases
| Release | Scope | Planned | Delivered |
|---|---|---|---|
| R1 — Ticketing Core | Epics 1–5 | 24 Nov 2026 | 11 Nov 2026 |
| R2 — CSC Card | Epics 6–7 | 6 Jan 2027 | 3 Dec 2026 |
| R3 — Subscriptions | Epic 8 | 20 Jan 2027 | 27 Dec 2026 |
| R4 — Injected Modules | Epic 9 | TBD | In progress |
| R5 — GTM | Bug fixes & enhancements, full-app regression, store submission | TBD | Upcoming |

**Release 4 priorities:** We commit to the Must Have items. Should Have items depend on when the Must Haves are finalized. Nice to Have items come last, after all other requirements are closed.

## How to update
Everything is in `index.html`. Edit these blocks in the script, then commit to `main`:

| To change | Edit |
|---|---|
| "Updated" date (change it with every update) | `UPDATED` |
| Delivered dates | `ACTUAL` |
| Release 4 sub-releases, stories and priorities | `EPIC9` |
| Release 5 stages | `GTM` |
| Release names, descriptions and status | `RELEASES` |
| PDF design flows | `FLOWS` |

The Figma link is in the `finalui` section of the page. `EPICS` also drives the archived Gantt, so changing its estimates changes the planned dates.

## Deployment
Vercel redeploys the live site automatically on every commit to `main`. Keep the file name `index.html` and the Vercel project name, because the live link depends on them.
