---
name: designing-data-lakes
description: "Holds the 20 ground rules for a data lake on DeltaForge (what belongs in bronze, silver and gold, what a row and a key are, what is checked, what only the user decides) and names the MCP tool that shows whether a lake keeps each one. Use before designing or changing a pipeline, table or view, and when asked to review or judge a lake that exists."
compatibility: Requires the DeltaForge MCP server (deltaforge), signed in.
---

# Designing a data lake

These rules hold for every source and every format. When a request goes against one, say which and why, and let the user decide.

The steps to build a table are in `building-pipelines`. The zones and the names are in the project's `CLAUDE.md`.

## The rules

### The three layers

| Layer | Holds | Who reads it | Rule |
|---|---|---|---|
| **Bronze** | what the source sent, every version of it | the pipelines, and those who look into an error | change nothing, delete nothing |
| **Silver** | one checked row for each thing: an order, a customer, a reading | analysts and gold | one key, declared types, clear names; not summed up |
| **Gold** | the answer to a question the business asks | reports, applications and the people who decide | named as the business talks |

1. **Silver is filled from bronze, not from the source.** A changed column or a broken file then stops in bronze, and silver can be built again. Two exceptions: a small list one person keeps, such as a mapping table, and a single table whose raw rows nothing else will read, when the user knows that bronze is left out.
2. **Gold can always be built again from silver.** A view over silver that is fast enough is gold already.
3. **A layer nobody needs is left out.** Say so to the user instead of building it for the sake of the picture.

### What a row is

4. **Say in one sentence what one row is** ("one line of one order") before you design a table. If one sentence is not enough, it is two tables.
5. **Never guess a key.** The user names it or confirms it, and `check_key` holds it against the rows.
6. **The key is what the business calls the same thing.** The load time and the name of the file are never part of it.

### Loading

7. **A FLOW does the loading:** what is new, keys, history, deletes and reruns. Write no MERGE, watermark, delete or loop of INSERT statements for a load. Where no setting does what is needed, tell the user.
8. **Running twice changes nothing.** If rows change, the key or the watermark is wrong.
9. **Joins, filters and sums are written as views,** in the pipeline file, after the flows that fill what they read. A computation of several steps is the script of a flow of type `sql`.
10. **Correct the rule, never the row.** A value corrected by hand comes back wrong with the next load.

### Types

11. **Declare the type of every column people calculate with or join on.** Amounts are DECIMAL, never DOUBLE. A code with leading zeros is text.
12. **Bronze follows the source, silver stands still.** A new column may appear in bronze by itself. It enters silver when someone has said what it means.

### Checks

13. **Check after silver and before gold:** rows came, the key is a key, the important columns are filled, the newest date is recent, the total agrees with the source. A check that fails stops the run, and reports keep the numbers they had.
14. **Nothing goes missing in silence.** A run can end well and still hold a file. Look after every load, and tell the user.

### What only the user decides

15. The key, what a deleted row means, the schedule, who may read the data, and when a pipeline goes to production. Leave `LIFECYCLE` at `DEVELOPMENT`.
16. **Never change where a flow reads from or writes to** unless the user asks for exactly that. A source without files is something to report, not to work around.
17. **Never drop anything.** When a table, a column or rows are to go, give the user the statement.
18. **Secrets never go through the chat,** a script or a pipeline file.
19. **Ask about personal data before it is loaded:** who may read it, and whether it must be protected before it lands.

### Starting

20. **One source and one table first,** all the way to gold. Then the next.

## See whether a lake keeps them

