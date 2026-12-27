---
name: handling-source-changes
description: "Finds out with the DeltaForge MCP tools what changed in a source, which tables and reports read it, and how the pipeline must change: a new, missing, renamed or retyped column, a new file layout, a new version of an API. Use when files are held because of a value, when a column appears or stays empty, or when numbers changed after a delivery."
compatibility: Requires the DeltaForge MCP server (deltaforge), signed in.
---

# Handling a change in a source

**Bronze follows the source by itself. Silver and gold change only when the user has said what the change means.** So find the change in bronze, and settle it before it goes further. How a file is checked, planned and run is in `building-pipelines`.

```
- [ ] 1. Find the load            describe or pipeline_status, get_run_trace, pipeline_source
- [ ] 2. Read what it says        flow_status, flow_explain_file
- [ ] 3. Compare                  browse_files, scaffold_flow, describe, schema_evolution
- [ ] 4. Find who reads it        lineage, describe, search_estate
- [ ] 5. Confirm with the user    what it means, and what silver and gold do with it
- [ ] 6. Change the file          validate_syntax, flow_plan, confirm, run
- [ ] 7. Prove it
```

## 1. Find the load

| The user names | Call | Take from the answer |
|---|---|---|
| a table or a report | `describe` with `parts: ["refresh"]`, then `lineage` with `direction: "upstream"` | the pipeline that writes it, and the bronze table at the start |
| a pipeline | `pipeline_status` with `pipeline` | `last_run_status`, `recent_errors`, `diagnosis_hints` |
| a run that failed | `list_runs` for its id, then `get_run_trace` with `failed_only` | the statement that stopped, and its error |

Then `pipeline_source` with the pipeline: the flows, their `COLUMNS` and `EVOLVE`, and the views between them.

## 2. Read what it says

`flow_status` with the **bronze** table. Files held or failed: `flow_explain_file` for one of them, and take the `explanation`. Nothing held means that bronze has taken the change already.

## 3. Compare the source with bronze

1. **The source as it is now.** Call `scaffold_flow` with `into` = the bronze table. It writes nothing.
   - Files: `browse_files` first, then give the **newest file** as `path`, not the folder. Only a few files are read, and older ones hide the change. Give an older file too when you must know where it began.
   - An API: `endpoint`. A database: `discover_database_table` is enough. A table of the lake: `schema_evolution` on that table.
2. **Bronze as it is.** `describe` with `parts: ["columns"]`. Leave out the columns that begin with `df_`.
3. **When it changed.** `schema_evolution` on bronze with `schema_changes_only`. It reads the newest 100 versions, and `limit` takes more: `versions_in_log` says how many there are. For the reason, `prepare_query` and `run_query` on `flow_changes('<bronze table>')`: `how`, `status` and `message` say why a type moved.

| What you see | It is |
|---|---|
| a name the source has and bronze has not, or a late `column_added` | a new column |
| a name bronze has and the newest file has not | a missing column. Bronze keeps it, empty in the new rows, and `schema_evolution` does not show it |
| one name gone and one new in the same delivery | probably a new name. Ask bronze how many rows of each file (`df_file_name`) have a value in either column |
| a number in bronze that became STRING | a word came into it. Ask bronze for the distinct values that hold no digit |
| a smaller type than bronze has | nothing: one file does not show the largest value |
| one single column, or every name new | another layout: separator, title lines, sheet, record path. The `loading-*` skill of the format says which option |
| no difference, and the numbers still moved | the meaning changed, such as the unit, the currency or the sign. No tool sees this: compare the range of the column per delivery, and ask from which day |

## 4. Find who reads it

- `lineage` on bronze with `direction: "downstream"`. It names tables, views and pipelines, not columns.
- Which of them use the column: `search_estate` with its name also looks in the SQL of views and scripts. `describe` gives the SQL of one view.
- **Would the change reach silver by itself?** It does when the silver flow reads bronze directly: columns it does not name pass through. A view that lists its columns, or `EVOLVE = 'strict'` or `'create'`, stops it.

## 5. Confirm with the user

Say what changed, since which delivery, and what reads it. Then ask what is open, with your proposal:

| The change | Ask | Propose |
|---|---|---|
| A new column | what it means, and whether it is personal data | bronze keeps it. Silver only when somebody needs it |
| A missing column | whether the source meant it | keep it empty. Add an `ASSERT` when it must be filled |
| A new name | whether both are the same thing | one column in silver: `coalesce(<new>, <old>)` in the view or in `COLUMNS` |
| A larger number type | nothing | bronze follows. Check the type that silver declares |
| A word among numbers | what the word means | declare the type, so the load stops at such a value until somebody has looked |
| Another meaning | the day it began | compute both sides in the view, by that day |
| A new layout or API version | whether the old one still arrives, and which day the new one counts from | a second bronze table beside the first, and one view over both |

**A second table is new, so confirm its name, zone and schema** as in step 3 of `building-pipelines`. Never point the old flow at another folder or endpoint unless the user asks for exactly that.

## 6. Change the pipeline file

Change the rule, never the rows.

- **`COLUMNS` or reader options of a flow from files:** the next run is refused until every file is read again the new way. Do that for one run: `trigger_run` with `full_load` when the pipeline is in the catalog, or `RELOAD = 'all'` in the text you give to `run_pipeline_file`. Leave it out of the saved file.
- That run needs every loaded file still in the folder: `left_the_folder` in `flow_status` must be 0. If it is not, ask the user to put the files back, or to load into a new table.
- **Old files in one layout and new ones in another** cannot be read by one flow. Load them by two, kept apart by `FILE_PATTERN`, or by `FROM` and `TO`.
- **A new API version:** a new endpoint beside the old one (`CREATE API ENDPOINT`), then `scaffold_flow` with it.
- **A rule in silver** counts for the rows that are read from now on. A run with `full_load` brings it to the rows that are there.

`validate_syntax`, then `flow_plan` with the whole file. In the plan, look for the column you meant and for every other column that would be added or moved. Show it, wait for a yes, and run. A pipeline of the catalog gets its new text through the repository: the user commits it, `pipeline_source` shows when it is there, then `trigger_run`.

## 7. Prove it

- `flow_status`: nothing is held any more.
- One row from before the change and one from after it, through `prepare_query` and `run_query`, against the source.
- The gold numbers for both days. Ask the user for a number that does not come from the pipeline.
- Run once more: no changed rows. `run_plan` with `pipeline` names what else must run after it.

Pages: `PATTERN_SCHEMA_CHANGES`, `PATTERN_OLD_AND_NEW_FEED`, `PATTERN_LOAD_CHECKS`, `PATTERN_BACKFILL_AND_REPLAY`.
