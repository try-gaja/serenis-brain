---
status: emergent
scope: company
description: "Learnings and rejected patches for scout"
last-reviewed: 2026-11-22
tags: [skills, memory, learning]
related: []
---

# scout, memory

Third leg of the skill folder. Read at stop 0 of every run, written only on one of the three triggers: an operator correction, a STOP record, or a lesson the skill did not carry before. A run that produces none of them writes nothing.

## Tool ledger

Which tool answered which kind of page, and what failed to render. Read at stop 0 and written at stop 5, so a run does not rediscover it.

| Date | Variant | Page kind | Tool that answered | Failed renders |
|---|---|---|---|---|
| 2026-12-01 | company | business pages, b2b landings, llms.txt, press, FAQ, prices | curl -sL raw HTML on server-rendered pages; Firecrawl search for releases and interviews; the LinkedIn About as a data record | GlobeNewswire 403, read from the search excerpt; Exa 429 at the open |
| 2026-12-01 | competitors | the three competitors' company pages, two comparison posts, Wikipedia, funding releases | curl raw HTML; Firecrawl search for funding and EAPs | Trustpilot pages, 196 characters |
| 2026-12-01 | audience | case studies, logo strip file names, clients' own pages, the Ashby board | curl; Exa search; Firecrawl search and jobs_search | one job board page, 410 |
| 2026-12-01 | voice | stylesheets, the brandbook PDF in the press kit's Drive folder, company and founder posts | curl and one PDF download; Firecrawl branding and search | none; founders' profiles behind the login wall |
| 2026-12-01 | audience deep | HR job ads, welfare surveys, tax and privacy rules at the official source | Firecrawl search and jobs_search; Exa search; curl and pdftotext on the Welfare Index PMI report | Reddit threads, excerpts only; the Edenred Osservatorio page, no text |
| 2026-12-01 | narrative | business pages, b2b landings, the ROI calculator's JavaScript bundle, Trustpilot, Meta and LinkedIn ad libraries | curl; Firecrawl search and scrape; Chrome for the ad libraries | Playwright held by another chat; the Trustpilot star split and the calculator's FAQ did not render |

## Learnings

_(empty)_

## Rejected patches

_(empty)_

## STOP records

_(empty)_
