**Jobs** and Pipelines Tab - Your Regular Jobs and Tasks 

## Conditional Tasks

- IF Else
![[Pasted image 20261206111742.png|303]]

## ForEach Tasks

![[Pasted image 20261206112709.png|320]]

## Dynamic Reference Values and Tasks Values 

- Passing the results of one file to another
- SET TASK VALUE - `dbutils.jobs.taskValues.set(key = "key_name", value = actual_value)`
- GET TASK VALUE - `dbutils.jobs.taskValues.get(key,value)`

![[Pasted image 20261207015727.png|441]]

## SQL rows as outputs
![[Pasted image 20261210025137.png|403]]

The rows from a sql query can be used as input for a forloop task, which is provided in the form of a array.

Parameter Value: `tasks.previous_sql_task.output.rows`

