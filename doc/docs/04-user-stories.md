
## Acceptance criteria

**Methodology:** Given / When / Then (Gherkin format)

| ID | Acceptance criteria |
|---|---|
| US-01 | **Given** a new monthly file is published, **when** the scheduled pipeline runs, **then** that month's rows appear in the database. **Given** a month is already loaded, **when** the pipeline runs again, **then** no duplicate rows are created. |
| US-02 | **Given** a row where "seen within 4 hours" is more than total attendances, **when** tests run, **then** the test fails and the dashboard is not refreshed. **Given** any percentage, **then** it is between 0 and 100. |
| US-03 | **Given** I select a trust, **when** I open the trend page, **then** I see its monthly % seen within 4 hours with a line at 95%. |
| US-04 | **Given** I select a trust, **when** I open the regional page, **then** I see the trust's % within 4 hours next to its region's average for the same months. |
| US-05 | **Given** I select a trust and month, **when** I view the page, **then** I see the change from the previous month, marked up or down. |
| US-06 | **Given** a trust's name changes in a new file, **when** the load runs, **then** the old record gets an end date and a new current record is created. |
| US-07 | **Given** the final tables, **when** I query them, **then** column names are the same for every month and no manual cleaning is needed. |
| US-08 | **Given** the data dictionary, **when** I look up any column in the final tables, **then** it has a description, and every calculated field shows its formula. |
| US-09 | **Given** any loaded month, **when** I check the load log, **then** I can see the source file, the date it was loaded and its file hash. |
