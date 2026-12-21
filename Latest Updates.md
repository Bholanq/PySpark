- Non deterministic - Same question different query - SQL Functions
- Users can now download up to ~1GB of query results as a CSV file.


Knowledge Store 
- **Agent-level metadata customization**(View + Table  + Desc)
- **Agent-level data customization**(Metric Views + SQL Functions)
- General Instructions(Limit - 2000 )
- Knowledge Snippets (200 Examples Limit)
	- Joins  
	- SQL Examples 
	- Prompt Matching(Format Assistance + Entity Matching)
	- Joins
	- Measures
	- Fields

# Metadata
- Table
- Views
- Descriptions
- Hidden Column
- Volumes
	- Read documents
# Custom Data
### SQL Functions
	- SQL functions are useful when a question involves complex logic that cannot be captured with a static or parameterized query.
	- An SQL function is fixed logic the agent runs as-is. - Response to the Non-Deterministic behavior of Genie Agents
	- An SQL example teaches the agent how to write a query.
# Knowledge Snippets
- Entity Matching
	- Without entity matching  `WHERE state ILIKE '%Florida%' / 'FL`
	- With entity matching `WHERE state = 'Florida'
- Format Assistance
	- Say a user asks: **"How many claims were filed in March 2024?"**
	- `WHERE service_date BETWEEN '2024-03-01' AND '2024-03-31` W/O - Has to guess the format 
	- `WHERE to_date(service_date, 'MM/dd/yyyy') BETWEEN '2024-03-01' AND '2024-03-31'` W/ - looks at examples then determines the format
# Response feedback

Each response prompts the user to answer **Is this correct?**. Users can respond in one of the following ways:

- **Yes:** Confirms the response appears accurate.
- **Fix it:** Flags the response as incorrect. Users can select from common issues or enter their own explanation. They can then:
    - Click **Submit and try again** to regenerate the response using the provided feedback.
    - Click **Submit** to send the feedback without regenerating the response.
- **Request review:** Flags the response for manual review. Users can add an optional comment to give you additional context.

# Benchmarks
- 500 limit
Benchmark questions run as new conversations. They do not carry the same context as a threaded Genie conversation. Each question is processed as a new query, using the instructions defined in the agent, including any provided example SQL and SQL functions.

Genie Agents support up to 50 tables, views, or metric views - actually works around 15

# Priority(?) 

- **SQL functions and parameterized example queries:** When a question clearly matches one of these, Genie tends to use it directly and labels the answer as Trusted. This is the strongest form of guidance.
- **Example SQL queries:** These are close behind. Genie uses the most relevant ones as models when it writes new SQL.
- **SQL expressions (measures, filters, calculated fields) and joins:** These are reusable definitions. Genie generally follows them when the related concept comes up in a question.
- **Text instructions:** These are the least reliable for enforcing a specific calculation. Use them for business meaning, terms and caveats rather than SQL logic.
- **Descriptions:** A column or table description you set in the Genie space replaces the Unity Catalog comment, but only within that space.
# Dashboard
- Genie agent can make only basic dashboards but for further complex changes have to made in the dashboard itself

# Metric Views

Converts regular tables -> Measures and Fields

In a Unity Catalog metric view, **fields** and **measures** play two separate roles. Unlike a regular view, the metric view doesn't fix the grouping when you create it. Grouping is chosen each time you query it.


eg. How many Total vs MPSII Prescribing HCPs do we have? - Measure 
	Which payer-HCO relations covers the most patients? - Measure + Fields

### Measures & Fields
**Fields (dimensions)**

- `fields:` is just another name for `dimensions:` (DBR 18.1+). The two keys work the same way.
- These are attributes that aren't aggregated: categories, dates, flags, buckets. You use them to group and filter.
- Each one has an `expr`, which can be a source column, a join column (like `customers.segment`) or a calculated expression (like `DATE_TRUNC('MONTH', order_date)` or a `CASE`).
- A field can refer to an earlier field by its name.

**Measures**

- These are aggregate calculations such as `SUM(amount)`, `COUNT(DISTINCT customer_id)` or a ratio.
- They're defined once, with no fixed grouping. Each query decides the grouping and the measure is calculated for it.
- A measure can build on other measures using `MEASURE(other_measure)`, or count only some rows with `FILTER (WHERE ...)`.
- A metric view can have only fields, only measures, or both.

### **Starter questions**

### Checkpoints/Version Control 
- Through rest APIs
- Through genie code
this just downloads the json file


### Genie Agents Flash Mode(Beta)
### MCP tools in Genie Agents(Beta)

#### Genie - Upload File
Upload CSV and Excel files to a Genie Agent conversation and query them in natural language alongside your Unity Catalog data.


Demo:

INTRO:

MPS2 - Drug(Hunter's Syndrome)

Rivagen, Zenara, Other PRT

UI(Chat - Agent,Chat, Flash - demo)

Monitor

Benchmarks - Modes(Agent, Flash, Chat)

Developer tools(What you can do to set up):

About - Attach your SQL Warehouse

Vs User view.

Resources:

1. Tables/Views
2. Metric Views - What are metric Views? A: Metric views are Unity Catalog objects that hold your business metrics in one place. For the purpose for genie and dashboards.

Measures are the calculations, such as COUNT(DISTINCT patient_id)

You query them with the MEASURE() function.

Question Example:

What is the payer mix (commercial, Medicare, Medicaid, other) by territory?

1. Volumes
2. SQL Functions. Example:

How many patients are on each treatment by insurance type?

General Instructions:

Examples:

1. Filters?
2. Joins?
3. SQL? - Nudge it towards the right direction, but in chat mode, it more likely to directly use the  SQL example
4. Field? - Which column
5. Measures? - Which aggregate


Example Questions:
How many MPSII Patients do we have?
What is the patient distribution by Drug type?
What is RIVAGEN's distribution by territory?
Who are the top HCPs and their respective HCOs in the Minneapolis-South territory?
What is the NPI of Sofia U. Moore?