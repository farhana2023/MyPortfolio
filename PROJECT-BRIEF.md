# Ontario hospital quality scorecard: project brief

## Deliverables
| # | Deliverable | Done when |
|---|---|---|
| 1 | Clean dataset (`scorecard.csv`) + data dictionary | One row per hospital, year, indicator; every column defined |
| 2 | Cleaning log | Every filter, fix and row count written down |
| 3 | SQL scripts (`01_load.sql`, `02_clean.sql`, `03_analysis.sql`) | Re-running them rebuilds the results |
| 4 | Power BI dashboard (2 pages) + screenshots | Page 1 scorecard, page 2 trends with a hospital filter |
| 5 | Case study page (`case-study-scorecard.html`) | No `[brackets]` left |
| 6 | One-page briefing (PDF) | A manager can read it in 2 minutes |
| 7 | GitHub repo with README | Links to data sources, scripts, screenshots |

## Data
| Source | Indicator | Use |
|---|---|---|
| CIHI Indicator Library CSV | All Patients Readmitted to Hospital (30-day) | Outcomes |
| CIHI Indicator Library | In-Hospital Sepsis (risk-adjusted rate) | Patient safety (Hospital Harm is not in the file) |
| CIHI Indicator Library | Total Time Spent in ED for Admitted Patients (90th percentile, hours) | Access |

**Checked 2026-10-27 against the real file.** All three are in one file at **Corporation** level for about 65 Ontario hospital corporations, so no cross-source name matching is needed. Ontario extract: `data/cihi_ontario_5_indicators.csv` (also has HSMR and ALC % as optional extras).

Columns: Place or organization, Region, Reporting level, Indicator, Time frame, Metric, Main metric, Metric value, Confidence interval lower/upper limit.

Keep: Ontario, Reporting level = Corporation, Main metric = Yes, fiscal years 2021–22 to 2025–26 (the years all 3 share). Note: Metric value is text with commas; convert to a number. ED time has no confidence interval.

## Analysis
1. **Current snapshot:** each hospital's rate for the latest year on all 3 indicators.
2. **Peer comparison:** group by peer group (teaching, large community, small). Flag hospitals whose confidence interval does not overlap the Ontario average.
3. **Trend:** change over 3 to 5 years; which hospitals improved or worsened most.
4. **Multiple flags:** hospitals flagged on 2 or more indicators. This is your headline finding.
5. **Relationship check (optional):** do hospitals with longer ED times also have higher readmission? Report as association, not cause.

## Not in scope
- Recalculating risk-adjusted rates (needs patient-level data you do not have).
- Explaining *why* a hospital is an outlier. Say what the data shows and what you would need to find out more.