| Rule | Call | It is broken, or worth a question, when |
|---|---|---|
| 1, 2 | `lineage` with `direction: "upstream"` | silver is filled from something that is not bronze, or gold from bronze |
| 3 | `describe` with `parts: ["refresh"]`, `lineage` with `direction: "downstream"` | nothing reads the table, and `last_accessed_at` is old. Reports outside DeltaForge do not show here, so ask |
| 4 | `describe` | `description` is empty, or does not say what one row is |
| 5, 6 | `describe` with `parts: ["key"]`, `pipeline_source`, `check_key` | `KEYS` is missing in the flow of silver, or names a file or a load time; `holds` is false |
| 7 | `pipeline_source` | a MERGE, INSERT or DELETE does the work of a flow |
| 8 | `what_moved` with `table` | about as many rows are updated each day as the table has, and the source is quiet |
| 9 | `describe` on the gold view, for `sql_definition` | the same rule is written differently in two views |
| 10 | `what_moved`, under `outside` | rows changed outside a pipeline run. `run_pipeline_file` counts there too, so ask who did it |
| 11 | `describe` with `parts: ["columns"]` | an amount is DOUBLE, a date is STRING, a code is a number, or a column has another type in another table (`search_estate` finds it) |
| 12 | `schema_evolution` on silver with `schema_changes_only` | a `column_added` that nobody can explain |
| 13 | `pipeline_source`, `get_run_trace` | no `ASSERT` stands between silver and gold, or one failed in the last run |
| 14 | `flow_status` on each bronze table filled from files, `browse_files` with its folder, `detect_stream_anomalies` | files are held or failed, the folder has files the flow never saw, `left_the_folder` is above 0, or a feed is `stalled` or `degraded` |
| 15 | `pipeline_status` | the `lifecycle` is not what the user expects |
| 19 | `describe` with `parts: ["columns"]` | the column names speak of people. No tool here says who may read a table, so ask |

Rules 16, 17, 18 and 20 are about how you work. No tool shows them.

## Review a lake that exists

A review changes nothing. Do not run a pipeline, and do not mend anything on the way.

```
- [ ] 1. Agree on the scope      browse_catalog, confirm
- [ ] 2. Find the chains         lineage
- [ ] 3. Look at each table      describe, flow_status, what_moved
- [ ] 4. Look at each pipeline   pipeline_status, pipeline_source, get_run_trace
- [ ] 5. Hold the keys           check_key, confirm first for a large table
- [ ] 6. Report
```

1. **Scope.** `browse_catalog` without input, then with `zone`: the zones, their schemas and tables. Confirm with the user which zone is which layer, which subject to review, and which gold tables matter most.
2. **Chains.** From each of those gold tables, `lineage` with `direction: "upstream"`, back to the source. Review these chains, not every table of the lake. No edges where there should be some: `compute_lineage` once, then again.
3. **Tables.** `describe` each table of a chain: what a row is, types, key, who fills it, who reads it. `flow_status` on bronze, `what_moved` on silver.
4. **Pipelines.** `pipeline_status` for the last run, the errors and the lifecycle. `pipeline_source` for the settings and the checks. `get_run_trace` of the last run for the checks that passed and failed.
5. **Keys.** `check_key` on silver with the `KEYS` of its flow. It reads every row, so for a table with a large `row_count` ask first. No `KEYS`: ask the user what identifies a row.
6. **Report** as below, and ask what to mend first.

### The report

Start with the answer: can the numbers in gold be trusted today, and what stands in the way. Then one line for each finding:

| Give | Such as |
|---|---|
| The table or pipeline, and the rule | `silver.sales.orders`, rule 5 |
| What the tool showed | `check_key`: 214 repeated rows on `order_id` |
| What it leads to | sales in two reports are too high |
| The proposal, and the skill that does it | mend the key: `repairing-loads` |

- **Order:** numbers that are wrong now, then numbers that can become wrong, then what is hard to understand.
- **A finding rests on an answer of a tool.** What you only suspect is a question to the user, and is written as one.
- **Say what is kept,** and what you did not look at and why: a table you may not read, a key nobody could name, a report outside DeltaForge.
- To mend: `repairing-loads` for wrong or missing rows, `handling-source-changes` for a column that changed, `building-pipelines` for a layer, a check or a table that is missing.

Pages: `PATTERN_BRONZE_SILVER_GOLD`, `PATTERN_LOAD_CHECKS`, `PATTERN_SURROGATE_KEYS_DIMENSIONS`, `PATTERN_DELETES`.
