---
name: loading-lake-tables
description: "Builds on Delta or Iceberg tables that another team or engine keeps, with the DeltaForge MCP tools: finding them in storage, registering them, and then reading them in place or copying only what changed, with the deletes. Use when the source is a Delta or Iceberg table in storage, such as one written by Spark or Databricks."
compatibility: Requires the DeltaForge MCP server (deltaforge), signed in.
---

# Loading Delta and Iceberg tables

Follow the steps of `building-pipelines`. This skill says what is different when the source is already a table.

**A table is not its files.** Its folder also holds files that no longer belong to it, and only the table's log knows which. So register the table and name it. Never load the files in its folder. The table knows its own history, and you may not need a copy at all.

## Step 2. Know the source

1. **`browse_files`** with `zone` and `path`. `tables` lists each folder that is a table, with its `format`: `delta` or `iceberg`. Their files are left out of `files`, `kinds` and `total`, so an empty list with something in `tables` is right.
2. **`search_estate`** with the table's name: it may be registered already.
3. If it is not: **`run_discover`** with `mode` = `print`, `path` = the folder, and `object` = its name in the catalog. The name is in the **same zone** as the files, in a schema that exists. The answer has the statement and the columns. Confirm the name with the user, then the same call with `mode` = `execute`. It copies nothing.
4. Then ask about the table:

| Call | Take from the answer | It decides |
|---|---|---|
| `describe` | the columns, and a key if one is declared | whether you must ask for the key |
| `table_history` (Delta only) | the time and the operation of each version | how often it changes, so how often to run. Appends only, or updates and deletes too |
| `schema_evolution` (Delta only) | when its columns changed | whether to expect it again |
| `check_key` with the user's columns, or `detect_key` | whether they identify a row | the key of the copy. It works before any load, since this is a table |

`table_history` and `schema_evolution` do not read Iceberg: ask the user how often that table changes.

## Step 3. Confirm with the user

**First, whether to copy.** Once it is registered, the table is read where it is, always as it is now. Copy it only for one of these reasons:

- they need their own history, other columns or another key;
- their reports must not depend on the other team's storage;
- it is too far away or too slow to read.

Without a reason, propose that silver is a view over the table, and go on with step 6.

If it is copied, ask the user to settle these with the other team:

- Who may change its columns, and how will we be told? A new column in theirs is a new column in ours.
- How long are old versions kept? A flow that has not run for longer than that reads the whole table once, and goes on from there.
- May we read the whole folder, the log included? The data files alone are not enough.

## Step 4. Bronze

- Their table is your bronze as long as they keep it whole. Make no copy of it for the sake of a layer.
- They remove old rows, or replace the table with only the newest: make a bronze of your own, a flow with the settings below and without `DELETES`.

**`scaffold_flow`** with `table` = the registered table and `into` = yours. `source.kind` and `source.delta` say what it is, and `notes` what the draft cannot do yet. Settle these before you run it:

| | From Delta (`delta` is true) | From Iceberg |
|---|---|---|
| What a run reads | the changes since the version it last read | the whole table, until you name a date column |
| It needs | the key | the key, and a column that shows when a row changed: `DATE_COLUMN = 'updated_at', OVERLAP = 1` |
| Deleted rows | it sees them. `DELETES = 'mark'` or `'delete'`, as the user decided | found by comparing the keys, with the same setting |

Does their table get a full copy of everything each time, with the day in a column? Ask, since rows that changed on that day look the same. If it does, name the column in `DATASET_COLUMN` and say `DATASETS = 'full'`: a key the newest copy lacks is then gone. `PATTERN_DELETES` has it.

Without a key the draft replaces the whole copy in each run. `notes` lists the date columns of an Iceberg table. If none of them shows a change, say so: every run then reads all of it.

## Step 5. Know the rows

Ask their table, with `prepare_query` and `run_query`:

| Question | What to select |
|---|---|
| What did one version change? (Delta) | `count(*)` from `UPDATED('<table>', 17, 17, ARRAY['device_id'])`, and the same with `INSERTED` and `DELETED`. The version is from `table_history`, the array holds the key |
| Does the change column always move? (Iceberg) | its newest value, and the rows where it is empty. A row that changes without it is never seen |

## Step 6. Silver

The names, the types and the rules of your side. The table came with types of its own, so there is little to declare.

## Step 7. Prove it

- `count(*)` on both sides, right after a run.
- One row they changed and one they deleted, followed to silver. Ask the user for two keys, or take them from `UPDATED` and `DELETED`.

Pages: `PATTERN_LAKE_TABLES`, `PATTERN_SCHEMA_CHANGES`, `PATTERN_DELETES`. The functions: `inserted`, `updated`, `deleted`.
