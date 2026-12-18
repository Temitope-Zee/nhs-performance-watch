# NHS Performance Watch

An automated, tested data pipeline for NHS England monthly A&E performance data, built using a full business analysis lifecycle before any code was written.

**Status:** Step 1 (Discovery) complete. Step 2 (Data profiling) in progress.

## Business problem
A&E performance data is spread across many monthly files, with layouts and trust names that change over time. This wastes analysts' time, risks errors in reported figures, and makes long-term trends hard to see.

## Discovery documents
| Document | Methodology |
|---|---|
| [Problem statement](docs/01-problem-statement.md) | BABOK v3, Strategy Analysis |
| [Stakeholder analysis](docs/02-stakeholders.md) | Power/Interest grid |
| [Personas](docs/03-personas.md) | Proto-personas |
| [User stories and acceptance criteria](docs/04-user-stories.md) | INVEST, Given/When/Then |
| [Prioritisation](docs/05-prioritisation.md) | MoSCoW |
| [Scope, assumptions and risks](docs/06-scope-assumptions-risks.md) | BABOK v3, Assess Risks |
| [Architecture sketch](docs/07-architecture.md) | Mermaid flowchart |

## Planned tech stack
Python, PostgreSQL, dbt, Apache Airflow, Docker, GitHub Actions, Power BI
