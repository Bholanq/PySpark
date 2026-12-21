Autoloader is a feature used to efficiently and incrementally load data from cloud storage to databricks, best for when files keeps arriving continuously.  It is best for building streaming pipelines with manually tracking arriving files.

Databricks Auto Loader supports two file discovery mechanisms:

1. **Directory Listing (List Mode):** Periodically scans the source directory to identify newly added files.
    
2. **File Notification Mode:** Uses cloud storage event notifications (such as AWS SQS, Azure Event Grid, or Google Cloud Pub/Sub) to detect newly arriving files.

# Idempotency 

- Exactly once
The data is processed exactly once, if new data arrives the old data is not processed again.

how?
#### RocksDB
As new data arrives their metadata is stored in a scalable key-value store(RocksDB) at the checkpoint location of your Auto Loader Pipeline. It ensure that each files is processes exactly once

# Schema Inference 
When autoloader reads data for the first time, it infers the schema by reading up 50 GBs or 100 files, whichever comes first. It then saves this file in a "__schemas " in folder in a specified location of CloudFiles.schemaLocation, so it can keep track of any schema changes over time.

# Schema Evolution 
	Auto Loader also check for new columns while processing your data, if it find finds any it stops the stream and throws an UnknownFieldException. But before this happens the Auto Loader performs a Schema Inference in the lastest Micro-Batch of data and updates the schema Location by adding the new columns at the end. It keeps the data types of the remaining columns to be the same.

# Architechture
![[Pasted image 20261110104613.png|432]]

# Code
Stream reading Query
```
df = spark.readStream.format("cloudFiles")\
    .option("cloudFiles.format", "csv")\
    .option("cloudFiles.schemaLocation", "/Volumes/holytestcat/bronze/autovol/destination/checkpoint/")\
    .option("cloudFiles.schemaEvolutionMode", "rescue")\
        .load("/Volumes/holytestcat/bronze/autovol/raw/")
```

There's two schemaEvolutionModes:
1. addNewColunm - the writeStream col must have option(mergeSchema,True) - DEFAULT
2. rescue - Stores all the new columns as Key Value Pairs

Stream Writing Query

```
query = df.writeStream\
    .format("delta")\
    .option("checkpointLocation", "/Volumes/holytestcat/bronze/autovol/destination/checkpoint/")\
    .outputMode("append")\
    .trigger(once = True)

```

`query.start("/Volumes/holytestcat/bronze/autovol/destination/data/")`
- Creates delta files
`query.toTable("TablePath")`
- Writes to table

#### In order to display the data you go to the folder and not the individual parquet parts since the folder represents the written data as a whole: 

```
display(spark.read.format("delta")\
    .load("/Volumes/holytestcat/bronze/autovol/destination/data/"))
```

#### You need to re-run the ReadStream query in order for schemaEvolution to work.
Will look something like:
![[Pasted image 20261119073738.png|263]]

By **default, Auto Loader behaves differently depending on the file format**. The statement that "Auto Loader infers everything as `STRING`" is **true for text-based formats like CSV, JSON, and XML**, but **not for self-describing formats like Parquet and Avro**.

Here's the breakdown.

|File Format|Default Schema Inference|
|---|---|
|CSV|**All columns as `STRING`** by default|
|JSON|**All fields as `STRING`** by default|
|XML|**All fields as `STRING`** by default|
|Parquet|Uses the types stored in the Parquet file|
|Avro|Uses the types stored in the Avro schema|
|ORC|Uses the types stored in the ORC file|

# COPY INTO

```
COPY INTO catalog.schema.target_table
FROM 's3://my-bucket/source/'
FILEFORMAT = CSV
FORMAT_OPTIONS (
    'header' = 'true',
    'inferSchema' = 'true'
)
COPY_OPTIONS (
    'mergeSchema' = 'true'
);
```

Both **Auto Loader (**`.toTable()`**)** and `COPY INTO` are used to incrementally ingest files from cloud storage (S3, ADLS, GCS) into Delta tables in Databricks.

- **Auto Loader:** A scalable, continuously running or scheduled ingestion mechanism designed for evolving file sources.
- **COPY INTO:** A SQL-based, incremental, idempotent file-loading command designed for relatively straightforward batch ingestion.

The biggest difference is that Auto Loader is built around **Structured Streaming**, whereas `COPY INTO` is a **batch SQL ingestion operation**.

- **COPY INTO** has an advantage when it comes to file re-processing, which is harder via the autoloader route.




## **3. Side-by-side comparison**

| Feature                     | Auto Loader (`.toTable()`)                          | `COPY INTO`                            |
| --------------------------- | --------------------------------------------------- | -------------------------------------- |
| Execution                   | Structured Streaming                                | Batch SQL                              |
| Incremental ingestion       | Yes                                                 | Yes                                    |
| Continuous ingestion        | Yes                                                 | No                                     |
| File tracking               | Streaming checkpoint                                | Internal ingestion history             |
| Exactly-once processing     | Supported with checkpointing and Delta sink         | Idempotent file loading                |
| Schema inference            | Supported                                           | Supported                              |
| Schema evolution            | Advanced support                                    | Supported with `mergeSchema`           |
| Rescued data column         | Supported                                           | Not supported                          |
| Large-scale ingestion       | Designed for millions of files                      | Better suited to moderate file volumes |
| Reprocessing selected files | More involved; requires checkpoint/state management | Easier using `FILES` and `force`       |
| API support                 | Python, Scala, SQL APIs                             | SQL                                    |
| Scheduling                  | Continuous or scheduled (`availableNow`)            | Scheduled batch jobs                   |
| Target storage              | Delta table containing Parquet files                | Delta table containing Parquet files   |
| Best suited for             | Scalable, evolving data pipelines                   | Simple, periodic file ingestion        |