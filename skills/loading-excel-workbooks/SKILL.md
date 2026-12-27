---
name: loading-excel-workbooks
description: "Loads Excel workbooks into bronze, silver and gold Delta tables with the DeltaForge MCP tools: which sheet and range were read, how a cover page, title rows or a form show in the answers, new versions of a file, and values that do not fit. Use when the source is spreadsheets that people maintain, such as budgets, price lists, targets or mapping tables."
compatibility: Requires the DeltaForge MCP server (deltaforge), signed in.
---

# Loading Excel workbooks

Follow the steps of `building-pipelines`: open that skill too, before you call a tool. This skill says what to look for in the answers when the files are Excel workbooks.

**A person edits it.** The layout moves, and text turns up in number cells. Without an option the **first sheet** is read, **from its first used row**, and that row is the header. The answer names the sheet and the cells that were read.

## Step 2. Know the source

**Find the zone first: `browse_catalog` with nothing given,** then `browse_files` in the zone whose folder, name or description fits. Do not ask the user where the files are before you have looked. The folder they named is in no zone, though another zone is on the same storage: no zone covers it. Stop, open the skill `setting-up-zones` and propose one.

**`browse_files`** with `zone` and `path`. Take from the answer:

| Look at | It tells you |
|---|---|
| `files`: the names | the same name every time is one workbook that is saved again. A month in the name is a new workbook each month |
| `files`: `modified` | when somebody last kept it. An old date: ask whether it is still in use |
| two workbooks with nearly the same name, such as `Budget` and `Budget final` | the same list, perhaps twice: ask which one counts |

**`scaffold_flow`** with `zone`, `path` and `into`. Look at `source.detected.inside` first: `names` are the sheets, `read` is the one the columns are of, and `read_part` its cells, such as `A1:F230`. Hold the rest of `source.detected` against this list, and call it again with `options` until none of it applies:

| In the answer | It means | Call again with |
|---|---|---|
| one or two columns, and few rows in `read_part` | a cover page or notes, not the data | another sheet of `names`: `{"sheet_name": "Budget"}` |
| "there is no column in them", and no `read_part` | the sheet is empty | another sheet of `names` |
| no `read` | the sheet you gave is not there | a sheet of `names`, letter for letter |
| `other_files` | these workbooks have other sheets than the first, or another one is read of them | a `sheet_name` that all of them have, or the `path` of one of them |
| one name that reads like a title, then `column_1`, `column_2`, and everything STRING | title rows above the header | a range from the header row: `{"range": "A3:F1000"}` |
| `column_4` between good names | a column without a header, often notes at the side | a range without it, or ask the user for its name |
| `jan`, `feb`, `mar` | months across the sheet | nothing: turn them into rows in step 6 |
| `missing` in most rows of a column that should be full | merged cells, or a form laid out for the eye | ask the user for a sheet or a range that is a list |
| an amount with the type STRING | text in at least one of its cells | nothing: settle it in step 5 |

- At most 3 workbooks are read. For another one, give its own `path`.
- `sheet_name` minds capital letters. `skip_rows` leaves out rows **below** the header, so for title rows use `range`.
- Several sheets with data are several flows, one for each sheet.

## Step 3. Confirm with the user

Beside the questions of `building-pipelines`:

- **The sheet and the range**, always. Say `read` and `read_part`, the columns and the number of rows, and ask whether that is what they see in Excel. Name the other sheets too: is one of them wanted?
- Does a new version replace the old one, or does each file add to the rest?
- When somebody removes a file from the folder, should its rows go too?
- Who corrects a workbook that is held? They need to be told.

## Step 4. Load bronze

- Name the sheet, also when it is the first one: somebody may put a sheet in front of it.
- Begin the range at the header row and let it end well below the last row, so the sheet can grow.
- No key. A workbook that is saved again under the same name replaces its own rows. Monthly workbooks add up, and `df_file_name` tells them apart.
- The user said that a removed file takes its rows with it: `MODE = 'mirror'`.
- One person's workbook for one report can go straight into silver, if the user agrees.

## Step 5. Know the rows

Ask bronze, with `prepare_query` and `run_query`:

| Question | What to select |
|---|---|
| Which text stands in the number column? | its distinct values that hold no digit, such as `tbd` |
| Is there a total row? | the rows where the first column is empty or says `Total` |
| Are there empty rows, or group headings between the rows? | the rows where every amount is empty |
| Do two workbooks hold the same thing? | `check_key` with the key the user named, without the file's name |

## Step 6. Silver

- Declare the columns that matter, such as `amount DECIMAL(18,2)`. A value that does not fit then holds the workbook, and the reason names the column and the value. That is what the person who keeps it needs to know.
- Months across become rows in a view, one row per month, before anyone calculates with them.
- Leave out the total row by the condition of step 5. It doubles every sum.

## Step 7. Prove it

- Every file is in, and whole: `flow_checks` with `statement` = the pipeline file, or with `table` = bronze once the pipeline is saved. Show the user its `script`; after the yes, `run_pipeline_file` runs it. `with_values_left_out` counts the checks that have values in them: the user runs the statement in `sql` to get those.
- The number of rows and one total, against what the user sees in Excel.
- A column that is empty everywhere: compare its name with the header. `Cost center` is `cost_center`.
- `flow_status`: a renamed sheet fails the file, and the rows of the last good version stay. The numbers look right and are old, so tell the user.

The steps above need none of these pages. Read one only for what they leave open.

Pages: `PATTERN_EXCEL_WORKBOOKS`, `PATTERN_FILES_TO_TABLE`, `PATTERN_SNAPSHOT_REPLACE`.
