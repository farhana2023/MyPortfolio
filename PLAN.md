# Plan: hospital quality scorecard + portfolio live by Nov 15, 2026

Assumes about 3 hours a day. Deliverables: clean dataset, SQL + Python, 1 Power BI dashboard, case study page, 1-page briefing, live site.

| Dates | Task | Done when |
|---|---|---|
| Oct 21–22 | Download CIHI Indicator Library CSV and Ontario Health ED CSV. Read the readmission and hospital harm definitions. **Check that Ontario rows exist at hospital or corporation level.** | Both files saved; reporting level known |
| Oct 23–26 | Clean in SQL: filter Ontario, keep 3 indicators, match hospital names across sources. Keep a cleaning log. | One tidy table + data dictionary |
| Oct 27–31 | SQL analysis: peer groups, hospitals outside their peers' intervals, trends, hospitals flagged on 2+ indicators. Python for 2 charts. | Query results saved; 3 to 4 findings written as sentences |
| Nov 1–5 | Power BI: page 1 scorecard table, page 2 trends with a hospital filter. | Dashboard published (Power BI free: share screenshots + .pbix on GitHub) |
| Nov 6–9 | Fill in case-study-scorecard.html; write the 1-page briefing. | No `[brackets]` left |
| Nov 10–12 | GitHub repo for the project; create gazisdomain.github.io and upload the site; add resume.pdf. | Site live |
| Nov 13–15 | Buffer. Ask one person to review; fix. Add the link to resume and LinkedIn. | Ready to apply |

## Risks
- Hospital harm may only be published at province level. Fallback: swap in another hospital-level CIHI indicator (check on Oct 21–22).
- Matching hospital names between CIHI (corporations) and Ontario Health (sites) is slow. Budget extra time.
- Power BI free cannot publish to the web publicly; use screenshots and the .pbix file.
