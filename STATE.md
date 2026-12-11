# STATE (updated 2026-12-11, run 4)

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
- `pipeline/roles.csv`: **107 rows**. Run 4 (12-11): NFL league 2027 undergrad internships posted 12-09 (CA + NY; deadline Dec 22; 2028-only), added. DriveWealth closed. Live re-check of all ATS rows done.
- (run 3) 105 rows (target met). 34 re-checked live on employer ATS APIs on 2026-12-08. Closed: Pareto Health, Pattern. Veeam re-check blocked (EU Greenhouse host not allowlisted). Priority 1: 9 (added Riot, PrizePicks).
- New 12-08: Riot DE (closes Jan 4, 2028-only), PrizePicks DS (spring), HRT DS, Intuitive PA&DS, Fanatics PM Seattle, Tactile Medical, iCapital (both grad years), DriveWealth, Horizon3.ai (AI security), Xometry, Octaura, Addepar, TerraPower.
- Startups: 7 open (Simbe, Duetti, Nexus Cognitive, Horizon3.ai, Strada-ish…) + Strix (warm, unposted; tracked privately).
- `pipeline/drafts/`: 5 (Tinder, Zoox, ICONIQ, SIG, NFL). More drafts naming real contacts are in `private/` (gitignored).
- `research/profs.csv`: 40. On 12-08, 13 of the 21 OpenAlex-sourced faculty were re-checked (UCLA is a last-known institution, with 2025-26 papers). 4 OpenAlex identity mismatches flagged: Yuhua Zhu, Eran Halperin, Jiale Han, Andres Santos (priority set to 3 until manually checked).
- Run 4: Yuhua Zhu's identity resolved (UCLA, RL/stochastic optimization; priority back to 2). Eran Halperin, Jiale Han and Andres Santos are still UNVERIFIED.
- `research/drafts/`: 3. `research/blackwell.md`: done.
- `private/recruiting/`: Beck's recruiting-brief deliverables + LinkedIn findings (NOT in git; the repo is public). If the container resets, they're lost: Beck has copies.

## Network notes (important for next run)
- Added to the Default env allowlist this run: UCLA math/ph/ioes/career, greenhouse/lever/smartrecruiters APIs, SIG, Jane Street, Citadel Securities, Meta careers, PayPal Workday, JPM careers, OpenAlex, arXiv, workatastartup.
- statistics.ucla.edu and www.cs.ucla.edu fail TLS verification through the proxy. Do NOT disable TLS; try again next run or use another source.
- Still blocked: every other `*.myworkdayjobs.com` tenant (wildcards can't be allowlisted), linkedin, wellfound, ycombinator, mathprograms.org, dsuucla.com, sciences.ugresearch.ucla.edu.
- Meta careers pages render with JS (empty HTML). Citadel Securities returns a bot check (403).
- WebFetch subagents could NOT reach any of these hosts even after the allowlist change. Use curl from Bash.

- Run 2 added: www.ycombinator.com, www.jpmorganchase.com, api.ashbyhq.com, jobs.ashbyhq.com. JPMorgan careers returns 403 (bot block), so JPM Data & AI is still UNVERIFIED.
- GitHub: origin = beckettsas/beck-engine (repo is PUBLIC; Beck was told he may want it private).

## Next run, in order
0. **Mon Dec 14 run: open the safety-evals gate.** (The Thu Dec 10 run fired at 5:37pm PT on Dec 10, before the gate date, so it stayed closed.)
0b. UCLA undergrad research site redirects to sciences.ugresearch.ucla.edu, which isn't allowlisted. Don't probe alternates.
1. Push roles past 100: look for more ATS-hosted (greenhouse/lever/ashby) DS/analytics roles in Simplify, incl. Off-Season README.
2. Startups: retry YC data-science pages weekly; consider asking Beck to allow wellfound.com.
3. Confirm faculty status/emails for the 21 OpenAlex-sourced profs (try statistics.ucla.edu / cs.ucla.edu again).
4. Dec 11: open safety-evals gate (Inspect scaffold + READING.md + programs list).
