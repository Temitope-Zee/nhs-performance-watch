# Prioritisation

**Project:** NHS Performance Watch
**Methodology:** MoSCoW prioritisation (BABOK v3)

| ID | Story | Priority | Reason |
|---|---|---|---|
| US-01 | Data loaded automatically | Must | Without it, people still download and clean files by hand, which is the main problem. |
| US-02 | Figures passed quality checks | Must | Without quality checks, wrong figures could reach the dashboard and nobody could trust it. |
| US-03 | Trend with 95% standard line | Must | It is the main dashboard view. Without it, Grace goes back to building charts by hand. |
| US-04 | Trust vs regional average | Should | Useful context, but the main questions can still be answered from each trust's own trend. |
| US-05 | Month-on-month change | Could | Already visible on the trend chart. The number and arrow are a nice extra. |
| US-06 | History correct after renames/mergers | Must | Without it, trend charts break when trusts merge, which is a problem named in the problem statement. |
| US-07 | Clean, ready-to-use tables | Must | Everything else is built on these tables. |
| US-08 | Documented definitions | Should | Important for transparency, but the data still works without it. |
| US-09 | Load log | Should | Helps trace errors, but the pipeline still loads data without it. |

## Won't have (this phase)
- RTT waiting times data (stretch goal)
- Patient-level data (only published aggregate data is used)
- Forecasting future performance

## Summary
- Must: US-01, US-02, US-03, US-06, US-07
- Should: US-04, US-08, US-09
- Could: US-05
