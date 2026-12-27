---
name: repairing-loads
description: "Finds out with the DeltaForge MCP tools why a load failed, held a file or gave wrong numbers, then mends the cause and loads the smallest part again without double rows. Use for a failed or skipped run, a file that did not load, missing or double rows, wrong or old values, or a request to load a file, a day or a month again."
compatibility: Requires the DeltaForge MCP server (deltaforge), signed in.
---

# Repairing a load

**Find the cause before you run anything again.** Start from what the user sees, call the tools of that line in order, and stop at the first answer that settles it.

No tool here drops a table or deletes rows. When something must go, write the statement and give it to the user.

## 1. Find the cause

| The user sees | Call, in this order | What the answer decides |
|---|---|---|
| A run failed | `pipeline_status`, `list_runs` for the run's id, `get_run_trace` with `failed_only` | `failed_statements`: that statement is the place. `failed_assertions`: the run is fine and the **data** is wrong. Neither: `get_run`, since it ended outside its statements |
| A pipeline did not run | `list_run_groups`, `get_run_group` | a skipped member names the one before it: repair that one. No group at all: `list_schedules` for `is_active` and `next_run_at` |
| A file is not in the table | `flow_explain_file` with the bronze table and the file | `held` or `failed`: step 2. `found: false`: the flow never saw it, so call `browse_files` with its folder |
| Rows are missing | `flow_status` on bronze, then `what_moved` with `table` for bronze, silver and gold | the first table where the day has no rows is the place |
| Rows are double | `check_key` on silver, then on bronze | step 3 |
| A value is wrong | `lineage` with `direction: "upstream"`, then the row in silver and in bronze through `prepare_query` and `run_query` | wrong in bronze: the file or the reader's options. Right in bronze: the rule in silver or in a view |
| A value stays old after a new delivery | `get_run` for the log of the last run | "older than the target's row": the table has a newer change of that key, so the delivery came late and nothing is wrong. If it counts all the same, the source sends it as a new change |
| Rows gone at the source are still there | `pipeline_source`, then `get_run` for the log of the last run | no `DELETES` in the flow: the user decides, keep or mark. The source says itself which rows are deleted: `DELETE_WHEN`, `PATTERN_CHANGE_FEED`. "keys came in more than one dataset": ask whether each day in the source is a full copy, and only then set `DATASETS = 'full'`, `PATTERN_DELETES`. Deletes passed over: more keys were gone than `DELETE_LIMIT` allows, so ask whether the delivery was complete |
| The numbers are old | `detect_stream_anomalies` with `pipeline`, then `browse_files` for `total.newest` | nothing new at the source: ask the sender. New files there: the pipeline did not run |

- A file run with `run_pipeline_file` leaves no run. Its own answer says which statement failed, and why.
- A bronze row names its file in `df_file_name` and its line in `df_row_number`.
- `browse_files` shows the file, and the flow never saw it: read `FILE_PATTERN`, `RECURSIVE`, `FROM` and `TO` in `pipeline_source`. The file is not there: the user asks the sender.
- Silver has fewer rows than bronze without a filter that explains it: the key is too short, and two things became one. Ask which column is missing.

**Then tell the user** what is wrong, since when, and who reads it (`lineage`, `direction: "downstream"`). When a check failed, silver is loaded and gold was not built, so reports still have the numbers from before.

## 2. A file that was held or failed

| State and `reason` | What to do |
|---|---|
| `held`: a value does not fit, the file is broken or cut short | the user asks the sender for a new one. Under the same name, the next run takes it by itself |
| `held`: the file is right and the rule is not | mend the rule: step 6 of `handling-source-changes` |
| `held`: it has no rows and that is right, or a check flow is against it | the user may accept this one file: `ACCEPT = '<its path>'`. For a value that does not fit, `ACCEPT` does nothing |
| `failed`: it could not be read | mend the reader's options or the file. After three tries it waits until it changes, or until `RELOAD` names it |
| `loading` | a run was cut off. The next one finishes it |
| `left_the_folder` is above 0 | its rows are still in the table. Ask whether they should stay. If not, the user runs the flow once with `CLEANUP = true` |

- While a file is held, the rows of its last good version stay.
- `flow_explain_file` gives the setting with the right path in `next_steps`.
- The held file stays in the folder until the new one is there: its reason goes with it.
- Never loosen a check, a type or a gate for all files to let one through.

## 3. Double rows

