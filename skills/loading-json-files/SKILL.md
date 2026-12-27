---
name: loading-json-files
description: "Loads JSON documents and JSON lines (NDJSON) from a storage folder into bronze and silver Delta tables with the DeltaForge MCP tools: which list gives the rows, which lists become tables of their own, how nested values are named and seen, and events that arrive twice. Use when the source is JSON files, exports with lists inside records, or event logs."
compatibility: Requires the DeltaForge MCP server (deltaforge), signed in.
---

# Loading JSON files

Follow the steps of `building-pipelines`: open that skill too, before you call a tool. This skill says what to look for in the answers when the files are JSON.

**One document is often several tables.** An order with lines is two, and unfolding it into one repeats the order's amount on every line. For each table, write one sentence that says what a row is.

## Step 2. Know the source

**Find the zone first: `browse_catalog` with nothing given,** then `browse_files` in the zone whose folder, name or description fits. Do not ask the user where the files are before you have looked. The folder they named is in no zone, though another zone is on the same storage: no zone covers it. Stop, open the skill `setting-up-zones` and propose one.

**`scaffold_flow`** with `zone`, `path` and `into`. The files do not say what a row is, so the draft guesses it: a document that has an id of its own, or else the longest list of objects. The lines of `evidence` that begin with "rows:" say what a row is now, which values no row has, and what else a row could be, each with its count and the configuration that reads it. **Tell the user in their own words, and ask.** Hold the rest against this list:

| In the answer | It means | Do |
|---|---|---|
| `format` is `ndjson` | a record on each line, often a log | read "Event logs" below |
| `format` is `fhir` or `geojson` | JSON with a standard of its own | go to `loading-fhir-resources` or `loading-subsurface-files` |
| `evidence`: no row has the values at `$.exported` | they belong to the document, not to a record | ask if anybody needs them. If so: `root_path` `$` and `explode_paths` `["$.orders"]`. The names then begin with `orders_` |
| the record's id is no column | a row is less than a record | the configuration of the record, from `evidence` |
| a name such as `customer_name` | the value `name` in the object `customer` | nothing |
| a column that `holds` "a JSON list" | the list is kept whole, as JSON text | nothing yet: step 5 |
| `columns` is null, and `columns_from` gives a reason | nothing was found at `root_path`, or a setting is misspelt | correct the configuration |

**Another row than the draft's?** Call `scaffold_flow` again with the configuration in `options`, as text:

`{"json_flatten_config": "{\"root_path\": \"$.orders\"}"}`

The answer then has the columns and the counts of those rows, and its `script` holds your configuration. Give only the settings you choose. A field that comes in a later file becomes a column by itself, unless `include_paths` leaves it out.

## Step 3. Confirm with the user

Beside the questions of `building-pipelines`:

- The tables: the records, and each list that somebody needs. The rest stays as JSON text.
- What identifies a record, and what identifies an element of each list? An element often has no number of its own. Then the source must give one.

## Step 4. Load bronze

- First one flow for the records, without a key. Every list stays in it as JSON text.
- A file with a record that is not valid JSON does not load. `flow_status` gives the reason: tell the user which file.

## Step 5. Know the rows

Ask bronze, with `prepare_query` and `run_query`, one question at a time:

| Question | What to select |
|---|---|
| Which columns are lists? | `holds` said it in step 2, for the files that were read. For any other STRING column: the number of values that begin with `[` |
| How long are they? | the smallest and largest `json_array_length(lines)`, and the sum |
| Which fields has an element? | `json_object_keys(get_json_object(lines, '$[0]'))`: the names as the file spells them |
| What identifies an element? | one field of it, such as `get_json_object(lines, '$[0].no')` |

Then make **one more flow over the same files for each list** that becomes a table. Call `scaffold_flow` with a new `into` and the configuration that `evidence` gave for that list, and put its flow in the same file:

- `explode_paths` names the list, from the record on: `["$.lines"]`. `include_paths` names the values to take, with the id of the record. `column_mappings` gives them short names.
- Paths use the names in the file (`$.orderId`). Columns and keys use the names in the table (`order_id`).
- No key here: a record without elements still gives a row, with the element's fields empty.
- Never two separate lists in one flow. Every element of one is paired with every element of the other.
- Is `lines` still one of the `columns`, and no `lines_...`? Then the path leads to no list. Nothing else says so.

## Step 6. Silver

- One flow for each bronze table, with its key.
- For a list: only the rows that are elements (`SOURCE_FILTER = 'line_no IS NOT NULL'`), and a key of the record's id and the element's.

**Event logs.** Bronze has no key: an event is a fact, and is only added. Silver keeps each event once, by its id, because senders deliver again after a timeout. A half-written last line is normal in a log: leaving such lines out (`ON_ERROR_RESUME = true`) is the user's decision, and only for logs. `get_doc` with `PATTERN_EVENT_LOGS_NDJSON` has the settings.

## Step 7. Prove it

- Every file is in, and whole: `flow_checks` with `statement` = the pipeline file, or with `table` = bronze once the pipeline is saved. Show the user its `script`; after the yes, `run_pipeline_file` runs it. `with_values_left_out` counts the checks that have values in them: the user runs the statement in `sql` to get those.
- The rows of the list's silver table against the sum of `json_array_length(lines)` over the records.
- The sum of an amount in the table of records against the source. Never from a join with the lines.

The steps above need none of these pages. Read one only for what they leave open.

Pages: `PATTERN_JSON_NESTED`, `PATTERN_EVENT_LOGS_NDJSON`, `PATTERN_FILES_TO_TABLE`, `json`.
