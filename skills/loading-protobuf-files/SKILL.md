---
name: loading-protobuf-files
description: "Loads binary Protobuf files from a storage folder into bronze and silver Delta tables with the DeltaForge MCP tools: the .proto file and the message name the tools need, repeated fields as tables of their own, and a schema that changes. Use when a service writes its events or records as Protobuf."
compatibility: Requires the DeltaForge MCP server (deltaforge), signed in.
---

# Loading Protobuf files

Follow the steps of `building-pipelines`: open that skill too, before you call a tool. This skill says what to look for in the answers when the files are Protobuf.

**The files say nothing about their fields.** Without the right `.proto` file they cannot be read, and with a wrong one they read as nonsense. So this source has a question to the user before the first `scaffold_flow`.

## Step 2. Know the source

**Find the zone first: `browse_catalog` with nothing given,** then `browse_files` in the zone whose folder, name or description fits. Do not ask the user where the files are before you have looked. The folder they named is in no zone, though another zone is on the same storage: no zone covers it. Stop, open the skill `setting-up-zones` and propose one. The zone must hold the `.proto` file too.

**`browse_files`** twice in the zone of the files: the folder of the messages, and the whole zone with `like` `%.proto`.

- One `.proto` that fits: propose it. Several, or none: ask the user. It comes from the team that owns the service, in the version the files were written with. **Never write one from the bytes.**
- It must lie in the same zone as the files, in a folder of its own such as `schemas/`. The `.proto` files it imports lie beside it or below. The user puts them there.
- The files do not say which message they hold either. Ask the user for its name, with its package: `shop.Order`. They do not know: call `scaffold_flow` without `message_name`, and show them the messages in `source.detected.inside`.

**`scaffold_flow`** with `zone`, `path`, `into` and `options`:

`{"schema_path": "schemas/order.proto", "message_name": "shop.Order"}`

`schema_path` starts at the root of the zone. Do the files end in something other than `.pb`? Give `format` `protobuf` as well. Hold the answer against this list:

| In the answer | It means | Do |
|---|---|---|
| it asks for `SCHEMA_PATH` | the option is missing | the user's `.proto` |
| `inside`: `names` and `read` | the messages the `.proto` declares, and the one the columns are of. Without `message_name` that is the first, which may be the wrong one | ask the user if it is the right one |
| the message is not found in the schema | the name is wrong. The reason lists the messages there are | ask the user which one |
| a type that begins with `List(` | a repeated field. The type names the fields of an entry | a table of its own: step 4 |
| a type that begins with `Struct(` | a message in the message | nothing: its fields are read with a dot, `shipping_address.city` |
| as many rows as files in `columns_from`, and one `List(` column | the message is only an envelope around the records | `"row_path": "orders"`, as below |
| many columns with nothing `missing` and `distinct` 1 | these fields were never sent and show their default (0, empty, false), or the `.proto` is not the right one | ask the user what the service sends |

What to take from the inside of a message is a configuration in `options`, as text, beside the two others. Call `scaffold_flow` again with it. The answer has the columns of those rows, and its `script` holds the configuration:

`{"proto_flatten_config": "{\"row_path\": \"orders\"}"}`

## Step 3. Confirm with the user

Beside the questions of `building-pipelines`:

- Is this the `.proto` the files were written with, and who tells you when it changes?
- What identifies a message, and what identifies an entry of each repeated field?
- Which repeated fields does anybody need as a table?

## Step 4. Load bronze

- One flow for the messages, without a key. The types come from the schema, so there is nothing to declare.
- One more flow over the same files for each repeated field, without a key: `PROTO_FLATTEN_CONFIG` with `explode_paths` `["lines"]`, and `include_paths` with the id of the message and the values of an entry (`"lines.line_no"`). A message without entries still gives a row, with the entry's fields empty.
- Two repeated fields side by side are never unfolded in one flow: it is refused.
- A file whose last message is cut short does not load. `flow_status` gives the reason.

## Step 5. Know the rows

Ask bronze, with `prepare_query` and `run_query`, one question at a time:

| Question | What to select |
|---|---|
| Is it the right `.proto`? | the smallest and largest date and amount, and the distinct names of an enum. Nonsense here means a wrong one |
| How many entries are there? | the sum of `cardinality(lines)` |
| What is in an entry? | one message's `UNNEST(lines)`, and a field of it as `item['sku']` |
| Is a 0 a value, or was nothing sent? | the count of 0 in the column. The files do not tell the two apart: ask the user |

## Step 6. Silver

- For a repeated field, only the rows that are entries (`SOURCE_FILTER = 'line_no IS NOT NULL'`), and a key of the message's id and the entry's.
- Enums come as their names, which are easier to read than numbers. Check that each has a meaning people know.

**When the schema changes,** the new `.proto` goes in first, and the new files after it. A new field is a new column. Files that are loaded already are not read again, unless you ask for it once with `RELOAD = 'all'`.

## Step 7. Prove it

- Every file is in, and whole: `flow_checks` with `statement` = the pipeline file, or with `table` = bronze once the pipeline is saved. Show the user its `script`; after the yes, `run_pipeline_file` runs it. `with_values_left_out` counts the checks that have values in them: the user runs the statement in `sql` to get those.
- One message beside what the service's own team says it holds. A field number that was used again for something else reads old files as nonsense, and no tool can see that.
- The rows of the entries' silver table against the sum of `cardinality(lines)` over the messages.

The steps above need none of these pages. Read one only for what they leave open.

Pages: `PATTERN_PROTOBUF_MESSAGES`, `PATTERN_SCHEMA_CHANGES`, `protobuf`.
