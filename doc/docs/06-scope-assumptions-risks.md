# Scope, Assumptions, Constraints and Risks

**Project:** NHS Performance Watch
**Methodology:** BABOK v3, Strategy Analysis (Define Change Strategy, Assess Risks)

## In scope
- NHS England monthly A&E data at trust level
- At least 3 years of history
- Automatic monthly loading
- Data quality checks
- Power BI dashboard

## Out of scope
- Patient-level data
- Other NHS datasets (RTT waiting times is a stretch goal)
- Forecasting
- Cloud hosting

## Assumptions
| ID | Assumption | How I will check it |
|---|---|---|
| A1 | NHS England keeps publishing the files monthly | Look at the statistics page |
| A2 | Trust codes stay the same even when names change | Compare codes across years |
| A3 | Published figures can be revised later | Check the revisions note on the statistics page |

## Constraints
- Free tools only
- Runs on my own laptop
- Limited time each week
- Public data only

## Risks
| ID | Risk | Plan |
|---|---|---|
| R1 | File layout changes again | Keep raw data as-is and fix column names in one place |
| R2 | Download links change | Keep links in a config file and get alerted if a download fails |
| R3 | Trust mergers make trends misleading | Track trust history (US-06) |
| R4 | Adding extras before the basics are done | Finish all Must stories before any stretch goal |
