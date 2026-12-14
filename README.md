# SMARD Energy Data Pipeline

End-to-end data pipeline on real German electricity market data from [SMARD](https://www.smard.de) (Bundesnetzagentur): generation by source, consumption and day-ahead prices, streamed, processed, modelled and forecast.

## Architecture
<!-- add diagram: docs/architecture.png -->
SMARD API → Python producer → Kafka → Spark Structured Streaming → GCS (bronze) → BigQuery → dbt (silver/gold) → Looker Studio
Orchestration: Airflow · Monitoring: Grafana · ML: XGBoost forecast · CI/CD: GitHub Actions

## Tech stack
| Layer | Tool |
|---|---|
| Ingestion | Python (uv) + Kafka |
| Processing | PySpark Structured Streaming |
| Storage / Warehouse | Google Cloud Storage, BigQuery |
| Modelling | dbt Core |
| Orchestration | Airflow |
| ML | scikit-learn / XGBoost |
| Dashboards | Looker Studio, Grafana |
| Deployment | Docker Compose, GitHub Actions |

## Quickstart
```bash
git clone <repo-url> && cd smard-data-pipeline
uv sync
docker compose up -d
uv run python -m ingestion.producer
```

## Project structure
```
ingestion/     # SMARD API client + Kafka producer
processing/    # Spark jobs
dbt/           # silver and gold models
airflow/dags/  # orchestration
ml/            # forecasting
docs/          # diagrams
```

## Data source
SMARD data © Bundesnetzagentur | SMARD.de, licensed CC BY 4.0.

## Results
- Live dashboard: _coming soon_
- Demo video: _coming soon_

## Status
- [ ] Ingestion (Kafka)
- [ ] Spark processing
- [ ] GCS + BigQuery
- [ ] dbt models
- [ ] Airflow + forecast
- [ ] Dashboards + CI/CD