SQL Warehouse - Compute specifically designed for running SQL queries.

## Parameterized Queries 
We can use parameters using the syntax `:param_name`
to use column names use: `INDENTIFIER(:param_col)`
![[Pasted image 20261203093043.png]]

## SQL Snippets 
Reusable codes 

## CTEs

## Query Scheduling 

## **Query History** and Profiling 

## Query Caching  
Databricks automatically does this where - if we run this same query multiple times, the query result will be cached.

![[Pasted image 20261205180625.png|314]]

![[Pasted image 20261205180658.png|316]]

## SQL Alerts & Triggers

Send Alerts to recipients when a certain condition is met in a Delta Table.

Example: Aggregate of a particular column in above a certain value