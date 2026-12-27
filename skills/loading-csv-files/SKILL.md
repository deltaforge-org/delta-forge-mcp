---
name: loading-csv-files
description: "Loads CSV, TSV, fixed-width and other delimited text files from a storage folder into bronze and silver Delta tables with the DeltaForge MCP tools: what to read from each tool's answer about separators, headers, decimals, dates and character sets. Use when the source is a folder of text files with rows and columns."
compatibility: Requires the DeltaForge MCP server (deltaforge), signed in.
---

# Loading CSV files

Follow the steps of `building-pipelines`: open that skill too, before you call a tool. This skill says what to look for in the answers when the files are CSV.

**A CSV file says nothing about itself.** Separator, types, dates and character set are readings of the text, and a wrong one gives wrong numbers without an error. You cannot open the file, so check each reading in the tools' answers, and what they cannot settle on the bronze table.

## Step 2. Know the source

**Find the zone first: `browse_catalog` with nothing given,** then `browse_files` in the zone whose folder, name or description fits. Do not ask the user where the files are before you have looked. The folder they named is in no zone, though another zone is on the same storage: no zone covers it. Stop, open the skill `setting-up-zones` and propose one.

**`browse_files`** with `zone` and `path`. Take from the answer:

| Look at | It tells you |
|---|---|
| `kinds` | whether the folder holds one kind of file. Several kinds: use `like`, or a folder deeper |
| `folders` | a folder per day, company or region: the flow must read below the folder too |
| `files`: the names | a date in the name is a delivery. The same name every time is one file that is replaced |
| `files`: the sizes | about the same every time: probably the whole list again. Small and uneven: only what is new |
| `total.newest` | whether the source still delivers |

**`scaffold_flow`** with `zone`, `path` and `into`. Hold `source.detected` against this list, and call it again with `options` until none of it applies:

| In the answer | It means | Call again with |
|---|---|---|
| no columns, and "incorrect number of fields for line 8, expected 11 got 12" | a separator inside a value without quotes | nothing: give the user the file, the line and the two numbers, and ask for an export with quotes around text |
| one column, a name with `;` or a tab in it, or "expected 1" in such an error | another separator | `{"delimiter": ";"}` |
| `column_1`, `column_2`, though the files have a header | title lines above it | `{"skip_starting_rows": "2"}` |
| names that look like values, such as `1001` or `oslo` | there is no header | `{"has_header": "false"}`, and ask the user for the names |
| strange letters in the names | another character set | `{"encoding": "windows-1252"}` |
| an amount or a date with the type STRING | written in a way that can be read in two ways | nothing: settle it in step 5 |
| a code, such as a postal code, with a number type | its leading zeros are gone | nothing: declare it STRING in silver and in bronze |
| a column where most values are `missing` | a word such as `N/A` or an empty column | nothing: settle it in step 5 |

**Do not read the lines as one column to get past a wrong number of fields.** That also switches off the engine's check of every other row. Do it only when the user has decided so.

## Step 3. Confirm with the user

Beside the questions of `building-pipelines`:

- Is each file only what is new, the whole list again, or new versions of the same things? Say what the names and sizes suggest.
- Which country's way of writing numbers and dates is it, when a column came as STRING?
- Is there a total line at the end of each file?

## Step 4. Load bronze

- Every column, and no key: each file's rows are kept as they were sent. A file that is sent again under the same name replaces its own rows.
- Put the options that worked in step 2 in the flow's `WITH`. Mend no value here.
- `flow_status` afterwards. A held file with "more values than the header" has a separator inside a value without quotes: the sender must quote it. Tell the user which file.

## Step 5. Know the rows

Ask bronze, with `prepare_query` and `run_query`, one question at a time:

| Question | What to select |
|---|---|
| Day or month first? | the largest first part and second part of the date column. Above 12 is the day |
| How are decimals written? | the distinct endings of the amount column: `,50` or `.50` |
| Which words mean "no value"? | the distinct values of the amount or date column that hold no digit |
| Is there a total line? | the rows where the key column is empty or says `Total` |
| Do deliveries overlap? | `check_key` on bronze with the key and without the file's name |

## Step 6. Silver

- Declare every date, amount and code: `invoice_date DATE FORMAT 'dd.MM.yyyy'`, `amount DECIMAL(18,2) FORMAT '#.##0,00'`. A form that is not here: `get_doc` with `PATTERN_CSV_SHAPES`.
- Leave `ON_CONVERT_ERROR` alone. A file held with a reason is better than an empty amount.
- Keep the total line out, by the condition found in step 5. It doubles every sum.

## Step 7. Prove it

- Every file is in, and whole: `flow_checks` with `statement` = the pipeline file, or with `table` = bronze once the pipeline is saved. Show the user its `script`; after the yes, `run_pipeline_file` runs it. `with_values_left_out` counts the checks that have values in them: the user runs the statement in `sql` to get those.
- The rows of silver against the rows of bronze, less what silver leaves out by a rule you can name.
- The sum of the amount against the total line of one file, or a number from the user.

The steps above need none of these pages. Read one only for what they leave open.

Pages: `PATTERN_CSV_SHAPES`, `PATTERN_FILES_TO_TABLE`, `PATTERN_FILE_SELECTION`, `PATTERN_SNAPSHOT_REPLACE`.
