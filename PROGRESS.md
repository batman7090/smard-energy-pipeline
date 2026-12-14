# Progress Log

Mentored build of an end-to-end pipeline on German electricity market data (SMARD / Bundesnetzagentur).
This file is the hand-off point between sessions: read it first, then continue at **Next step**.

## Target architecture

SMARD API → Python producer → Kafka → PySpark Structured Streaming → GCS (bronze)
→ BigQuery (raw / clean / business) → dbt (silver + gold) → XGBoost forecast
Orchestration: Airflow. Monitoring: Grafana. BI: Looker Studio. CI: GitHub Actions.
Local: Kafka, Spark, Airflow, Grafana (Docker Compose). Cloud: GCS + BigQuery only (with budget alert).

## Roadmap

| # | Step | Status |
|---|------|--------|
| 1 | Repo skeleton (uv, src layout, tests) + docker-compose with Kafka in KRaft mode | in progress |
| 2 | Explore the SMARD API, write a typed client | todo |
| 3 | Kafka producer: replay SMARD readings as a live stream | todo |
| 4 | PySpark Structured Streaming: parse, validate, time zones, gaps | todo |
| 5 | GCP setup: project, budget alert, service account, GCS bronze bucket | todo |
| 6 | Spark → GCS bronze sink | todo |
| 7 | BigQuery raw tables loaded from GCS | todo |
| 8 | dbt Core: silver + gold models with tests | todo |
| 9 | Airflow: batch DAGs | todo |
| 10 | XGBoost next-day forecast + daily retraining DAG | todo |
| 11 | Grafana: Kafka lag + job health | todo |
| 12 | Looker Studio business dashboard | todo |
| 13 | GitHub Actions: CI + daily data refresh | todo |
| 14 | README, architecture diagram, polish for portfolio | todo |

(The roadmap may change as we go.)

## Done

_Nothing yet._

## Next step

**Step 1**: repo skeleton with uv + docker-compose running Kafka in KRaft mode.

## Decisions & notes

- Python tooling: uv (`uv add`, `uv run`).
