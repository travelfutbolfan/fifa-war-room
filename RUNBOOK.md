# Race to 106: runbook

How the dashboard is kept current. Read this first in any new session.

## Where it lives
- **Public site:** this repo, served by GitHub Pages. Data is in `data/*.json`; the page code is `index.html`, `war.js`, `war.css` and `dash-shim.js`. English and Spanish (`?lang=es`).
- **claude.ai artifact copy:** English only, same data.
- Both copies must stay identical. Never edit page code during routine updates.

## Scheduled tasks
- **Race to 106 hourly refresh:** searches for new FIFA election news, applies only changes backed by an opened source, updates both copies, and adds Spanish (`*_es`) fields to new rows in the repo. Once per day it also bumps the "Data as of" row in `data/facts.json` so the date is never more than a day old.
- **Race to 106 daily report:** reads the refresh log and sends a short summary each evening. It changes no data.
- Unconfirmed reports go to `review/pending` for approval; nothing unsourced is published.

## Checking it is working
- The repo's commit list should show an "Update data-as-of date" commit each day, plus a commit for each real change.
- The site's "Data as of" line should show today's date.
- If the date is stale, check that the refresh can push to this repo (the session needs push access).
- Known issue (Dec 8, 2026): scheduled refresh runs have not been able to push here, so the site can fall behind the claude.ai copy. When that happens the refresh sends "Website not updated". The fix is to go to the pinned "Race to 106 — home base" chat and say "sync the site": copy the artifact's associations, events, news and facts data into `data/`, add `*_es` fields for new or changed rows, then commit and push.

## Data notes
- Keep 211 associations and confederation sizes (UEFA 55, CAF 54, AFC 46, CONCACAF 35, OFC 11, CONMEBOL 10).
- Keep every `*_es` field when rewriting rows; the English `facts.congress` value must stay parseable ("18 March 2027").

Created by Danny Navarro, @travelfutbolfan.
