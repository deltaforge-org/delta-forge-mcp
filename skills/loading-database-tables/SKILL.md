---
name: loading-database-tables
description: "Loads tables of SQL Server, PostgreSQL, MySQL or Oracle into bronze and silver Delta tables with the DeltaForge MCP tools: finding the few tables that answer the question, how to read each one, how a change and a deleted row show, and a large first load. Use when the source is the database of a business system, such as an ERP or a CRM."
compatibility: Requires the DeltaForge MCP server (deltaforge), signed in.
---

# Loading database tables

Follow the steps of `building-pipelines`. This skill says what to look for in the answers when the source is a database.

**It is somebody's running system.** Read as little as possible, and know how a change shows. The database declares its columns, types and keys, and says about how large each table is, so little has to be found out. What happens to its rows, no tool can tell: ask.

## Step 2. Know the source

**`browse_database`**, one step a call: nothing given, then `connection`, then `schema` or `like`, such as `"%order%"`.

| In the answer | Do |
|---|---|
| no connection fits | the user makes it, with a login that can only read: `CREATE_CONNECTION` and `TEST_CONNECTION`. Never ask for the password |
| `comment` | read it first: it says what the table is for, in the words of those who made it |
| `rows_about`, `bytes_about` | how to read the table follows from them, step 3. The database estimates them, and they can be old. Oracle gives the rows only |
| neither of them | not known, which is not empty: ask how many rows it has |
| `type` is a view | it has no primary key of its own: ask what identifies a row |
| tables whose names say type, status or code | they hold the meaning of the codes in other tables: take them too |
| `truncated` | narrow it with `like` |

Choose the few tables that answer the question. Do not take all of them.

**`discover_database_table`** with `connection` and `table`, only to choose between tables. It gives the columns, their types, the comments and the `key`, and reads no row.

**`scaffold_flow`** with `connection`, `table` and `into`. Hold the answer against this list:

| In the answer | It means | Do |
|---|---|---|
| no `KEYS` in the `script` | the database declares no primary key. Each run replaces the whole table | right for a small table. For a large one, ask what identifies a row |
| `notes` names date and time columns | one of them may show a change | ask which, step 3 |
| a number with the type `DECIMAL(38, 9)` | the database does not say how many digits it has | ask, and call again with `{"number_type": "DECIMAL(18, 2)"}` |
| a time without an offset | the clock as it was stored | ask for the time zone |
| `customer_id`, where the database has `CustomerID` | names are in lower case with underscores here | use the new name in the flow |

## Step 3. Confirm with the user

Beside the questions of `building-pipelines`, for each table:

- How fast does it grow? Say about how many rows it has now, so the user can correct you.
- Which column shows that a row changed, and who sets it: the database or the application? A correction made directly in the database does not move a time that the application sets.
- Are rows deleted, or only marked?
- When may it be read, and by how many queries at once?

Then propose how to read it:

| The table | Propose |
|---|---|
| small, with a key | all of it every run, by key, with `DELETES = 'mark'`: deleted rows are found too |
| small, without a key | all of it, in place of the old copy |
| large, with a column that shows changes | only what changed, by key: `PATTERN_DATABASE_INCREMENTAL` |
| large, first load | the same flow, in parts: `PATTERN_LARGE_FIRST_LOAD` |
| each day a full copy of everything, with the day in a column | by key, with the day in `DATASET_COLUMN`, `DATASETS = 'full'` and `DELETES`: `PATTERN_DELETES`. Ask first: rows that changed on that day look the same |
| a table of changes, with a row for each insert, update and delete | every change in bronze, and silver by key from them: `PATTERN_CHANGE_FEED` |

Start simple. A few hundred thousand rows read whole each night are cheaper than a watermark that somebody has to understand.

## Step 4. Load bronze

1. The `script` reads the table through an external table, `<into>_source`. Make that first: `run_pipeline_file` with only `CREATE EXTERNAL TABLE`. It copies no row, and `flow_plan` then has a source.
2. For a large table, the answer of `flow_plan` lists the parts of the first load. Show the user how many there are. A load that is interrupted goes on where it stopped when the file is run again.
3. Let each run reach back a little (`OVERLAP` or `LOOKBACK`). A long transaction is committed with an earlier time than the last one read, and the key makes rows that come twice into one.
4. A watermark alone never sees a deleted row: add `DELETES`. Keep `DELETE_LIMIT` on. A login that loses the right to some rows makes them look deleted.
5. One pipeline file per table, on one shared schedule. A table that fails then does not stop the others.

## Step 5. Know the rows

Ask bronze, never the external table: each query of that one reads the database.

| Question | What to select |
|---|---|
| Which codes are there? | the distinct codes of the column, next to the rows of the code table |
| Can the change column be trusted? | how many rows have none, and the greatest value next to today's date |
| How does the application mark a deleted row? | the distinct values of the flag column, with their counts |
| Do two tables fit together? | how many rows of one have no match in the other |

## Step 6. Silver

- The source's tables are made for its program, not for people. Join and rename in views: a customer is often three tables there and one here.
- The meaning of a code, such as status `3`, comes from the source's own code table. Never write it from memory.
- Read bronze through a view without the rows marked as deleted, and give silver `DELETES` too: `PATTERN_DELETES`.
- Where the application keeps its deleted rows and only sets a flag, `DELETE_WHEN` in silver reads the flag.
- Gold that joins several tables is a pipeline of its own on the same schedule.

## Step 7. Prove it

- `count(*)` on bronze and on the external table, and one sum for one month on both. This reads the database: agree on when.
- One changed row and one deleted row, followed all the way to silver. Ask the user for one of each.

Pages: `PATTERN_DATABASE_TO_TABLE`, `PATTERN_DATABASE_INCREMENTAL`, `PATTERN_LARGE_FIRST_LOAD`, `PATTERN_CHANGE_FEED`, `PATTERN_DELETES`.
