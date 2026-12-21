[[Acid Properties]]
[[Delta Lake Time Time Travel]]

![[Pasted image 20260702065007.png]]
![[Pasted image 20260702071809.png]]
[[Hive Metastore vs Unity Catalog]]
[[Access Control Scope]]


[[Databricks Connect]]

# 4 Pillars 

### 1. Data Discoverability 
### 2. Data Quality 
- you can create a **monitor** for specific tables in the **quality** tab
### 3. Data Collaboration/Sharing 
- with delta Sharing 

![[Pasted image 20261220154703.png|377]]

### Data Access Control 
- who can see what 

# Data Masking - CLS

- using SQL/ UC Functions we can determine who can see what data and how the user sees it. 
- ![[Pasted image 20261220155345.png]]
# RLS - Row level Security 

You only sees data you're allowed to see.
Rest of the data is **hidden not masked**.

- Done using a security table and functions 

# ABAC - Attribute Based Access Control

Dynamic access control policy based on **Governed Tags**.
These Governed tags can applied on an entire schema/table and go downstream as well.
- Row level
- Column level

![[Pasted image 20261221081029.png|347]]

1. Create Tags
	1. Create tag `sensitivity` with some allowed values.
```
CREATE GOVERNED TAG sensitivity
DESCRIPTION 'Data sensitivity classification'
VALUES ('public', 'internal', 'confidential', 'restricted');
```

2. Assign Tags
	1. To the table/ to each column
	2. Assign one of the tag's allowed values to the table/column 
```
ALTER TABLE com_edp_dev.com_raw.employee
SET TAGS (
    'sensitivity' = 'confidential'
);
```

```
ALTER TABLE com_edp_dev.com_raw.employee
ALTER COLUMN employee_name
SET TAGS ('pii' = 'name');
```

3. Create UDFs
	1. Policies work on a Boolean function 
```
CREATE OR REPLACE FUNCTION
com_edp_dev.com_raw.fn_region_access(region STRING)
RETURNS BOOLEAN
RETURN
    CASE
        WHEN is_member('data_admins') THEN TRUE
        WHEN is_member('hr_team') THEN TRUE
        WHEN region = 'india'
             AND is_member('india_analysts') THEN TRUE
        WHEN region = 'us'
             AND is_member('us_analysts') THEN TRUE
        ELSE FALSE
    END;
```

4. Policies combine all these together 
	1. Can be done through UI
```
CREATE POLICY employee_region_policy
ON SCHEMA com_edp_dev.com_raw

ROW FILTER com_edp_dev.com_raw.fn_region_access

TO india_analysts,
   us_analysts,
   hr_team,
   data_admins

FOR TABLES

WHEN has_tag_value('sensitivity', 'confidential')

MATCH COLUMNS has_tag('region') AS region

USING COLUMNS (region);
```

