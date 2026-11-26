<!-- readme-art:start -->
<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/hero-dark.svg">
  <img src="assets/readme/hero-light.svg" width="100%" alt="HSI ETL Pipeline: Pulls Hang Seng Index daily history from 2006 onward, cleans it and bulk-loads it into a Postgres warehouse for analysts.">
</picture>

<img src="https://img.shields.io/badge/status-shipped-f59e0b?style=for-the-badge&labelColor=05070a" alt="status: shipped"> <img src="https://img.shields.io/badge/source-Yahoo%20Finance-f59e0b?style=for-the-badge&labelColor=05070a" alt="source: Yahoo Finance"> <img src="https://img.shields.io/badge/db-PostgreSQL-f59e0b?style=for-the-badge&labelColor=05070a" alt="db: PostgreSQL">

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/stats-dark.svg">
  <img src="assets/readme/stats-light.svg" width="100%" alt="2006 first trading day loaded; 1d daily bars; SSL required to the warehouse">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/flow-dark.svg">
  <img src="assets/readme/flow-light.svg" width="100%" alt="How it works: Extract → Transform → Load → Serve">
</picture>

<p align="center"><img src="https://skillicons.dev/icons?i=python,postgres&theme=dark" alt="Built with: python, postgres"></p>
<!-- readme-art:end -->

## About

An ETL job that keeps a Postgres warehouse stocked with daily Hang Seng Index (`^HSI`) history, so analysts can query clean data instead of re-downloading it.

## How it works

1. **Extract**: download daily bars from Yahoo Finance with `yfinance`, from 2006-01-01 to today.
2. **Transform**: tidy the columns and types with pandas, and log a summary of the last few business days.
3. **Load**: bulk insert with `psycopg2.extras.execute_values` over an SSL connection.

The table definitions are in `create_database.sql`.

## Run it

```bash
pip install -r requirements.txt
# .env: DB_HOST, DB_PORT, DB_NAME, DB_USER, DB_PASSWORD
python ETLpipeline.py
```
