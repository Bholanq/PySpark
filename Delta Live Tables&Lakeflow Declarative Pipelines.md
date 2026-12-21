**DLT (Delta Live Tables)** is a Databricks framework for building, managing, and monitoring **reliable data pipelines** using declarative definitions.

Declarative - You define what to do not how to do? Databricks figures out the .

Jobs when compared to DLT are a kind of Orchestration Framework, Jobs can even orchestrate DLTs
# Core Components

1. Streaming Tables
2. Materialized Views
3. Temporary Views

### Streaming Table

**Streaming Tables in Databricks** are Delta tables designed to process data incrementally as new records arrive, rather than processing the entire dataset repeatedly.

**Using  SQL**

```
CREATE OR REFRESH STREAMING TABLE bronze_customers
AS
SELECT *
FROM STREAM read_files(
    '/Volumes/catalog/schema/volume/customers/',
    format => 'csv'
);
```

**Using Python**

```
from pyspark import pipelines as dp

@dp.table
def bronze_customers():
    return spark.readStream \
        .format("cloudFiles") \
        .option("cloudFiles.format", "csv") \
        .load("/Volumes/catalog/schema/volume/customers/")
```

Here, `@dp.table` creates a streaming table by default when the function returns a streaming DataFrame.

Can also use:
```
@dlt.table(
    name = "demo_stream_table"
)
def demo_stream_table():
    df = spark.readStream.table("holytestcat.silver.sales_enr")
    return df
```

#### Streaming Tables vs Regular Delta Table

A streaming table can be completely replaced by a regular table. eg. Lakeflow automatically manages:

- Checkpoint creation.
    
- Streaming offsets and progress.
    
- Recovery after pipeline restarts.
    
- Streaming state required for processing.

You don't manually specify the checkpoint directory.

The checkpoint is managed as part of the pipeline's internal storage and lifecycle.
Similarly, even schema Evolution is internally managed.

**My takeaway:** This is one of the biggest practical advantages of Streaming Tables. You get incremental processing without having to manually manage checkpoint directories, Auto Loader schema directories, and streaming query lifecycle.
## Materialized Views
- **Regular Delta Table:** Stores data that you explicitly write into it.
- **Materialized View:** Stores the results of a SQL query and refreshes those results when the underlying data changes.

```
@dlt.table(
    name = "demo_mat_view"
)
def demo_mat_view():
    df = spark.read.table("holytestcat.silver.sales_enr")
    return df
```


.read - Batch
.readStream - Streaming 

## Temp Views/Tables

@dlt.view

```
@dlt.view(
    name = "demo_temp_view"
)

def demo_temp_view():
    df = spark.read.table("holytestcat.silver.sales_enr")
    return df

@dlt.view(
    name = "demo_stream_view"
)

def demo_temp_view():
    df = spark.readStream.table("holytestcat.silver.sales_enr")
    return df
```


### By nature we expect the Streaming tables to be append only 
So we use: option("skipChangeCommits", "true")

```
@dlt.table(
    name = "demo_stream_table"
)
def demo_stream_table():
    df = spark.readStream.option("skipChangeCommits", "true")\
    .table("holytestcat.silver.sales_enr")
    return df
```

# DLT WITH AUTOLOADER

Same as using the autoloader is a regular notebook


# DLT APPEND FLOW API

Making a flow a part of append flow you use this decorator:
```
@dlt.append_flow(
	target = ""
)
```

creating a streaming table

```
dlt.create_streaming_table(
    name = "append_table"
)
```

![[Pasted image 20261218160701.png|394]]

```
import dlt
# CREATE STREAMING TABLE

dlt.create_streaming_table(
    name = "append_table"
)

#CREATE FLOW 1
@dlt.append_flow(
    target = "append_table"
)

def flow_1():
    df = spark.readStream.format("cloudFiles") \
        .option("cloudFiles.format", "csv") \
        .load("/Volumes/holytestcat/bronze/autovol/flow1/")
    return df

# CREATE FLOW 2
@dlt.append_flow(
    target = "append_table"
)

def flow_2():
    df = spark.readStream.format("cloudFiles") \
        .option("cloudFiles.format", "csv") \
        .load("/Volumes/holytestcat/bronze/autovol/flow2/")
    return df
```

# DLT AUTO_CDC_FLOW


AUTO_CDC_FLOW is a declarative method used to implement CDC.
It helps you apply INSERTs, DELETEs and UPDATEs Automatically from a streaming source to a target Delta Table.

# [[CDC & UPSERT ]]

# SCD - Slowly Changing Dimension 

A dimension is a table that stores descriptive information about business entities.

`dlt.create_auto_cdc_flow`
### Type 1:
```
import dlt
from pyspark.sql.functions import *

@dlt.table(
    name = "scd1_stg"
)

def scd1_stg():

  return (
    spark.readStream.table("holytestcat.bronze.source")
  )

dlt.create_streaming_table(
    name = "scd1_table"
)
dlt.create_auto_cdc_flow(
    target="scd1_table",
    source="scd1_stg",
    sequence_by=col("processDate"),
    keys= ["product_id"],
    stored_as_scd_type=1
)
```
### Type 2:

The only change is:

 ```
 dlt.create_auto_cdc_flow(
	 stored_as_scd_type=2,
	 except_column_list=["processDate"]
 )
 ```
![[Pasted image 20261218210003.png]]

In type 2 we get some extra columns, __START_AT and __END_AT
-    except_column_list=["processDate"], will exclude that column for comparison otherwise it will create repeating rows
- In case of a upsert/update it will mark the __END_AT for that entry
- ![[Pasted image 20261218210542.png]]

# DLT Expectations 

![[Pasted image 20261218211258.png|335]]

```
import dlt

expectations = {
    "rule1":"product_id IS NOT NULL",
    "rule2":"category IS NOT NULL"
}
@dlt.table(
    name = "expect_table"
)
@dlt.expect_all_or_drop(expectations)
def silver_products():
  return (
    spark.readStream.table("holytestcat.silver.products_enr")
  )
```

# DLT Parameters

`spark.config.get()`

# Triggered v/s Cont Mode
Continuous mode does not run 24/7, it looks out for changes and activates only when there is a change.

# Jobs can be used to Orchestrate your Pipelines 

# @dlt vs @dp

New update has been made to pipelines, dataricks contributed to the Spark 4.1 update and included dlt/dps in their library.

(NO MIGRATION REQUIRED)
import dlt --> from pyspark import pipelines as dp

|Old API (`dlt`)|New API (`dp`)|
|---|---|
|`import dlt`|`from pyspark import pipelines as dp`|
|`@dlt.table`|`@dp.table`|
|`@dlt.view`|`@dp.temporary_view`|
|`dlt.create_streaming_table()`|`dp.create_streaming_table()`|
|`dlt.create_auto_cdc_flow()`|`dp.create_auto_cdc_flow()`|
|`@dlt.expect`|`@dp.expect`|