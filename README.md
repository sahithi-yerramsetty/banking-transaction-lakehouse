# Banking Transaction Analytics Lakehouse (Batch)

## Overview
This project builds an end-to-end **batch** analytics pipeline for banking transactions using a lakehouse-style design:
**Raw → Processed → Curated** layers.

## Tech Stack
- Python (synthetic banking data generator)
- PySpark (ETL)
- AWS S3 (data lake storage)
- AWS Athena (SQL analytics)
- Tableau (dashboards)

## Architecture (High Level)
- **S3 Raw**: daily transaction/customer/merchant files
- **ETL**: transform + validate + write partitioned Parquet
- **Curated**: star schema tables for analytics
- **Athena**: external tables + analytics queries
- **Tableau**: KPI + fraud monitoring dashboards

## Repo Structure
- `data/generator/` synthetic data generator
- `src/etl/` PySpark ETL jobs
- `src/athena_sql/` Athena table DDL + queries
- `docs/` decisions + data dictionary
- `screenshots/` Athena results + Tableau dashboards
