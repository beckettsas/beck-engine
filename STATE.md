# STATE (updated 2026-12-01, run 2)

**Beck's graduation plan (updated 2026-12-04, from Beck):** most likely **June 2029** (adding a French minor; not official yet). **June 2028 is still possible**, and Beck wants to stay in contention for roles that require it.
- So every grad-sensitive role is marked twice in `sophomore_ok`: "2028 grad: YES/NO | 2029 grad: YES/NO". Never drop a role just because it fits only one of the two.
- 2028-only roles (Zoox, Enova, ICONIQ, ID.me, Attain): apply as a June-2028 candidate. Only list June 2028 on an application while it's a real option.
- 2029-only programs (Citadel Discover, SIG Discovery): back to priority 1/2.
- With a 2029 graduation, a summer 2028 internship works again, so the JPMorgan Data & AI summer-2028 goal is back on (details UNVERIFIED; JPM site blocks fetches).
- Remind Beck to decide before ~Aug 2027, when summer-2028 recruiting starts and offers start asking for a firm grad date.

## Gates
| Workstream | Gate | Status |
|---|---|---|
| A. pipeline/ | open | ACTIVE |
| B. research/ | open | ACTIVE |
| C. waterpolo/ | opens when Beck pushes BSA code/data to `waterpolo/raw/` | CLOSED (raw/ empty). PLAN.md written |
| D. safety-evals/ | opens Dec 11, 2026 | CLOSED |

## Counts
- `pipeline/roles.csv`: 92 rows (target 100+). 23 verified on employer pages; 69 from the Simplify / Underclassmen lists (employer page NOT yet verified: all of them are on Workday/iCIMS/Oracle sites that aren't allowlisted). Priority 1: 7.
- Startups: 6 (Simbe, Pattern, Duetti, Nexus Cognitive, Strada-ish, Zoox is a subsidiary). YC board has only SWE interns right now; Wellfound not allowlisted.
- `pipeline/drafts/`: 4 (Tinder, Zoox, ICONIQ, SIG)
- `research/profs.csv`: 40 (target met). Biostat 14, IoES/Geog/AOS 5, Stats & DS 8, CS 6, Econ 4, Comm 3, Poli Sci 2. The 21 added in run 2 have dept from paper affiliations; faculty rank, lab URL and email are UNVERIFIED (dept sites unreachable).
- `research/drafts/`: 3 (McKinnon, Bargagli Stoffi, Guang Cheng)
- `research/blackwell.md`: done from the official page. The mathprograms.org form isn't opened yet.

## Network notes (important for next run)
- Added to the Default env allowlist this run: UCLA math/ph/ioes/career, greenhouse/lever/smartrecruiters APIs, SIG, Jane Street, Citadel Securities, Meta careers, PayPal Workday, JPM careers, OpenAlex, arXiv, workatastartup.
- statistics.ucla.edu and www.cs.ucla.edu fail TLS verification through the proxy. Do NOT disable TLS; try again next run or use another source.
- Still blocked: every other `*.myworkdayjobs.com` tenant (wildcards can't be allowlisted), linkedin, wellfound, ycombinator, mathprograms.org, dsuucla.com, sciences.ugresearch.ucla.edu.
- Meta careers pages render with JS (empty HTML). Citadel Securities returns a bot check (403).
- WebFetch subagents could NOT reach any of these hosts even after the allowlist change. Use curl from Bash.

- Run 2 added: www.ycombinator.com, www.jpmorganchase.com, api.ashbyhq.com, jobs.ashbyhq.com. JPMorgan careers returns 403 (bot block), so JPM Data & AI is still UNVERIFIED.
- GitHub: origin = beckettsas/beck-engine (repo is PUBLIC; Beck was told he may want it private).

## Next run, in order
1. Push roles past 100: look for more ATS-hosted (greenhouse/lever/ashby) DS/analytics roles in Simplify, incl. Off-Season README.
2. Startups: retry YC data-science pages weekly; consider asking Beck to allow wellfound.com.
3. Confirm faculty status/emails for the 21 OpenAlex-sourced profs (try statistics.ucla.edu / cs.ucla.edu again).
4. Dec 11: open safety-evals gate (Inspect scaffold + READING.md + programs list).
