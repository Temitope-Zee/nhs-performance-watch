# Architecture Sketch

**Project:** NHS Performance Watch

```mermaid
flowchart LR
    A["NHS England website<br/>monthly A&E files"] --> B["Python ingestion<br/>download + load log"]
    B --> C[("Raw layer<br/>Postgres")]
    C --> D["dbt staging<br/>clean names and types"]
    D --> E["dbt snapshot<br/>trust history"]
    D --> F["dbt marts<br/>star schema"]
    E --> F
    F --> G{"dbt tests<br/>quality checks"}
    G -->|pass| H["Power BI dashboard"]
    G -->|fail| X["Pipeline stops<br/>dashboard not refreshed"]
    AF["Airflow<br/>monthly schedule"] -.runs.-> B
    AF -.runs.-> D
```

## Components and the stories they deliver

| Component | What happens there | Stories |
|---|---|---|
| NHS England website | Source of the monthly files | n/a |
| Python ingestion | Downloads each new file and records it in the load log | US-01, US-09 |
| Raw layer | Stores files exactly as downloaded | US-01 |
| dbt staging | Cleans column names and data types | US-07 |
| dbt snapshot | Tracks trust renames and mergers | US-06 |
| dbt marts | Final clean tables for reporting | US-07, US-08 |
| dbt tests | Stops bad data reaching the dashboard | US-02 |
| Airflow | Runs everything automatically each month | US-01 |
| Power BI | Dashboard | US-03, US-04, US-05 |
