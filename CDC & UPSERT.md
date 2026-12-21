**CDC and UPSERT are related, but they are not the same thing.**

- **CDC (Change Data Capture):** Identifies and captures changes happening in the source data.
    
- **UPSERT:** Applies changes to a target table by either inserting new records or updating existing records.
    

Think of CDC as **detecting the changes** and UPSERT as **applying the changes**.

## **1. Understand with an example**

Suppose your source table contains:

**Source table**

|ID|Name|City|
|---|---|---|
|1|Rahul|Mumbai|
|2|Amit|Delhi|
|3|Priya|Bangalore|

Now three operations happen:

- Rahul changes Mumbai to Pune.
    
- A new customer Neha is inserted.
    
- Amit is deleted.
    

CDC captures these operations:

|ID|Name|City|Operation|
|---|---|---|---|
|1|Rahul|Pune|UPDATE|
|4|Neha|Hyderabad|INSERT|
|2|Amit|Delhi|DELETE|

This is the CDC output.

## **2. How does UPSERT work?**

UPSERT means:

- If the record already exists → UPDATE.
    
- If the record doesn't exist → INSERT.
    

For example, suppose the target table is:

|ID|Name|City|
|---|---|---|
|1|Rahul|Mumbai|
|2|Amit|Delhi|
|3|Priya|Bangalore|

After applying the CDC changes:

|ID|Name|City|
|---|---|---|
|1|Rahul|Pune|
|3|Priya|Bangalore|
|4|Neha|Hyderabad|

Notice:

- Rahul was updated.
    
- Neha was inserted.
    
- Amit was deleted.
    

**Important:** UPSERT alone does not handle DELETE. You need separate delete handling.