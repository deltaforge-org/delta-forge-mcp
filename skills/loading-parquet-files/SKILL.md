---
name: loading-parquet-files
description: "Loads Parquet, Avro and ORC files into bronze, silver and gold Delta tables with the DeltaForge MCP tools, and tells when no load is needed. Says how to see from the answers that a folder is a table, that files of different times disagree, and what a time or an amount means. Use when another engine or service writes typed files into storage."
compatibility: Requires the DeltaForge MCP server (deltaforge), signed in.
---

# Loading Parquet, Avro and ORC files

Follow the steps of `building-pipelines`: open that skill too, before you call a tool. This skill says what to look for in the answers when the files are Parquet, Avro or ORC.

**The files declare their own names and types.** `scaffold_flow` reads them, it does not guess them, so there is no option to try. The open questions are whether to load the files at all, whether all of them say the same, and what a file means.

## Step 2. Know the source

**Find the zone first: `browse_catalog` with nothing given,** then `browse_files` in the zone whose folder, name or description fits. Do not ask the user where the files are before you have looked. The folder they named is in no zone, though another zone is on the same storage: no zone covers it. Stop, open the skill `setting-up-zones` and propose one.

**`browse_files`** with `zone` and `path`. Take from the answer:

| Look at | It tells you |
|---|---|
| `tables` | the folder is a Delta or Iceberg table, not loose files. Stop here and use `loading-lake-tables` |
| `folders` named `year=2026` | laid out by date. A flow with `FILE_DATE = 'hive'` can choose days without opening a file |
| `folders` named otherwise, such as `region=no` | a value that may stand **only** in the folder's name. Is it missing in the columns below: it is not loaded as a column, and only `df_file_path` has it |
| `files`: names and sizes | parts of one batch, or a file for each delivery |
| `total.oldest`, `total.newest` | the time between them is how much the columns can have changed |

**`scaffold_flow`** with `zone`, `path` and `into`:

| In the answer | It means | What to do |
|---|---|---|
| DOUBLE for an amount | the producer did not keep it exact | DECIMAL in silver |
| STRING for a date or a number | the producer wrote text | settle it in step 5, declare it in silver |
| TIMESTAMP | a moment, kept as UTC | nothing |
| TIMESTAMP_NTZ | a clock time without a zone | ask which zone it is |
| a column where every value is `missing` | new, or no longer filled | compare an old file with a new one |

**Do the files agree?** At most 3 of them are read, so ask on purpose. Call `scaffold_flow` with `path` = one of the oldest files, and again with `path` = the newest. `browse_files` lists the newest first; an old one is found in an old folder, or with `like`. Do the same for one file of each producer. Hold the two lists of columns against each other:

| Between two files | What a flow does with it |
|---|---|
| a column is only in the newer one | adds it. It is null in older rows |
| a column is only in the older one | goes on, and the column is null in newer rows. Ask the user whether that is meant |
| INT in one, BIGINT in the other | widens the column |
| a number in one, text in the other | moves the column to text. Tell the user |

## Step 3. Confirm with the user

Beside the questions of `building-pipelines`:

- **Is a load needed?** Files that are only queried can be read where they are. `run_discover` with `mode` = `print` shows the external table, and `execute` makes it when the user agrees. Load them for updates by key, for deletes, for history, or for a table that stands still while it is read.
- Is each file a new batch, or new versions of the same rows?
- When the producer changes a type, should the table follow, or should the file be held?

## Step 4. Load bronze

- No column list: let the files say it. No key: every row stays as it was written.
- The user wants to be told of a change: `EVOLVE = 'strict'`. A file with a new column or another type is then held, and `flow_explain_file` gives the reason. `PATTERN_SCHEMA_CHANGES` has the choices between.
- A large folder by date, and only a part is wanted: `FILE_DATE = 'hive'` with `FROM` and `TO`. The day in `TO` is taken too.

## Step 5. Know the rows

Ask bronze, with `prepare_query` and `run_query`:

| Question | What to select |
|---|---|
| Is a file a batch, or new versions? | `check_key` with the key the user named. Repeats across files are versions |
| Which version is the newest? | the smallest and the largest value of a changed-at column, per `df_file_name` |
| UTC or local time? | the smallest and the largest hour of the day. Ask the user when the business is open |
| Did a column move to text? | its distinct values that are not numbers, per `df_file_name` |

## Step 6. Silver

- The key, the names people use, and the types people calculate with: an amount that came as DOUBLE is DECIMAL here.
- A value that stands only in the folder's name, if the user needs it, is a column of the silver flow, taken out of `df_file_path`. The bronze flow cannot make it. The last script of `PATTERN_API_FAN_OUT` shows how.

## Step 7. Prove it

- Every file is in, and whole: `flow_checks` with `statement` = the pipeline file, or with `table` = bronze once the pipeline is saved. Show the user its `script`; after the yes, `run_pipeline_file` runs it. `with_values_left_out` counts the checks that have values in them: the user runs the statement in `sql` to get those.
- The number of rows and one sum, against the files read as they are: an external table over the same folder, from `run_discover`, once the user agrees. It is a second reading that does not go through the pipeline.
- One time, next to the same record in the source system. Ask the user for it.

The steps above need none of these pages. Read one only for what they leave open.

Pages: `PATTERN_TYPED_FILES`, `PATTERN_FILE_SELECTION`, `PATTERN_SCHEMA_CHANGES`, `PATTERN_LAKE_TABLES`, `PATTERN_API_FAN_OUT`.
