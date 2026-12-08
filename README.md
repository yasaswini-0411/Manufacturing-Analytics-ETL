# Manufacturing Analytics ETL

An end-to-end manufacturing data engineering project built with **Databricks**, **PySpark**, **Auto Loader**, and **Lakeflow Spark Declarative Pipelines**.

## Pipeline architecture

The project follows a Medallion Architecture:

- **Bronze:** Ingests four CSV sources with Auto Loader and adds ingestion metadata, including the ingestion timestamp and source file path.
- **Silver:** Cleans and standardizes fields, converts data types, checks duplicate keys, validates business rules, and separates valid records from rejected records. Rejected records include a rejection timestamp.
- **Gold:** Produces aggregated analytics views for production, machine performance, quality, and downtime.

## Source data

The Bronze pipeline expects these CSV files in the configured Unity Catalog Volume landing path:

- `machines.csv`
- `production.csv`
- `quality_inspections.csv`
- `machine_downtime.csv`

The current source path is configured in `transformations/Bronze_manufacturing.py`:

```text
/Volumes/manufacturing/manufacturing_schema/landing/
```

Update this constant to match your Databricks environment before running the pipeline.

## Gold analytics views

| View | Purpose |
|---|---|
| `gold_daily_production` | Daily production totals by factory and product, including output versus ideal percentage |
| `gold_machine_performance` | Production and performance metrics by machine |
| `gold_quality_analysis` | Inspected, defective, and good units with defect-rate percentage |
| `gold_downtime_analysis` | Downtime minutes and event counts by machine and downtime reason |

## Repository structure

```text
.
└── transformations/
    ├── Bronze_manufacturing.py
    ├── silver_manufacturing_sdp.py
    ├── gold_daily_production.py
    ├── gold_machine_performance.py
    ├── gold_quality_analysis.py
    └── gold_downtime_analysis.py
```

## Running in Databricks

1. Place the four source CSV files in the configured landing Volume.
2. Add the Python files under `transformations/` to a Databricks Lakeflow Spark Declarative Pipelines (SDP) pipeline.
3. Confirm the catalog, schema, Volume path, and pipeline settings for your workspace.
4. Run the pipeline and inspect the Bronze, Silver, rejected-record, and Gold datasets.

The code uses the Databricks `pyspark.pipelines` API and is intended to run in a compatible Databricks environment; it is not a standalone local PySpark script.

## Notes

- The exported project currently contains transformation code only.
- Dashboard assets, source CSV data, and automated test implementations are not included in this repository yet.
