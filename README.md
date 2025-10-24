# AI-Powered Customer Demand Forecasting Platform

This repo implements an end-to-end forecasting system:
- Synthetic data generation for multi-region, multi-product demand with covariates.
- Airflow ETL to Postgres / Azure SQL.
- Feature engineering with lags and moving averages.
- SARIMAX + Gradient Boosting models per region-product.
- Rolling 28-day forecasts with confidence bounds.
- Metrics (MAE, MAPE, RMSE).
- Power BI-ready tables.

## Run locally
1. docker-compose up -d
2. Open Airflow at http://localhost:8080
3. Trigger DAG `demand_forecasting_etl`
4. Connect Power BI to Postgres (schema ops_demand) and build visuals.

## Switch to Azure SQL
- Set storage.target in config/config.yaml to `azure_sql`
- Provide AZURE_SQL_CONN_STR in environment
- Ensure ODBC Driver 18 installed in your runtime

## Notes
- Horizon and model parameters configurable via config/config.yaml.
- Replace synthetic generation with your ERP/POS extracts in `extract.py`.
- For stronger seasonality, consider adding monthly promo calendars and richer holiday datasets.