| `check_key` says | The cause | The repair |
|---|---|---|
| bronze repeats, silver holds | the source sends things again. That is normal in bronze | none. Look at the view: the last line of this table |
| bronze repeats with `copies: true` | the same delivery came under two names | ask the user which file counts. Silver with `KEYS` keeps one row of each |
| silver repeats, and its flow has no `KEYS` | with `MODE = 'append'` rows are added as they come. Without it the whole source is loaded each run, so the source itself has them twice | find the key as in step 5 of `building-pipelines`, then `KEYS` in the flow |
| silver repeats, and `describe` with `parts: ["refresh"]` names two `producers` | two pipelines write the table | ask which one should. For two sources in one table: `PATTERN_SHARED_TARGET` |
| the run stops: "the source has 2 rows of the key" | bronze has several versions of a key | nothing is double yet. No `DATASET_COLUMN` in the flow: ask which column says which version is newer. There is one: the message says whether two rows have the same value in it or one has none, so ask for a column that tells them apart |
| silver holds, and the report is double | a view joins on columns that repeat | `check_key` on the joined table with the columns of the join. A table with history is joined on the time as well |

`KEYS` do not take out rows that are double already. Silver can be built again from bronze: give the user the `DROP TABLE <silver> WITH FILES`, and the next run fills it. Two tables cannot be made again, so never propose it for them: one with `HISTORY`, whose versions may be dated by the loads, and the lookup table of a `SURROGATE KEY`.

## 4. Load again, the smallest part that helps

**Confirm first:** which files or days, which tables change, and that the source still has them. Loading again brings what the source has **today**.

| Load again | A pipeline of the catalog: `trigger_run` with | A file in development: in the flow you give to `run_pipeline_file` |
|---|---|---|
| A corrected file, same name | nothing: the next run takes it | nothing |
| One file as it is | `full_load` and `file_pattern` | `RELOAD = '<its path>'` |
| The files that were held or failed | `full_load` and a `file_pattern` that names them | `RELOAD = 'held'` |
| The files of a period | `window_from`, `window_to` | `RELOAD = 'all'` with `MODIFIED_FROM`, `MODIFIED_TO` |
| A period of a table, a database or an API | `window_from`, `window_to` | load everything instead |
| Rows of a table by a condition | `source_filter` | load everything instead |
| Everything | `full_load` | `RELOAD = 'all'` for files, `FULL_LOAD = true` for a table |
| Nothing, only the checks | `assertions_only` | the `ASSERT` statements alone |

- **For one run only.** Put the setting in the text you give to the tool, never in the saved file: there, every run would load everything again.
- **No double rows** come from files, nor from a table whose flow has `KEYS`. A table flow without them refuses a part. For them, `full_load` puts the whole source in the table's place.
- **Older rows do not come back.** With `KEYS`, a row older than the table's row of its key is passed over, in a full load too. To go back to older rows on purpose, the user deletes the newer ones first.
- **A window** is in UTC, with the first day and without the last. The flow's `FILE_DATE` says which file belongs to which day.
- `full_load` and a window go to every flow of the pipeline. A table flow with `KEYS` and no `DATE_COLUMN` stops at a window and asks for one. Bronze is loaded by then, and the next normal run takes it on to silver.
- `trigger_run` has no `ACCEPT`. Where `run_pipeline_file` is refused, as in production, give the user the flow with it.
- **The tables behind it:** `run_plan` with `pipeline` shows what else would run. `downstream` runs it too, with a window or with no option at all.

`flow_plan` with the same text shows what a development run would read. Show it, wait for a yes, run, and follow it with `get_run`.

## 5. Go back to before a bad load

Only when mending is not enough. `table_history` gives the last good version. Give the user `RESTORE <table> TO VERSION <n>`, which needs files that `VACUUM` has not removed. The flow does not know about it, so load the corrected file again with `RELOAD`. Then look at silver: rows that only the bad file had may still be there.

## 6. Prove it

- The same query that showed the error now agrees with the source.
- `flow_status`: nothing held or failed that you did not explain. `check_key` on silver.
- Files were loaded again: `flow_checks` with `table` = bronze and `check_files` = their paths. Show the user its `script`; after the yes, `run_pipeline_file` runs it. No saved pipeline has the flow: give it as `statement`.
- Run once more: `get_run_trace` shows no changed rows for any flow.
- Report the cause, what was loaded again, what the user decided, and what you could not check.

Pages: `PATTERN_INSPECT_A_LOAD`, `PATTERN_BACKFILL_AND_REPLAY`, `PATTERN_LOAD_CHECKS`, `PATTERN_DELETES`, `PATTERN_CHANGE_FEED`, `PATTERN_UPSERT_BY_KEY`.
