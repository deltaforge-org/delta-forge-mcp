---
name: loading-hl7-messages
description: "Loads HL7 v2 messages into bronze, silver and gold Delta tables with the DeltaForge MCP tools: every message kept, the present state of each visit, results one per row and corrected results. Says what to read from each tool's answer about message types, senders and repeated segments. Use when a hospital system or interface engine writes admission, order or laboratory messages to files."
compatibility: Requires the DeltaForge MCP server (deltaforge), signed in.
---

# Loading HL7 v2 messages

Follow the steps of `building-pipelines`: open that skill too, before you call a tool. This skill says what to look for in the answers when the files are HL7 v2.

**A message says what happened at a moment. It is not a row about a patient.** One row is one message. Keep them all, and work out the present state from them.

## Step 2. Know the source

**Find the zone first: `browse_catalog` with nothing given,** then `browse_files` in the zone whose folder, name or description fits. Do not ask the user where the files are before you have looked. The folder they named is in no zone, though another zone is on the same storage: no zone covers it. Stop, open the skill `setting-up-zones` and propose one.

**`browse_files`** with `zone` and `path`. A folder per message type or per hospital shows in `folders`. The time in a file's name or in `modified` is when it was written, not when something happened.

**`scaffold_flow`** with `zone`, `path` and `into`. Hold `source.detected` against this list:

| In the answer | It means | What to do |
|---|---|---|
| only `msh_1`, `msh_2` and so on, `df_message_id` and `df_message_json` | right: the columns are the message's header, and the whole message is in `df_message_json` | nothing. Patient, visit and results come in step 6 |
| more rows than files in `columns_from` | a file holds several messages | nothing |
| `inside`: more than one type in `names` | several message types in one folder. `counts` says how many of each were read | ask which are wanted |
| `msh_3` with more than one `distinct` | several sending systems | the sender must be in the key |
| `missing` above 0 in `msh_3` or `msh_10` | the sender or the message number is not always filled | they cannot be the key: ask what tells two messages apart |
| `msh_10` with fewer `distinct` than there are rows | a message was sent twice, or two senders use the same numbers | settle it in step 5 |
| "could not be read" in `columns_from` | a broken message. It holds its whole file | tell the user which file and the reason |
| another format, or low `confidence` | an ending that is not known | `format` = `hl7`, and `{"file_filter": "*.txt"}` in `options` |

## Step 3. Confirm with the user

Beside the questions of `building-pipelines`:

- Who may see this data? It is about people's health. Settle it, and the zone, before the first load.
- What is a visit called here, and which number identifies it? `pv1_19` is the usual place.
- A patient can have several numbers. Which one counts?

## Step 4. Load bronze

- One table with all messages, as `scaffold_flow` drafted it, and no key. The whole message is kept, so nothing has to be chosen yet.
- `flow_status` afterwards. A file with a message that does not read is held as a whole, and `flow_explain_file` gives the reason.

## Step 5. Know the rows

Ask bronze, with `prepare_query` and `run_query`. Ask for counts and codes, never for the text of a message.

| Question | What to select |
|---|---|
| Which types in all files, and from whom? | `msh_3`, `msh_9` and `count(*)`. `ADT` is admissions, `ORM` orders, `ORU` results. `inside` knew only the files that were read |
| Which messages repeat a segment such as `OBX`? | the messages where `df_message_json LIKE '%"segment":"OBX"%'` |
| Does the source have segments of its own? | the same with `'%"segment":"Z%'`. Ask the user what they mean |
| Are there test messages? | `msh_11` and `count(*)`. `P` is production, `T` is training |
| Is a message there twice? | `check_key` with `columns: ["msh_3", "msh_10"]` |
| When it is: sent twice, or two messages with one number? | per `msh_3` and `msh_10`, `count(DISTINCT df_message_json)`. Above 1: do not use this key before the user has explained it |

## Step 6. Silver

Each table is a flow of its own over the **same files**. Name the fields it needs in `HL7_CONFIG`: write it in the script, or give it to `scaffold_flow` as `hl7_config` in `options`, whose answer then has the columns with their counts. `get_doc` with `PATTERN_HL7_MESSAGES` has the whole script.

- **Messages:** `"materialized_paths": ["pid_3_1", "pv1_19"]` and the key `msh_3`, `msh_10`. A message that was sent twice stays one row. **Never the patient as the key:** all but the last message would be lost.
- **A repeated field** is joined with `~`, such as `P100~N200` in `pid_3_1`. Add `"repeating_field_mode": "first"` when the user says the first one counts.
- **Where each visit stands** is a view: the newest message of the visit by `msh_7`, the time in the message. Files arrive in the wrong order.
- **Results** come from repeated segments. `"repeating_segment_mode": "explode"` makes a row per segment, with `df_segment_tag` and `df_segment_position`. The order (`OBR`) is a row in front of its results (`OBX`), and a view hands its number down.
- **A corrected result** is sent again, with `C` in `obx_11`. With the order and the test code as the key it replaces the first value. A test that stands twice in **one** message is no correction. Look for it on the view before that flow runs: `count(*)` above 1 for one order, test code and `msh_10`. If there is any, ask the user what tells the two apart.
- `obx_5`, the result, is a number, a text or a code. Leave it STRING, and convert it where the test is known.
- A field that is added later changes `HL7_CONFIG`, and the flow must then read every file again. Agree on the fields first.

**Gold** is views with the columns each reader needs, and no more. People get the view, not the messages.

## Step 7. Prove it

- Every file is in, and whole: `flow_checks` with `statement` = the pipeline file, or with `table` = bronze once the pipeline is saved. Show the user its `script`; after the yes, `run_pipeline_file` runs it. `with_values_left_out` counts the checks that have values in them: the user runs the statement in `sql` to get those.
- `loaded_rows` of one file in `flow_status`, against the number of messages the sender counts in it: its `MSH` lines. Ask the user for that number. A message that was cut between two segments reads as a shorter one, and no tool finds it.
- One result with `C` in `obx_11`: the results table has the corrected value.
- One visit whose messages came in the wrong order: the view shows the one with the newest `msh_7`.

The steps above need none of these pages. Read one only for what they leave open.

Pages: `PATTERN_HL7_MESSAGES`, `PATTERN_LOAD_CHECKS`. The names of the fields: `hl7v2`.
