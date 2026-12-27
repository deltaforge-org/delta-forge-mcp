---
name: building-pipelines
description: "Takes a source (files, an API, a database or another lake) to bronze, silver and gold Delta tables with the DeltaForge MCP tools: which tool to call, in which order, what to take from each answer and what to confirm with the user. Use when asked to load a source, build a pipeline or a data lake, or make a table that is kept current."
compatibility: Requires the DeltaForge MCP server (deltaforge), signed in.
---

# Building a pipeline with the MCP tools

Make the calls below in this order. Each needs the answer of the one before it, so leave none out and look nothing up in between: the calls, the draft and the example at the end give all that a usual load needs.

The source is usually out of your reach: files in cloud storage, a database behind a connection, an API with a stored secret. **Everything you know about it comes from a tool's answer.** Do not look for the files on this computer, and do not ask for a sample when a tool can answer.

Four rules hold in every step:

1. **No zone covers the files: stop, open the skill `setting-up-zones`, and propose one.** Do not look for the files in another zone, and do not write a flow by hand.
2. **Call `scaffold_flow` before any `get_doc`,** and change its draft. Never start from an empty file.
3. **The engine cannot read the file: give the user its message, and stop.** Do not build a way around it unless they ask for one.
4. **Use `get_doc` only when the user wants something that neither the draft nor a skill shows.** Then never write it from memory.

```
Know the place    1. bootstrap_context   2. search_estate     3. browse_catalog
Know the source   4. browse_files        5. scaffold_flow
                     STOP: confirm with the user
Load the table    6. scaffold_flow       7. validate_syntax   8. flow_plan
                     STOP: show the plan and wait for a yes
                  9. run_pipeline_file  10. flow_status
Prove it         11. check_key          12. run_pipeline_file once more, then flow_status
```

Two routes use these calls:

- **One table,** and nothing else will read the raw rows: calls 1 to 12 once, straight into silver. Say that bronze is left out.
- **Bronze, silver and gold:** calls 1 to 10 for bronze, then "From bronze to silver and gold".

Open the `loading-*` skill of the source before call 4: it says what to look for in the answers. One LAS, DLIS, SEG-Y or other subsurface file on this computer has a shorter route there, with one stop.

## Know the place

| Call | Give | Take from the answer |
|---|---|---|
| 1. `bootstrap_context` | nothing; once a session | who is signed in. Nobody: `login`, and give the user its address |
| 2. `search_estate` | the subject, such as `invoice` | tables and pipelines that have the data already. Is there one: `describe` it, and ask whether they want that table, more of it, or a new one |
| 3. `browse_catalog` | nothing | the zone that covers the source, and the zone and schemas where tables on this subject are. No zone covers the files: rule 1 |

## Know the source

| The source | Call 4 | Call 5 |
|---|---|---|
| Files in a zone | `browse_files` with `zone` and `path` | `scaffold_flow` with `zone`, `path`, `into` |
| An API | `browse_apis`. Not there yet: `loading-api-data` makes it first | `scaffold_flow` with `endpoint`, `into` |
| A database | `browse_database` | `scaffold_flow` with `connection`, `table`, `into` |
| A table of the catalog | `describe` | `scaffold_flow` with `table`, `into` |

For `into` give the table you expect to propose. Nothing is made: `scaffold_flow` reads, and writes a draft. Take from its answer:

- `source.detected`: the format, and every column with its type, how many values are `missing` and how many are `distinct`. Never a value. `columns_from` says how much was read.
- `script`: the pipeline file. `notes`: what to look into. `patterns` are pages for special cases: leave them.

Columns that look wrong: the `loading-*` skill says which option to set. Set it and repeat call 5 until the columns are what the source has. An error that no option there is for: rule 3.

## STOP: confirm with the user

**Never choose in silence, and never ask what a tool has answered.** One message, each point with your proposal and what it rests on:

| Confirm | Propose |
|---|---|
| The source, when more than one folder, endpoint or table fits | the one that fits best, and name the others |
| Zone, schema and name of each table | where this subject lives already, a name by the project's `CLAUDE.md`. A new zone: `setting-up-zones`. A new schema: say that the file makes it |
| What one row is, and the key | the user names the columns. Never guess them |
| What one delivery holds | what the names and sizes suggest: see "What a delivery holds" |
| What happens when a row disappears at the source | keep it, or mark it as deleted |
| How a date or an amount that came as STRING is written | ask |
| How often it runs, and whether there is personal data | ask |

