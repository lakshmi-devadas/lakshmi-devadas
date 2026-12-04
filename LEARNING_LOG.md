# Learning Log

One entry per learning session. Newest at the top. Keep each entry short: what you did, what clicked, what's next.
The README shows the latest 5 headings automatically — keep the heading format exactly `## YYYY-MM-DD — Title`.

---
## 2026-12-04 — Deployed relay-coordination-calc on Streamlit
- Published the relay coordination app at relay-coordination.streamlit.app
- Deploy failed with "no admin permissions": Streamlit was linked to an old GitHub account on my work email, not this one. Fixed by signing in through the right account and deleting the old one
- Learned to keep personal portfolio accounts on a personal email, never a work one
- Wrote up what the app taught me: the worst CTI margin can sit far below maximum fault, and 20 × Is saturation changes the grading
- Next: scl-parser (IEC 61850 SCD → Excel inventory)

## 2026-11-03 — Git, GitHub Actions and a broken push
- Pushed three repos with Git GUI; learned the difference between local commits and the remote
- A GitHub Action failed with "rejected (fetch first)" because the bot had pushed first; fixed with `git pull --rebase`
- Next: relay-coordination-calc (IEC 60255 IDMT curves)
## 2026-11-01 — Set up GitHub profile and portfolio
- Created profile README and GitHub Pages site
- Added a daily GitHub Action that refreshes the README from this log and my latest repos
- Shipped `grid-loadflow-lab`: N-1 contingency screening on IEEE 14-bus with pandapower
