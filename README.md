# Angelina Lok

Data engineer building reliable pipelines and the AI tooling around them.

London / Paris · [LinkedIn](https://www.linkedin.com/in/angelinalok)

**Work:** 4+ years in data engineering at Chattermill (2022–2026; Data Engineer since Dec 2023). I owned ingestion with Airbyte and custom Python connectors, orchestration in Dagster, and tested dbt models on BigQuery for 80+ enterprise clients.

**Open source:** my commit-level upstream triage tool, with a weekly watch for forks, was merged into [ai-job-search-dev/ai-job-search](https://github.com/ai-job-search-dev/ai-job-search/pull/320), a project with about 74k stars.

## Featured projects

- **[runtriage](https://github.com/anjolok1997/runtriage)** diagnoses failed data-pipeline runs: rules first, then a guarded read-only LLM agent with a verifier. On a 24-case synthetic failure set, the rules path gets 19/24 right offline. A local model run (qwen2.5 7B on Ollama) gets 18/24 right and is right with high confidence on 18/24, up from 14/24. It also followed 1 of 3 planted prompt injections, which is the next thing to fix, along with runs on hosted models.

- **[energy-analytics-pipeline](https://github.com/anjolok1997/energy-analytics-pipeline)** is an end-to-end OWID energy pipeline: Python ingestion, tested dbt models on DuckDB/Postgres, Metabase dashboards, and CI that fails on a failing test. [Live dbt docs](https://anjolok1997.github.io/energy-analytics-pipeline/).

- **[ai-job-search-uk](https://github.com/anjolok1997/ai-job-search-uk)** is a UK fork of ai-job-search. I added the Reed, Welcome to the Jungle and Totaljobs portals with tests, plus a UK visa sponsorship check.

## Tech

**At work:** Python, SQL, Airbyte, Dagster, dbt, BigQuery, ClickHouse, PostgreSQL.

**In projects:** DuckDB, Metabase, GitHub Actions, LLM agents, RAG, evals, MCP.
