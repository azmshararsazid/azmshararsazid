# A Z M Sharar Sazid

**GIS Fellow, Research Foundation of CUNY, placed at NYC Office of Technology and Innovation.** Based in the Bronx, NY.

I work on spatial data engineering with Python, SQL, and cloud, building citywide GIS data and data platforms around one subject I know well: **how New York moves**. B.S. with Honors in Computer Science and Information Security (John Jay College, 4.0).

## Projects

### NYC Transit Data Platform

- [**Subway Entrance Change Pipeline**](https://github.com/azmshararsazid/subway-entrance-pipeline): Batch ETL that tracks every change to subway entrances, matching the unkeyed points spatially with the Hungarian algorithm. Python, GeoPandas, DuckDB, Airflow, pytest.
- **Subway Pipeline on AWS**: Serverless version of the entrance pipeline, deployed with Terraform: Iceberg tables, least-privilege IAM, alerts, cost guardrails. Lambda, S3, Glue, Athena, EventBridge, Terraform. *(repo coming soon)*
- **Subway Ridership Lakehouse**: Incremental monthly ingestion into a partitioned Parquet lake with a data contract, dbt incremental models, H3 hexagons, and anomaly detection. Parquet, dbt, DuckDB, H3, Leaflet. *(repo coming soon)*
- [**Bus Bunching Detector**](https://github.com/azmshararsazid/nyc-bus-bunching-stream): Real-time stream processing of bus GPS: event-time watermarks, late and duplicate handling, map matching, stop-passage interpolation, bunching alerts, live state in Redis. Kafka/Redpanda, Redis GEO, Docker Compose, Shapely.
- **Subway Accessibility (dbt)**: Warehouse modeling of how far riders who need an elevator must go when their station isn't accessible. dbt, DuckDB, pyproj, SCD2 snapshot. *(repo coming soon)*
- **Transit Spatial API**: Nearest, radius, and bounding-box queries on an R-tree index, returning GeoJSON. FastAPI, Shapely STRtree, Docker. *(repo coming soon)*
- **Cloud-Native Elevation Pipeline**: Rasters the modern way: COG, STAC catalog, catalog-driven sampling to flag low-lying stations. rasterio, rio-cogeo, pystac, GeoParquet. *(repo coming soon)*

### Public Risk Analytics

- **NYC Flash Flood Risk**: Where people are at risk when it pours, how deep and how fast it gets, whether official maps cover it, and where the next sensors should go. Exposure-adjusted frequency, credibility, extreme value theory, maximal covering location. *(repo coming soon)*
- **Subway Elevator Reliability**: If a wheelchair user's trip needs three elevators, what are the odds all three work, and which repairs help the most riders? Poisson GLM, credibility forecasting, series-parallel reliability, expected-loss ranking. *(repo coming soon)*

### Industry Project

- [**Insurance Claims Data Warehouse**](https://github.com/azmshararsazid/insurance-claims-warehouse): Claims platform for a synthetic insurer: Kimball star schema with all three fact types, SCD2, PII tokenized before load with an encrypted vault, role-based access, row-level security, masking, audited detokenization, and access requests reviewed as code. dbt, DuckDB, Snowflake, Python, cryptography.

## Skills

Python, SQL, dbt, DuckDB, Airflow, Kafka/Redpanda, GeoPandas, Shapely, H3, rasterio, AWS, Terraform, Snowflake, Docker.
