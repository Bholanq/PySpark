Lakehouse Federation is a Databricks feature that allows you to query data residing in external databases and data platforms directly from Databricks without physically copying or ingesting that data into your Databricks environment(ie. storing that data in YOUR cloud provider).

- Read-only

The **federated catalogs** are called **foreign catalogs** and tables are called **foreign tables**.

There are 2 types of federations:

If you use federation, queries depend on the external database's compute resources, network connectivity and supported query pushdown.

If you ingest the data into Databricks Delta tables, you can:

- Optimize data layout using clustering.
- Use Delta Lake features.
- Cache frequently accessed data.
- Run large-scale transformations using Spark.
- Avoid repeatedly querying the external source.

For example, suppose you receive:
- CSV files from one vendor.
- JSON files from another vendor.
- Claims data from Redshift.
- API data from external applications.
In Databricks, you can combine these sources, perform complex transformations, apply data quality checks and build curated Delta tables.