Skip what the user has said already. Without an answer, make nothing.

## Load the table

- **6. `scaffold_flow`** again with the confirmed `into`, and for silver the user's columns as `keys`. The draft then has `KEYS` and the check that the key is unique. Bronze takes no key and leaves no column out. Add to the draft only what was confirmed, in the form of the example below.
- **7. `validate_syntax`** with the whole text. Mend and repeat until it finds nothing.
- **8. `flow_plan`** with the whole text. `planned` is `true`: take from it how many files or rows it would read, the columns, and how rows are applied. It is `false`: `error` has the reason. A file that cannot be read is one: rule 3.
- **STOP: show the user** what will be read, the table with its columns, and how rows are added, changed or removed. Wait for a yes.
- **9. `run_pipeline_file`** with the same text. It stops at the first statement that fails and says which.
- **10. `flow_status`** with the table. A held or failed file: `flow_explain_file`, and tell the user the reason. Do not go on past it without saying so.

## From bronze to silver and gold

1. **Know the rows.** `check_key` on bronze with the columns the user named. They do not know them: `detect_key`, and they confirm its suggestion. A question about values, such as how a date is written: `prepare_query` with one SELECT, show it, and `run_query` when the user agrees. Prefer counts and ranges to rows of people.
2. **Silver.** `scaffold_flow` with `table` = bronze, `into` = silver and `keys`. Put its flow and its check in the **same file**, after bronze.
3. **Gold.** A view with the query the user asked for, after the checks. A flow keeps its rows when the view is too slow. A computation of several steps is a flow of type `sql`, a date dimension one of type `calendar`.
4. Calls 7 to 12 with the whole file.

## Prove it

- **11. `check_key`** on silver.
- **12. `run_pipeline_file`** with the same file once more, then `flow_status`. No row may change. If one does, the key is wrong: ask again.
- Compare the number of rows and one total, through `prepare_query` and `run_query`, with a number that does not come from the pipeline. Ask the user for one.

Then save the file where the project keeps its pipelines, named after the table. Say what you compared, what the user decided and what you could not check. The user validates it, sets the schedule and the lifecycle, and commits it.

## What a delivery holds

| Each delivery is | Write in the flow | Sent again |
|---|---|---|
| only what is new, nothing twice | no `KEYS` | the file's rows replace the ones it had |
| new versions of the same things, or the whole list again | `KEYS (order_id)` | each row updates the one with its key, or is added |
| the whole list again, with no column that tells the rows apart | `WITH (MODE = 'latest')` | the newest file's rows replace all others |

## The whole file

```sql
PIPELINE sales_orders
  DESCRIPTION 'Orders of the web shop, one row per order'
  LIFECYCLE DEVELOPMENT;

CREATE SCHEMA IF NOT EXISTS sales.bronze;
CREATE SCHEMA IF NOT EXISTS sales.silver;
CREATE SCHEMA IF NOT EXISTS sales.gold;

FLOW orders_raw
  TYPE csv
  SOURCE sales_landing PATH 'orders'
  INTO sales.bronze.orders;

FLOW orders
  TYPE table
  SOURCE sales.bronze.orders
  INTO sales.silver.orders
  COLUMNS (
    order_id   STRING,
    order_date DATE FORMAT 'dd.MM.yyyy',
    amount     DECIMAL(18,2) FORMAT '#.##0,00',
    df_file_path EXCLUDE, df_file_name EXCLUDE, df_file_size EXCLUDE,
    df_file_modified EXCLUDE, df_ingestion_time EXCLUDE, df_row_number EXCLUDE
  )
  KEYS (order_id)
  WITH (DATASET_COLUMN = 'df_dataset', CHANGE_IGNORE = 'df_dataset');

ASSERT UNIQUE order_id
SELECT order_id FROM sales.silver.orders;

ASSERT VALUE missing = 0
SELECT count(*) AS missing FROM sales.silver.orders WHERE order_id IS NULL;

CREATE OR REPLACE VIEW sales.gold.v_daily_sales AS
SELECT order_date, count(*) AS orders, sum(amount) AS amount
FROM sales.silver.orders
GROUP BY order_date;
```
