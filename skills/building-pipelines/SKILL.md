---
name: building-pipelines
description: "Takes a source (files, an API, a database or another lake) to bronze, silver and gold Delta tables with the DeltaForge MCP tools: which tool to call, in which order, what to take from each answer and what to confirm with the user. Use when asked to load a source, build a pipeline or a data lake, or make a table that is kept current."
compatibility: Requires the DeltaForge MCP server (deltaforge), signed in.
---

# Building a pipeline with the MCP tools

The source is usually out of your reach: files in cloud storage, a database behind a connection, an API with a stored secret. **Everything you know about it comes from a tool's answer.** Do not look for the files on this computer, do not ask for a path on a disk, and do not ask for a sample when a tool can answer.

Copy this list and check off each step. Read the `loading-*` skill of the source before step 2: it says what to look for in the answers.

```
- [ ] 1. Know the place         bootstrap_context, search_estate, browse_catalog
- [ ] 2. Know the source        browse_files / browse_apis / browse_database / describe, then scaffold_flow
- [ ] 3. Confirm with the user  source, zone, schema, table names, deliveries
- [ ] 4. Load bronze            validate_syntax, flow_plan, confirm, run_pipeline_file, flow_status
- [ ] 5. Know the rows          check_key, prepare_query, run_query, confirm the key
- [ ] 6. Build silver and gold  scaffold_flow, get_doc, validate_syntax, flow_plan, confirm, run_pipeline_file
- [ ] 7. Prove it               run_pipeline_file again, flow_status, prepare_query, run_query
- [ ] 8. Hand it over
```

## 1. Know the place

| Call | Give | Take from the answer |
|---|---|---|
| `bootstrap_context` | nothing; once a session | who is signed in, the zones, the workspaces |
| `search_estate` | the subject, such as `invoice` | tables, views and pipelines that have the data already |
| `browse_catalog` | nothing, then `zone` | which zones are bronze, silver and gold here, where each is stored, its schemas |

- Nobody signed in: `login`, and give the user its address.
- The data is there already: `describe` the table, tell the user, and ask whether they want that table, more of it, or a new one.

## 2. Know the source

First find it, then let `scaffold_flow` read it.

| Source | Find it with | Then `scaffold_flow` with |
|---|---|---|
| Files in a zone | `browse_files` (`zone`, `path`) | `zone`, `path`, `into` |
| An API | `browse_apis` | `endpoint`, `into` |
| A database | `browse_database` | `connection`, `table`, `into` |
| A table of the catalog | `describe` | `table`, `into` |

For `into` give the bronze table you expect to propose. Nothing is made: `scaffold_flow` only reads and writes a draft. Take from its answer:

- `source.detected`: the format, the `confidence`, the `evidence`, and every column with its type, how many values are `missing` and how many are `distinct`. Never a value.
- `source.detected.columns_from`: how much was read. A few files are a sample, not the source.
- `script`: the first pipeline file. `notes`: what to look into.
- `patterns`: the documentation's pages that fit. Read the first with `get_doc`.

Low confidence, or columns that look wrong: the source's `loading-*` skill says which option to set. Set it and call `scaffold_flow` again. Go on only when the columns are what the source has.

## 3. Confirm with the user

**Never choose in silence, and never ask what a tool has answered.** Look first, then put everything that is open in one message, each with your proposal and what it rests on.

| Confirm | Look first | Propose |
|---|---|---|
| The source, when more than one folder, endpoint or table fits | the lists of step 2 | the one that fits best, and name the others |
| The zone and schema of each layer | `browse_catalog` | the zone where this subject or layer lives already |
| A new zone or schema, when none fits | where the other zones are stored | a name by the project's `CLAUDE.md`, and the same storage connection as its neighbours. Say plainly that it is new |
| The table names | `search_estate` with the name | a name by `CLAUDE.md`. Is it taken: the same thing, or another name? |
| What one delivery holds | dates in the file names, sizes, a changed-at column | only what is new, everything again, or new versions of the same things |
| What happens when a row disappears at the source | nothing can tell you | keep it, or mark it as deleted |
| What gold answers, and for whom | what the user asked for | one table or view, and its columns |
| How often it runs, and whether there is personal data | column names | ask |

Skip what the user has said already. Without an answer, make nothing: no zone, no schema, no table.

A new zone or schema is made first, alone, once the user has agreed: `get_doc` on `CREATE ZONE`, then `run_pipeline_file` with only those statements. If it is refused, the user has no right to make one: give them the statement for the person who has.

## 4. Load bronze

1. Take the `script` of step 2, with the confirmed names. `PIPELINE` first with a description and `LIFECYCLE DEVELOPMENT`, then the flow into bronze. Leave no column out. Of a schema that is new, `CREATE SCHEMA IF NOT EXISTS` stays at the top of the file, so it runs in the next environment too.
2. `validate_syntax`. Mend and call again until it finds nothing.
3. `flow_plan`. Take from the plan: how many files or rows it would read, the columns the table gets, how rows are applied, and any `error`. A zone or schema that is not there is an error here: confirm it as in step 3.
4. **Show the user** what will be read and which table it makes. Wait for a yes.
5. `run_pipeline_file` with the same text. It stops at the first statement that fails and says which.
6. `flow_status` with the bronze table. Held or failed files: `flow_explain_file` for one of them, and tell the user the reason. Do not go on past a held file without saying so.

## 5. Know the rows

Only now can the values be seen, because they are in a table.

1. **The key.** The user names the columns: `check_key` on bronze. They do not know: `detect_key`, and they confirm its suggestion. When bronze holds the same thing several times (full lists, or versions), repeats are expected: check a view of one delivery.
2. **The values.** `prepare_query` with a SELECT that answers one question, such as the written form of a date, the range of an amount or the codes of a column. Show the statement, and `run_query` when the user agrees. Prefer counts, ranges and distinct codes to rows of people.
3. **Confirm** the key, what one row is in one sentence, and every value that can be read in two ways.

## 6. Build silver and gold

1. `scaffold_flow` with `table` = bronze and `into` = silver: the draft with its key.
2. `get_doc` on every statement and setting you add. Never write one from memory.
3. Put it all in the one pipeline file, in this order: bronze, silver, the checks, gold.
   - **Silver:** the key, the names, the declared types. Without the columns that say which file a row came from.
   - **Checks:** `ASSERT` on silver, before anything reads it.
   - **Gold:** a view with the query. Add a flow that keeps its rows when the view is too slow, or when the result must stay as it was. A computation of several steps is a flow of type `sql`, and a date dimension one of type `calendar`: neither is written by hand.
4. `validate_syntax`, then `flow_plan` with the **whole** file. Each flow and view is planned on what the statements before it make.
5. **Show the user**: the tables, the columns with their types, how rows are added, changed or removed, and the query of each view in words. Wait for a yes.
6. `run_pipeline_file` with the whole file. A check that fails stops it before gold: find the cause, do not loosen the check.

## 7. Prove it

1. `run_pipeline_file` with the same file again. Every flow must report no changed rows. If one does, the key or the watermark is wrong: back to step 5.
2. `flow_status`: nothing held, nothing failed.
3. `check_key` on silver.
4. Compare with the source: the number of rows and one total through `prepare_query` and `run_query`, against a number that does not come from the pipeline. Ask the user for one if no tool has it.

## 8. Hand it over

- Save the file where the project keeps its pipelines, named after the table.
- Say what you compared and what came out, what the user decided, and what you could not check.
- The user validates it, sets the schedule and the lifecycle, and commits it.
