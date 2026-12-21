# Reading data

`from pyspark.sql import SparkSession`
`spark = SparkSession.builder.GetOrCreate()`

- spark.read API

```
df = spark.read.format()\
			.option()\
			.schema()\
			.path()
```

### Creating a new column/Changing an existing column

- withColumn() Method

`df.withColumn("new_col_name",expression(col("og_col_name")))`

If the col_name already exists the transformation will be applied in place of that column. Else a new column will be created.

`df_domain = df.withColumn("domain",split("email", "@")[1])`

### Aggregations
 `df1.groupBy("domain").agg(count(col("domain")).alias("total_customers")).orderBy(col("total_customers").desc())`

`df.groupBy("col_name").agg(agg_func("col_name"))

### Adding Timestamp

`df = df.withColumn("timestamp",current_timestamp())`

# Writing Data 

`df.write.format("delta").mode("")saveAsTable("path")`

UPSERT

```
if spark.catalog.tableExists("holytestcat.silver.customers_enr"):
  deltaTableobj = DeltaTable.forName(spark, "holytestcat.silver.customers_enr")
  deltaTableobj.alias("t").merge(
    df.alias("s"),
    "t.customer_id = s.customer_id"
  ).whenMatchedUpdateAll().whenNotMatchedInsertAll()

else:
  df.write.format("delta").mode("append").saveAsTable("holytestcat.silver.customers_enr")
```

modes - append, overwrite 




