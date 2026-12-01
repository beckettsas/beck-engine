# STATE (updated 2026-12-01, run 1)

**Beck's expected graduation term:** _FILL IN (THIS_WEEK #1)_. This decides eligibility for many roles.

## Gates
| Workstream | Gate | Status |
|---|---|---|
| A. pipeline/ | open | ACTIVE |
| B. research/ | open | ACTIVE |
| C. waterpolo/ | opens when Beck pushes BSA code/data to `waterpolo/raw/` | CLOSED (raw/ empty). PLAN.md written |
| D. safety-evals/ | opens Dec 11, 2026 | CLOSED |

## Counts
- `pipeline/roles.csv`: 90 rows (target 100+). 21 verified on the employer's own page this run. 69 sourced from the Simplify / Underclassmen GitHub lists (fetched), employer page NOT yet verified. Priority 1: 7.
- Startups: ~2 (target ~20). Wellfound / YC were unreachable this run; workatastartup.com is now allowed.
- `pipeline/drafts/`: 4 (Tinder, Zoox, ICONIQ, SIG)
- `research/profs.csv`: 19 (target 40+). Biostat 14, IoES/Geog/AOS 5. Stats-dept primary: Dai, McKinnon (+Banerjee joint).
- `research/drafts/`: 3 (McKinnon, Bargagli Stoffi, Guang Cheng)
- `research/blackwell.md`: done from the official page. The mathprograms.org form isn't opened yet.

## Network notes (important for next run)
- Added to the Default env allowlist this run: UCLA math/ph/ioes/career, greenhouse/lever/smartrecruiters APIs, SIG, Jane Street, Citadel Securities, Meta careers, PayPal Workday, JPM careers, OpenAlex, arXiv, workatastartup.
- statistics.ucla.edu and www.cs.ucla.edu fail TLS verification through the proxy. Do NOT disable TLS; try again next run or use another source.
- Still blocked: every other `*.myworkdayjobs.com` tenant (wildcards can't be allowlisted), linkedin, wellfound, ycombinator, mathprograms.org, dsuucla.com, sciences.ugresearch.ucla.edu.
- Meta careers pages render with JS (empty HTML). Citadel Securities returns a bot check (403).
- WebFetch subagents could NOT reach any of these hosts even after the allowlist change. Use curl from Bash.

## Next run, in order
1. Re-verify the Simplify rows on reachable hosts (greenhouse/lever) and add 10+ rows to pass 100.
2. Find ~18 startups via workatastartup.com.
3. CS ML / AI-safety faculty (cs.ucla.edu blocked by TLS; try OpenAlex by UCLA + topic), econ, comm/polisci, more Stats → 40+.
4. JPMorgan Data & AI: careers.jpmorgan.com is now allowed. Get the class-year rules and sophomore pipeline.
