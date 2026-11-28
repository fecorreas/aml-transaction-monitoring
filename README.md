# AML Transaction Monitoring

- **Problem:** Rule-based transaction monitoring in banks creates too many false alerts, and analysts lose time reviewing them.
- **Question:** How much can false alerts be reduced by tuning thresholds, and how much detection is lost?
- **Data:** AMLGentex (sweden_100K_easy), a synthetic dataset with 7.8 million transactions and labelled suspicious activity.
- **Tools:** DuckDB for storage, dbt for the rules and metrics, Power BI for the dashboard.
- **Status:** Work in progress.